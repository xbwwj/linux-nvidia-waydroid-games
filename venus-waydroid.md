# Using waydroid with virtio-gpu venus

> [!NOTE]
>
> `redroid` is recommended in favor of `waydroid` for Venus case. See [suboptimal.md][suboptimal].

## Install Waydroid

First, follow the steps in [suboptimal.md][suboptimal] to create a virtual machine with virtio-gpu and venus enabled.

Second, install a full featured desktop environment like `gnome`. Lightweight compositors like `sway` does not work well in virtual machines.

```bash
sudo pacman -S gnome
systemctl enable --now gdm
```

Third, ensure audio dependencies.

```bash
sudo pacman -S pipewire pipewire-alsa pipewire-pulse
systemctl --enable --user pipewire-pulse
```

Fourth, install `waydroid`. You need a normal user and AUR helper like `paru`.

<details>
<summary>To install <code>paru</code></summary>

```bash
sudo pacman -S git
git clone https://aur.archlinux.org/paru-bin.git
cd paru-bin
makepkg -si
```

</details>

```bash
paru -S waydroid
sudo waydroid init
```

> [!NOTE]
>
> For users with restricted network (e.g. China mainland), you may need to use a https proxy.
> You can access the proxy on your host with ip address `10.0.2.2`.
>
> ```bash
> # for normal commands
> export https_proxy=http://$host:$port
> # for sudo
> sudo https_proxy=http://$host:$port command
> ```

Waydroid is now ready.

```bash
systemctl enable --now waydroid-container
waydroid show-full-ui
```

## Host adb access setup

You will need extra network setup if want to connect to waydroid from host (for e.g. game automation).

First, open waydroid **Android Settings-> About** to find the Waydroid IP address and assign it to `$LXC_ADDR`.

```bash
export LXC_ADDR=192.168.240.112
```

Second, use `ip addr` to find out address of `waydroid0` interface.

```bash
export WAYDROID0_ADDR=192.168.240.1
```

Third, use `iptables` to forward host access to Waydroid container.

```bash
# 1. forward 5555 to waydroid container
sudo iptables -t nat -A PREROUTING -p tcp --dport 5555 -j DNAT --to-destination ${LXC_ADDR}:5555
sudo iptables -t nat -A OUTPUT -p tcp --dport 5555 -j DNAT --to-destination ${LXC_ADDR}:5555

# 2. allow forward
sudo iptables -I FORWARD -d ${LXC_ADDR} -p tcp --dport 5555 -j ACCEPT
sudo iptables -I FORWARD -s ${LXC_ADDR} -p tcp --sport 5555 -j ACCEPT

# 3. nat for back traffic
sudo iptables -t nat -A POSTROUTING -s ${LXC_ADDR} -p tcp --sport 5555 -j SNAT --to-source ${INTERFACE_ADDR}
```

Also ensure that you have `-net user,hostfwd=tcp::5555-:5555` in your vm args.

You can now `adb connect localhost:5555` on your host.

[suboptimal]: ./suboptimal.md
