# Drivers and codecs as snaps on Ubuntu Core Desktop

Research for wayfinder ticket `core-desktop/02` ("Drivers and codecs as snaps on
Core Desktop"). Gathered 2026-11-26.

## TL;DR

| App Center surface (classic) | Mechanism on classic | Snap equivalent on Core Desktop |
| --- | --- | --- |
| **Drivers** (NVIDIA etc.) | `com.ubuntu.Drivers` D-Bus (ubuntu-drivers-common) recommends debs by modalias; PackageKit installs them | **Payload: yes.** `pc-kernel` *components* (`nvidia-<ver>-{erd,uda}-ko` + `-user`, `nouveau-ko`), installed through snapd's REST API. **Recommendation/detection: no equivalent.** Nothing maps hardware to a component today. |
| **Media Support** (`ubuntu-restricted-addons`, `gstreamer1.0-fdkaac`) | PackageKit installs debs | **None.** There is no system-wide codec snap. Each snap bundles its own codecs, or plugs a per-app content snap such as `ffmpeg-2404`. |
| **GStreamer `--gst` flow** (`InstallGStreamerResources`) | Host app → `gst-install-plugins-helper` → `pk-gstreamer-install` → session `org.freedesktop.PackageKit` (our `packagekit-session-installer` slot) | **None, and no caller.** Nothing on Core Desktop calls it. Snapped apps can't reach the host helper, and the debs it would install don't exist there. |
| **Firmware** | launches the `firmware-updater` snap | Unchanged. It is already snap-based. |

## 1. Image composition (what is on Core Desktop)

The `ubuntu-core-desktop` repo (default branch `desktop/26`) builds UC26 GNOME and
KDE images. The amd64 model lists these snaps: `pc-desktop`, `pc-kernel` (26/stable),
`snapd`, `core26-desktop`, `ubuntu-desktop-session`, `core26`, `core24`,
`network-manager`, `bare`, `gtk-common-themes`, `gnome-46-2404`, `mesa-2404`,
`avahi`, `bluez`, `upower`, `udisks2`, `snap-store` (2/stable) and
`ubuntu-desktop-init`. The `pc-kernel` entry has **no `components` stanza**, so no
NVIDIA driver is preseeded.
— <https://github.com/canonical/ubuntu-core-desktop/blob/desktop/26/ubuntu-core-desktop-26-amd64.json>,
<https://github.com/canonical/ubuntu-core-desktop/blob/desktop/26/README.md>

The image uses a patched snapd: "`snapd` → ubuntu-core-desktop-snapd:26, a branch of
snapd with additional changes not yet merged to mainline" (README table).

The repo's issue tracker has no issues matching "nvidia", "codec" or "gstreamer"
(GitHub search API, 2026-11-26). The `ubuntu-desktop-session` snap (branch
`desktop/26`) has no reference to `gstreamer`, `packagekit`, `nvidia`,
`ubuntu-drivers`, `gpu-2404` or codecs in its tree.
— <https://github.com/canonical/ubuntu-desktop-session-snap/tree/desktop/26>

## 2. Drivers: kernel snap components

### 2.1 What exists

Snap components are optional parts of a snap, installed alongside the host snap with
`snap install <snap>+<comp>`. They need snapd 2.67+. Asserted components refresh in
lockstep with the host snap's revision.
— <https://snapcraft.io/docs/how-to-guides/manage-snaps/using-components/>

snapd defines two component types: `standard` and `kernel-modules`. The
`kernel-modules` type is only allowed on `type: kernel` snaps.
— snapd `snap/types.go` (`StandardComponent`, `KernelModulesComponent`),
`snap/info_snap_yaml.go` (L373: `KernelModulesComponent: {TypeKernel}`),
<https://github.com/canonical/snapd>

The Snap Store's `pc-kernel` channel map for amd64, queried 2026-11-26 via
`api.snapcraft.io/v2/snaps/info/pc-kernel?fields=revision,resources`:

- **26/stable** (rev 3935, used by Core Desktop): `nouveau-ko`,
  `nvidia-{580,590,595}-{erd,uda}-ko` (`kernel-modules`), and
  `nvidia-{580,590,595}-{erd,uda}-user` (`standard`).
- **24/stable** (rev 3908): `nouveau-ko`, `nvidia-{550,570,580}-erd-{ko,user}`.

So on 26 there are both **UDA** (desktop) and **ERD** (server/datacenter) NVIDIA
streams. The UDA ones are what a desktop would want.

How they fit together, from the Ubuntu Core CUDA guide:

```
snap components pc-kernel
snap install pc-kernel+nvidia-580-erd-ko pc-kernel+nvidia-580-erd-user
modprobe nvidia_drm modeset=1 ; modprobe nvidia_uvm
snap install mesa-2404
```

The `-user` component publishes the NVIDIA userspace through the kernel's
`kernel-gpu-2404` content. `mesa-2404` re-exports that content
(`$SNAP_DATA/kernel-gpu-2404`) through its `gpu-2404` content slot. Apps consume it
with a `gpu-2404` content plug (`default-provider: mesa-2404`). An image can preseed
drivers through `"components": {"nvidia-…-ko": {"presence": "required"}, …}` on the
`pc-kernel` entry of the model.
— <https://documentation.ubuntu.com/core/how-to-guides/cuda-workloads>

From the kernel-team patch that introduced the components:

- nouveau conflicts with nvidia, so nouveau was moved into its own component. The
  pc-kernel install hook installs `nouveau-ko` by default when no NVIDIA graphics
  component is present.
- Component hooks copy modules into `$SNAP_DATA/$(uname -r)/graphics`.
- The `-user` hook fills the `kernel-gpu-2404` directory and drops a sentinel file
  there, so consumers get notified of changes.

— <https://lists.ubuntu.com/archives/kernel-team/2025-February/156998.html>

A later patch added a **`pc-kernel` configure hook**. It works like this:
"Drivers can be selected manually with `snap set nvidia-stream=<driver>`, and
selection is intended to be done by ubuntu-drivers once components are available
on hybrid." The hook installs `nvidia-<stream>-ko` and its userspace component, or
only `nouveau-ko` when the value is `nouveau`. It switches between components that
are already installed, and handles EOL streams through an `eol` file. An invalid
value makes the hook fail, and also any later `pc-kernel` refresh.
— <https://lists.ubuntu.com/archives/kernel-team/2025-June/160838.html>

(*Not verified:* the exact accepted `nvidia-stream` values for the 26 track, for
example `580-uda` vs `580`. The patch text says the userspace component is
`-server`, while the store names it `-user`. Check this on a VM.)

The older UC22 approach (`nvidia-assemble` + `nvidia-core22`) is documented as
"deprecated and unsupported". It is not relevant to UC26.
— same CUDA guide.

### 2.2 Discovery and install via snapd REST API

Listing: `snap components` uses the snap list API (`GET /v2/snaps`, or with
`?snaps=pc-kernel`) and reads each snap's `components` array. A component counts as
**installed** when it has an `install-date`, and as **available** otherwise.
— snapd `cmd/snapd/cli/cmd_components.go` (`cmdComponents.Execute`).

Each component object has these fields: `name`, `type` (`standard` |
`kernel-modules`), `version`, `summary`, `description`, `revision`,
`installed-size`, `install-date`.
— snapd `client/components.go` (`type Component`), `client/packages.go`
(`Snap.Components`).

Install/remove: send `POST /v2/snaps/{name}` with
`{"action":"install","components":["nvidia-580-uda-ko","nvidia-580-uda-user"]}`.
For multi-snap requests, send `POST /v2/snaps` with a
`{"components": {"pc-kernel": [...]}}` map. Only `install`, `remove` and `refresh`
are allowed with components. If the snap is already installed, `install` adds only
the missing components. The async change's `api-data` carries `"components"`.
— snapd `daemon/api_snaps.go` (`snapInstruction.CompsRaw`,
`setCompsFromRawList`/`setCompsFromRawMap`, action validation, `api-data`),
`client/snap_op.go` (`Install(name, components, …)`, `InstallMany(…, map…)`).

Driver selection through the configure hook would be
`PUT /v2/snaps/pc-kernel/conf {"nvidia-stream": "…"}` (the standard snap
configuration endpoint). App Center already plugs `snapd-control`, which covers both
calls.

**Gap in our dependency:** `snapd.dart` (pinned `^0.7.8`, upstream `main` is 0.7.9)
has no component support. Its `SnapdClient` source contains no `components` field
or parameter. We'd have to add that upstream, or call the REST API directly.
— <https://github.com/canonical/snapd.dart/blob/main/lib/src/snapd_client.dart>,
`packages/app_center/pubspec.yaml`.

### 2.3 Detection / recommendation: **no snap equivalent today**

On classic, the Drivers page calls `com.ubuntu.Drivers.drivers()`
(`packages/app_center/lib/drivers/drivers_service.dart`). That service comes from
ubuntu-drivers-common and matches device modaliases against deb `Modaliases`
metadata. ubuntu-drivers-common (HEAD `ffb948b`, 2026-10-07) has **no** reference to
snaps, `pc-kernel`, components or `nvidia-stream`. The "selection by ubuntu-drivers"
in the kernel patch is stated as future intent, for "hybrid" systems.
— <https://github.com/canonical/ubuntu-drivers-common>

So on Core Desktop:

- No `com.ubuntu.Drivers` service exists, since the image has no
  ubuntu-drivers-common and no deb userland.
- Components carry no hardware match metadata, only name, type, summary and
  description.

App Center would have to choose the driver itself. That means detecting an NVIDIA
GPU (PCI vendor `10de`) and picking a stream, either a fixed UDA stream or the
newest one, from the `components` list. Alternatively we keep Drivers hidden on Core
until ubuntu-drivers (or something similar) learns about components.

## 3. Codecs / "Media Support"

### 3.1 Snaps never use host codecs

The GNOME extension's launcher sets
`GST_PLUGIN_PATH=$SNAP/usr/lib/$ARCH/gstreamer-1.0` and
`GST_PLUGIN_SYSTEM_PATH=$SNAP_DESKTOP_RUNTIME/usr/lib/$ARCH/gstreamer-1.0`. So a
snapped app loads plugins only from itself and from its GNOME content snap.
— <https://github.com/canonical/snapcraft-desktop-integration/blob/main/common/desktop-exports>
(L139–143)

This holds on classic too: the "Media Support" debs only help unconfined host apps.

### 3.2 What the runtimes ship

- `gnome-46-2404` (core24, the runtime of App Center and of most GNOME-extension
  snaps, and it is in the Core Desktop model): `gstreamer1.0-gl`, `-plugins-base`,
  `-plugins-good`, `-pipewire`. There is **no** `-plugins-bad`, `-plugins-ugly`,
  `-libav`, or fdk-aac/restricted codecs.
  — <https://github.com/ubuntu/gnome-sdk/blob/gnome-46-2404/snap/snapcraft.yaml>
  (L164–167). Confirmed locally: `/snap/gnome-46-2404/current` has no libav
  GStreamer plugin.
- `gnome-core26` (core26 runtime, branch `gnome-core26`) adds `gstreamer1.0-gtk4`
  and `gstreamer1.0-plugins-extra`, but still no ugly/libav/restricted codecs.
  — <https://github.com/ubuntu/gnome-sdk/blob/gnome-core26/snap/snapcraft.yaml>
  (L177–182).
- `ffmpeg-2404` / `ffmpeg-2204`: content snaps published by **snapcrafters**
  (community, not Canonical). They are "meant to be consumed with the gnome
  extension". An app opts in with its own content plug. This is a per-app build-time
  choice, not something a user installs to enable codecs system-wide.
  — Snap Store info API, `api.snapcraft.io/v2/snaps/info/ffmpeg-2404`.
- No `gstreamer-2404` or `codecs-2404` snap exists in the store (404, 2026-11-26).

**Conclusion: "Media Support" has no snap equivalent.** Codec coverage on Core
Desktop is whatever each app snap bundles or plugs. App Center has nothing it can
install that changes codec support for other apps.

## 4. Who calls `InstallGStreamerResources`? **Nobody on Core Desktop.**

The chain on classic:

1. An app (e.g. Totem) calls gst-plugins-base `gst_install_plugins_async()`.
2. That execs `$GST_INSTALL_PLUGINS_HELPER`, defaulting to
   `/usr/libexec/gst-install-plugins-helper`.
   — gst-plugins-base `gst-libs/gst/pbutils/install-plugins.c` L113–128, L500–502,
   <https://gitlab.freedesktop.org/gstreamer/gstreamer/-/blob/main/subprojects/gst-plugins-base/gst-libs/gst/pbutils/install-plugins.c>
3. On Ubuntu that path is a symlink to `pk-gstreamer-install` (deb
   `gstreamer1.0-packagekit`). Verified on a 26.10 classic host:
   `/usr/libexec/gst-install-plugins-helper -> pk-gstreamer-install`.
4. `pk-gstreamer-install` calls session-bus `org.freedesktop.PackageKit`
   `/org/freedesktop/PackageKit` `Modify2.InstallGStreamerResources`, falling back
   to `Modify`.
   — <https://github.com/PackageKit/PackageKit/blob/main/contrib/gstreamer-plugin/pk-gstreamer-install.c>
   (L282–327)
5. Our `packagekit-session-installer` (slot `packagekit-session`, see
   `snap/snapcraft.yaml`) owns that name and launches `snap-store --gst …`. The app
   then resolves resources via PackageKit `WhatProvides` and installs debs
   (`packages/app_center/lib/gstreamer/gstreamer_model.dart`).

On Core Desktop every app is a snap:

- Inside a snap, `/usr/libexec` is the base snap. `core24` has no
  `gst-install-plugins-helper` (checked locally: `/snap/core24/current/usr/libexec`
  contains only core, coreutils, netplan, p11-kit, plymouth, polkit-agent-helper-1
  and sudo).
- `gnome-46-2404` has no gst helper in `usr/libexec`.
- `ubuntu-desktop-session` ships no PackageKit/gst bits (§1).

So step 2 fails with `GST_INSTALL_PLUGINS_HELPER_MISSING` and the request never
reaches the session bus. Even if it did, step 5 needs PackageKit and debs, which
don't exist on Core. **No snap-native "install missing codec" protocol exists.**

## 5. Firmware precedent in App Center

`packages/app_center/lib/addons/firmware_updater_provider.dart` watches
`snapLocalStateProvider('firmware-updater')` (`kFirmwareUpdaterSnapName` in
`constants.dart`). If that snap is installed and launchable, the provider exposes a
`SnapLauncher`. It is snapd-only and a plain "is this snap installed, then launch
it" check. It isn't a component precedent, but it shows that an Add-ons entry can be
backed purely by snapd local state. A Core Drivers entry could follow the same
pattern: read `pc-kernel`'s `components` from snapd local state, and install with the
component REST call.

## 6. Implications for the map

- **Drivers on Core:** possible, served by `pc-kernel` NVIDIA components through
  snapd, but App Center must own the detection. This needs component support in
  `snapd.dart`. Open choices: UDA vs ERD stream, raw component install vs the
  `nvidia-stream` configure option, and whether a reboot or `modprobe` step is
  needed (verify on VM).
- **Media Support on Core:** hide it. There is no snap equivalent.
- **GStreamer `--gst` on Core:** dead path. Nothing will call it. The
  `packagekit-session` slot/daemon can stay inert. This answers the map's
  "Not yet specified" item about the daemon: nothing to re-purpose.
- **Firmware:** unchanged.

## Unverified / to check on a Core Desktop VM

- Accepted `nvidia-stream` values on the 26 track, and whether the configure hook is
  present in rev 3935.
- Whether installing `-ko`/`-user` components needs a reboot, or whether gnome-shell
  in `ubuntu-desktop-session` picks up the NVIDIA userspace through `mesa-2404`.
- Whether the patched Core Desktop snapd changes the component APIs.
