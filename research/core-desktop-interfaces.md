# snap-store interfaces and auto-connections on Ubuntu Core Desktop

Research for wayfinder ticket `core-desktop/01` ("Core Desktop interfaces and
auto-connections"). Researched 2026-11-26.

## Question

On Ubuntu Core Desktop, which of `snap-store`'s plugs (`desktop`,
`desktop-launch`, `gsettings`, `appstream-metadata`, `packagekit-control`,
`ubuntu-drivers-observe`, `snapd-control`, `network`) have a slot, and which
snap provides it? What auto-connections does `snap-store` need to work out of
the box, how are they requested, and which plugs should be dropped or are
harmless when unconnected?

## Short answer

- **No new store request is needed.** `snap-store`'s current snap-declaration
  already allows auto-connecting every plug it has that matters on Core
  Desktop (`snapd-control`, `desktop-launch`). The ones that are missing
  (`desktop`, `wayland`, `x11`) are allowed by the slot side, through
  `ubuntu-desktop-session`'s snap-declaration.
- **Core-side slots:** `network`, `opengl`, `snapd-control` (upstream snapd),
  plus `desktop-launch` and `desktop-legacy` (only because Core Desktop ships
  its own snapd build that makes them implicit on Core).
- **`ubuntu-desktop-session` slots:** `desktop`, `wayland`, `x11`.
- **No slot anywhere:** `gsettings`, `appstream-metadata`,
  `packagekit-control`, `ubuntu-drivers-observe`. These plugs stay
  unconnected. That does no harm as long as the app doesn't depend on them on
  Core. Keep them, because the same snap still needs them on classic.
- `ubuntu-drivers-observe` doesn't exist in the Core Desktop snapd build
  (2.76.3; the interface arrived in 2.78). snapd drops the plug with a warning
  and installs the snap anyway.
- **Correction to an assumption:** the current image models *do* list
  `snap-store` (`2/stable`), and `build.sh` adds gadget connections for
  `snap-store:{desktop,wayland,x11}`. See "Is snap-store in the image?"
  below. Both cases (seeded, and installed later) are covered.

## Per-plug table

"Fork snapd" means `canonical/ubuntu-core-desktop-snapd` (branch
`desktop/26`, snapd 2.76.3), which is the `snapd` snap the image is built
with (`build-snap.sh` line 45).

| Plug | Slot provider on Core Desktop | Base declaration | snap-store snap-declaration | Connected out of the box? | Recommendation |
|---|---|---|---|---|---|
| `network` | system (implicit on core + classic) | auto-connect allowed | — | Yes | Keep |
| `snapd-control` | system (implicit on core + classic) | super-privileged: `allow-installation: false`, `deny-auto-connection: true` | `allow-installation: true`, `allow-auto-connection: true` | Yes (declaration override, no on-classic constraint) | Keep. Already granted, nothing to request |
| `desktop-launch` | system, **fork only** (`ImplicitOnCore: true`; upstream is classic-only) | `allow-installation: false`, `deny-auto-connection: true` | `allow-installation: true`, `allow-auto-connection: true` | Yes on the fork's snapd; no slot on upstream snapd | Keep. Used by `PrivilegedDesktopLauncher` (`lib/snapd/snap_launcher.dart`). Check on a VM that userd's launcher works |
| `desktop` (also from the gnome extension) | `ubuntu-desktop-session:desktop` (app snap; not implicit on core) | plug side denies connection *and* auto-connection to app-provided slots | no `desktop` rule | Yes, via `ubuntu-desktop-session`'s slot rule `allow-(auto-)connection: on-classic: false`, *if the session snap is store-asserted*. When seeding, also via the gadget connection | Keep. Nothing to request on the snap-store side |
| `wayland` / `x11` (gnome extension) | `ubuntu-desktop-session:{wayland,x11}` | slot side denies connection and auto-connection when `on-classic: false` | no rule | Same as `desktop` | Keep |
| `desktop-legacy`, `opengl` (gnome extension) | system (`desktop-legacy` implicit on core in the fork only; `opengl` upstream) | auto-connect allowed | — | Yes | Keep |
| `gsettings` (listed + gnome extension) | **none**. Implicit on classic only. The session exposes dconf as a `dbus` slot (`ca.desrt.dconf`), which a `gsettings`-interface plug can't connect to | — | — | No | Harmless: GLib falls back to the per-snap keyfile backend when `snapctl is-connected gsettings` is false. App code doesn't use GSettings directly. Keep (needed on classic) |
| `appstream-metadata` | **none** (implicit on classic only) | `deny-auto-connection: true` | `allow-auto-connection: true` | No (no slot) | Harmless if the app doesn't load deb AppStream on Core. Keep for classic |
| `packagekit-control` | **none** (implicit on classic only). Core has no PackageKit | super-privileged, `deny-auto-connection: true` | `allow-installation: true`, `allow-auto-connection: true` | No (no slot) | Harmless *only if* the app doesn't call PackageKit on Core. An unconnected plug means system-bus calls hit AppArmor denials (cf. `AccessDenied` in `packagekit_service.dart` `_activate()`). Keep for classic; gate the calls at runtime |
| `ubuntu-drivers-observe` | **none**. Unknown interface in the fork's snapd 2.76.3; upstream 2.78+ makes it implicit on classic only | upstream: `deny-auto-connection: true` | `allow-auto-connection: true` | No. The plug is dropped as a "bad interface" and snapd warns | Harmless. Keep for classic. Drivers on Core have to come from snap equivalents, not `ubuntu-drivers` |

Also: the `dbus` slots `snap-store` provides (`packagekit-session`,
`dbus-name` → `io.snapcraft.Store`) already have `allow-connection` in its
snap-declaration. The gnome extension's content plugs (`gnome-46-2404`,
`gtk-3-themes`/`icon-themes`/`sound-themes`, `gpu-2404`) are served by
`gnome-46-2404`, `gtk-common-themes` and `mesa-2404`, which are all in the
model, so they auto-connect under the same-publisher content rule.

## Is snap-store in the image?

The ticket assumed `snap-store` is not preseeded. The primary sources say
otherwise, as of `canonical/ubuntu-core-desktop` commit `f81fb81`
(2026-11-25):

- All three models (`ubuntu-core-desktop-26-amd64.json`, `-dangerous`, and
  `-26-arm64-amd64-dangerous`) list `snap-store`, id
  `gjf3IPXoRiipCu9K0kVu52f0H56fIksg`, `default-channel: 2/stable`.
- `build.sh` (`gnome_gadget_connections`, around line 429) adds these gadget
  connections:
  `snap-store:desktop`, `snap-store:wayland` and `snap-store:x11` →
  `ubuntu-desktop-session:{desktop,wayland,x11}`. The same is done for
  `firefox`.

Whether this means "preseeded" depends on the definition: the snap is
*seeded* by the model, while the image may not be run through
`snap-preseed`. Either way, the outcome differs by path:

1. **Seeded through the model (today's images).** snapd applies gadget
   `connections:` only during seeding or a remodel
   (`overlord/ifacestate/helpers.go` `addGadgetConnections`: "we apply gadget
   connections only during seeding or a remodeling"). Gadget connections are
   checked against the *connection* rules, not the auto-connection rules
   (`handlers.go` `doConnect`: "manual connections and connections by the
   gadget obey the policy 'connection' rules"). If either side has no
   snap-declaration (a locally built, dangerous session snap), the policy
   check is skipped (`helpers.go` `connectChecker.check`). So
   desktop/wayland/x11 get connected.
2. **Installed later from the store (not seeded).** Gadget connections don't
   apply any more. Normal auto-connection runs, and it *always* evaluates
   policy, using the base declaration when a snap-declaration is missing
   (`autoConnectChecker.check`):
   - When `ubuntu-desktop-session` is the store-asserted snap,
     `desktop`/`wayland`/`x11` auto-connect through its slot rules
     (`allow-auto-connection: on-classic: false`). This is the case Core
     Desktop is moving to: "snaps are migrated to the store one at a time",
     per `docs/models.md`.
   - When the session snap is locally built (unasserted), the base
     declaration denies auto-connection for all three. The user has to run
     `snap connect snap-store:desktop ubuntu-desktop-session:desktop`, and the
     same for `wayland` and `x11`. A manual connect works because the policy
     check is skipped for unasserted snaps.

Either way, `snapd-control`, `desktop-launch`, `desktop-legacy`, `network`
and `opengl` connect to system slots through normal auto-connection.

## How auto-connections are requested

- Store auto-connection and super-privileged grants are requested as a
  forum post in the `store-requests` category. Reviewers vote over one week
  and need at least 2 votes in favour. A grant becomes a rule in the snap's
  snap-declaration ([Process for aliases, auto-connections and
  tracks](https://forum.snapcraft.io/t/process-for-aliases-auto-connections-and-tracks/455)).
  The gadget is described there as a separate, device-specific voice in
  auto-connection.
- `snapd-control` lets a snap fully own the device. The global store
  normally grants it only to Canonical snaps such as snap-store/App Center
  and landscape-client; anyone else needs a brand store
  ([cluemaster request,
  2026-08](https://forum.snapcraft.io/t/privileged-interface-auto-connection-request-for-cluemaster/52829);
  [QSnapStore
  request](https://forum.snapcraft.io/t/auto-connect-snapd-control-for-qsnapstore-application/20944)).
- snap-store's existing grants came from earlier requests:
  [system-observe
  (2019)](https://forum.snapcraft.io/t/request-to-allow-snap-store-to-auto-connect-to-the-system-observe-interface/9987);
  [appstream-metadata, packagekit-control, fwupd, system-files,
  personal-files
  (2020)](https://forum.snapcraft.io/t/auto-connect-request-for-snap-store/15639);
  [network-manager-observe
  (2022)](https://forum.snapcraft.io/t/autoconnect-network-manager-observe-for-the-snap-store-snap/31870).
  Its declaration today (revision 10, below) also covers `snapd-control`,
  `desktop-launch` and `ubuntu-drivers-observe`.
- None of snap-store's plug grants are constrained to `on-classic`, so they
  already apply on Core. The pieces that are specific to Core Desktop
  (desktop/wayland/x11) belong to the *slot* owner, `ubuntu-desktop-session`,
  and are already granted. **Nothing needs to be requested for snap-store.**

## Evidence

### snap-store snap-declaration (revision 10, 2026-11-13)

Fetched from
`https://assertions.ubuntu.com/v1/assertions/snap-declaration/16/gjf3IPXoRiipCu9K0kVu52f0H56fIksg`
(excerpt):

```yaml
plugs:
  appstream-metadata:      { allow-auto-connection: true }
  desktop-launch:          { allow-auto-connection: true, allow-installation: true }
  fwupd:                   { allow-auto-connection: true }
  network-manager-observe: { allow-auto-connection: true }
  packagekit-control:      { allow-auto-connection: true, allow-installation: true }
  snapd-control:           { allow-auto-connection: true, allow-installation: true }
  system-observe:          { allow-auto-connection: true }
  ubuntu-drivers-observe:  { allow-auto-connection: true }
  # also password-manager-service, personal-files, system-files
slots:
  dbus:
    allow-connection:
      - slot-attributes: { name: io.snapcraft.Store }
      - slot-attributes: { name: org.freedesktop.PackageKit }
    deny-auto-connection: true
```

### ubuntu-desktop-session snap-declaration (revision 32)

Fetched from
`https://assertions.ubuntu.com/v1/assertions/snap-declaration/16/LVkazk0JLrL0ivuHRlv3wp3bK1nAgwtN`
(excerpt):

```yaml
slots:
  desktop:
    allow-auto-connection: { on-classic: false }
    allow-connection:      { on-classic: false }
    allow-installation:    { slot-snap-type: [app] }
  wayland: # same shape
  x11:     # same shape
```

### Policy precedence (snapd `interfaces/policy/policy.go`, `ConnectCandidate.check`)

snapd checks rules in this order, and the first rule that exists for the
interface wins:

1. Plug snap-declaration.
2. Slot snap-declaration.
3. Base-declaration plug rule.
4. Base-declaration slot rule.

snap-store has no `desktop`/`wayland`/`x11` plug rule, so the session's slot
rule decides. That rule overrides the base-declaration deny.

### Base declarations and implicit slots

Upstream snapd `master`, `interfaces/builtin/*.go`:

| Interface | Implicit on | Base declaration |
|---|---|---|
| desktop | classic | slots: allowed for app/core but `deny-installation` for app. Plugs: `deny-auto-connection` + `deny-connection` when `slot-snap-type: app` |
| desktop-launch | classic ("Only implicitOnClassic since userd isn't yet usable on core") | plug `allow-installation: false`, `deny-auto-connection: true` |
| desktop-legacy | classic | auto-connect allowed |
| gsettings | classic | auto-connect allowed |
| appstream-metadata | classic | `deny-auto-connection: true` |
| packagekit-control | classic | plug `allow-installation: false`, `deny-auto-connection: true` |
| ubuntu-drivers-observe | classic (added in 2.78, per NEWS.md) | `deny-auto-connection: true` |
| snapd-control | core + classic | plug `allow-installation: false`, `deny-auto-connection: true` |
| network, opengl | core + classic | auto-connect allowed |
| wayland, x11 | classic | slots: `deny-connection` and `deny-auto-connection` when `on-classic: false` |

The fork, `canonical/ubuntu-core-desktop-snapd` (branch `desktop/26`, commit
`55d47ed`, snapd 2.76.3), differs from upstream for these interfaces:

- `desktop_launch.go` and `desktop_legacy.go` add `ImplicitOnCore: true`.
- `ubuntu_drivers_observe.go` doesn't exist. `interfaces/builtin/all.go`
  `SanitizePlugsSlots` records unknown interfaces in `BadInterfaces`, and
  `ifacestate` only emits a warning (`handlers.go`: `st.Warnf(...
  BadInterfacesSummary)`). Installation goes ahead.

### ubuntu-desktop-session snap

From `canonical/ubuntu-desktop-session-snap` (branch `desktop/26`, commit
`899b70e`), `snap/snapcraft.yaml`:

- **Top-level slots:** `desktop` (interface `desktop`), plus many session
  `dbus` slots, including `dbus-dconf` (`ca.desrt.dconf`).
- **App-level slots:** `wayland` and `x11`.
- **gsettings:** the session's own `gsettings` plug is declared as
  `interface: dbus` with name `ca.desrt.dconf`. It is connected to its own
  `dbus-dconf` slot through the gadget. There is no `gsettings`-interface
  slot.
- **No slots** for `packagekit-control`, `appstream-metadata` or
  `ubuntu-drivers-observe`.

### gnome extension plugs (snapcraft `snapcraft/extensions/gnome.py`)

- **App plugs:** `desktop`, `desktop-legacy`, `opengl`, `wayland`, `x11`,
  and `gsettings` (only for bases ≤ 24).
- **Root plugs:** content plugs for `gtk-3-themes`, `icon-themes`,
  `sound-themes` and `gnome-46-2404`, plus the `gpu-2404` plug from the base
  extension.

## Sources

- canonical/ubuntu-core-desktop @ `f81fb81`: `ubuntu-core-desktop-26-amd64.json`,
  `docs/models.md`, `build.sh` (`gnome_gadget_connections`), `build-snap.sh`
  (component list).
- canonical/ubuntu-core-desktop-snapd @ `55d47ed` (`desktop/26`):
  `interfaces/builtin/{desktop,desktop_launch,desktop_legacy,gsettings,appstream_metadata,packagekit_control,snapd_control,network,wayland,x11}.go`,
  `interfaces/builtin/all.go`, `interfaces/policy/policy.go`,
  `overlord/ifacestate/{handlers,helpers}.go`, `NEWS.md`.
- canonical/snapd `master`: `interfaces/builtin/*.go` (same set, plus
  `ubuntu_drivers_observe.go`), `NEWS.md` (2.78: "ubuntu-drivers-observe |
  add new interface").
- canonical/ubuntu-desktop-session-snap @ `899b70e` (`desktop/26`):
  `snap/snapcraft.yaml`.
- canonical/snapcraft `main`: `snapcraft/extensions/gnome.py`.
- Store assertions: `assertions.ubuntu.com` snap-declarations for
  `gjf3IPXoRiipCu9K0kVu52f0H56fIksg` (snap-store) and
  `LVkazk0JLrL0ivuHRlv3wp3bK1nAgwtN` (ubuntu-desktop-session).
- forum.snapcraft.io topics 455, 9987, 15639, 31870, 20944, 52829 (linked
  above).
- This repo: `snap/snapcraft.yaml`, `packages/app_center/lib/snapd/snap_launcher.dart`.

## Open points for verification on a Core Desktop VM

- `snap connections snap-store` after a fresh image, and again after
  `snap remove snap-store && snap install snap-store`. This confirms paths 1
  and 2 above.
- Whether `PrivilegedDesktopLauncher` (userd) works on Core Desktop now that
  `desktop-launch` is implicit there. The upstream comment says userd "isn't
  yet usable on core".
- The `snap install` warning text for `ubuntu-drivers-observe` on snapd
  2.76.3.
