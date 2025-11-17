# Suboptimal approaches

1. Android emulator (AVD/Genymotion)
1. virtio-gpu venus
1. virtio-gpu rutabaga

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

Waydroid requires a running Wayland session. But running nested Desktop environment on both host and guest may be cumbersome (key jamming). Extra `iptables` forwarding is also required for waydroid adb to work.

For the virtio-gpu venus case, run `redroid` in a headless VM and `scrcpy` to it on host may be a better option.

### Create a virtual machine with OpenGL and Vulkan support

In this subsection, I'll show you steps to create a Arch Linux virtual machine with opengl and vulkan support.

First, download the Arch Linux installation image iso from the mirror list on <https://archlinux.org/download/>, rename it to `archlinux-x86_64.iso`.

Second, create a disk image for the virtual machine.

```bash
qemu-img create -f qcow2 disk.qcow2 128G
```

Third, write a start script `run.sh`.

```bash
# run.sh
qemu-system-x86_64                                               \
    -enable-kvm                                                  \
    -M q35                                                       \
    -smp 4                                                       \
    -m 4G                                                        \
    -cpu host                                                    \
    -net nic,model=virtio                                        \
    -net user,hostfwd=tcp::2222-:22,hostfwd=tcp::5555-:5555      \
    -device virtio-gpu-gl,hostmem=4G,blob=true,venus=true        \
    -display gtk,gl=on                                           \
    -usb -device usb-tablet                                      \
    -object memory-backend-memfd,id=mem1,size=4G                 \
    -machine memory-backend=mem1                                 \
    -hda disk.qcow2                                              \
    -cdrom archlinux-x86_64.iso
```

Fourth, in the popup vm window, run `archinstall` command and follow its instructions. In `Kernels` menu, remember to select `linux-zen`.

> [!NOTE]
>
> Before you run the `archinstall`, you may need to modify `/etc/pacman.d/mirrorlist` if you are in restricted network (e.g. China mainland).

Fifth, reboot and install gpu packages for virtio-gpu.

```bash
pacman -S vulkan-virtio vulkan-tools less
```

You can now check vulkan installation with `vulkaninfo | less`.

### Run redroid on virtual machine

> [!NOTE]
>
> `redroid` is recommended in favor of `waydroid` for Venus case. If you do want to use `waydroid`, see [venus-waydroid.md](./venus-waydroid.md).

First, install and enable `docker`.

```bash
pacman -S docker
systemctl enable --now docker
```

Second, create a directory to persist android files.

```bash
mkdir ~/data
```

Third, pull and run the android image. Newer versions may may have compatbility issues with `scrcpy` and games.

```bash
docker run -itd --rm --privileged \
    -v ~/data:/data \
    -p 5555:5555 \
    redroid/redroid:13.0.0_64only-latest \
    androidboot.redroid_width=1920 \
    androidboot.redroid_height=1080 \
    androidboot.redroid_dpi=480 \
    androidboot.redroid_gpu_mode=host
```

> [!NOTE]
>
> You may need to setup https proxy for docker daemon if you are in a restricted network (e.g. China mainland). You can access proxy on your host machine with ip address `10.0.2.2`.
>
> ```conf
> # /etc/systemd/system/docker.service.d/http-proxy.conf
> [Service]
> Environment="HTTPS_PROXY=http://<host>:<port>"
> ```

Run `docker ps -a` to check if redroid runs successfully.

### Access from host and play games

To connect from host,

```bash
adb connect localhost:5555
```

To show UI,

```bash
scrcpy
```

To install game,

```bash
adb install /path/to/game.apk
```

You can directly install aarch64 games as redroid images ships `libhoudini` translation layer by default.

### Better headless user experience

We are now opening four windows to actually play the game:

1. the terminal window running `run.sh`
1. the qemu window
1. the terminal window running `scrcpy`
1. the scrcpy window

In fact, the first three is unnecessary.

First, install and enable `openssh` in virtual machine.

```bash
pacman -S openssh
systemctl enable --now sshd
```

You can now run `run.sh` in backend and only connect to it with ssh when needed.

```bash
./run.sh & disown
ssh -p 2222 <user>@localhost
```

Second, add `--restart always` option to docker command to make it starts automatically.

Third, add `-nographic` to qemu command to disable the QEMU window.

Fourth, you can avoid scrcpy blocking terminal window by running it from application launchers like `dmenu` or `rofi`.

## virtio-gpu rutabaga

Rutabaga may be the most exciting one among the three suboptimal approaches.
Though it's still virtualized solution. It provides better performance than virglrenderer, and enables tight integration with host Wayland session.

documentatoin: <https://www.qemu.org/docs/master/system/devices/virtio/virtio-gpu.html#virtio-gpu-rutabaga>

However, as of QEMU version 10.1.2, there are bugs in packaging (confirmed on NixOS and ArchLinux), leading to a panic when using `gfxstream-vulkan=on`. A custom build of QEMU is required to make it actually work.

Upstream issue: <https://gitlab.com/qemu-project/qemu/-/issues/2418>.

The crosvm may be better for this case.
It is easier to build and is prepackaged for several distribution (e.g. Nix).

TODO: find out how to run crosvm and sommelier.
