# Suboptimal approaches

1. Android emulator (AVD/Genymotion)
1. virtio-gpu venus
1. virtio-gpu rutabaga + wayland forwarding

## Android emulator

Android emulator is the easiest way to start. There are mainly two emulator on Linux: AVD and genymotion.

The AVD is opensourced. However, its UI is bad. The floating tooltip works bad with Wayland compositors and is not configurable. Its game performance is also bad and often break my compositor. CLI and manual config file editing is the only interface if you want to use without a full Android Studio installation (not compatible with Wayland also).

The Genymotion is easier to start with. But it does not support aarch64 games.

## Virtio-gpu Venus

> [!NOTE]
>
> This is currenyly the most reliable way.

QEMU supports paravirtualized GPU through virtio-gpu virglrenderer. In addition to OpenGL, the Vulkan is also supported throught Venus.

documentation: <https://www.qemu.org/docs/master/system/devices/virtio/virtio-gpu.html#virtio-gpu-virglrenderer>.

TODO: write steps to run a arch VM.

Waydroid requires a running Wayland session. But running nested Desktop environment on both host and guest may be cumbersome (key jamming). Extra `iptables` forwarding is also required for waydroid adb to work.

For the virtio-gpu venus case, run `redroid` in a headless VM and `scrcpy` to it on host may be a better option.

## virtio-gpu rutabaga

Rutabaga may be the most exciting one among the three suboptimal approaches.
Though it's still virtualized solution. It provides better performance than virglrenderer, and enables tight integration with host Wayland session.

documentatoin: <https://www.qemu.org/docs/master/system/devices/virtio/virtio-gpu.html#virtio-gpu-rutabaga>

However, as of QEMU version 10.1.2, there are bugs in packaging (confirmed on NixOS and ArchLinux), leading to a panic when using `gfxstream-vulkan=on`. A custom build of QEMU is required to make it actually work.

Upstream issue: <https://gitlab.com/qemu-project/qemu/-/issues/2418>.

The crosvm may be better for this case.
It is easier to build and is prepackaged for several distribution (e.g. Nix).

TODO: find out how to run crosvm and sommelier.
