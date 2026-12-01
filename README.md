## Gentoo installer (fork of oddlama/gentoo-install)

A guided installer for a **real, handbook-style Gentoo system**: pick options in a Gentoo-themed
menu, press *Review and install*, and get a bootable machine with users, networking and (optionally)
a desktop. Works with systemd or OpenRC, EFI (recommended) or legacy BIOS, ext4/btrfs/ZFS,
LUKS and mdraid.

![](contrib/screenshot_configure.png)

### What is different from upstream

- **Gentoo-themed TUI** (purple/lavender, also recolors the Linux console palette; disable with `GENTOO_INSTALL_NO_THEME=1`).
- **Accounts**: a regular user (wheel/audio/video/... groups, optional sudo) and a root account that is
  set, locked (sudo only) or asked for during install. Passwords are stored as salted SHA-512 hashes.
- **No SSH.** No sshd, no authorized keys, no initramfs sshd.
- **Bootloader**: systemd-boot or GRUB (EFI); syslinux for BIOS.
- **Desktop + login screen**: KDE Plasma, GNOME, Xfce or COSMIC (experimental, community overlay), with a choice of SDDM, GDM, LightDM or cosmic-greeter, PipeWire, and your choice of browser (Firefox, LibreWolf, Zen, Waterfox, Mullvad) and terminal (kitty, foot, Alacritty, WezTerm, Ghostty or the desktop's own). Selects the matching
  gentoo desktop profile via `eselect profile` and updates `@world`, as the handbook does.
- **Network**: iwd (`iwctl`, Wi-Fi + ethernet), NetworkManager, or wired-only (DHCP/static).
  Wi-Fi networks you joined with `iwctl` in the live ISO can be copied to the new system.
- **Native Gentoo setup instead of hand-rolled boot files**: systemd-boot + `installkernel` + dracut on EFI,
  so *kernel upgrades stay bootable automatically* (no manual initramfs/kernel copying).
  The ESP is mounted at `/boot` (1 GiB), which also works with an encrypted root.
- **USE-flag/keyword problems are handled automatically**: portage's autounmask writes the needed changes to `/etc/portage`, they are merged with `etc-update`, and the emerge is retried. Real failures (blockers, compile errors) are logged and skipped, or drop into a shell/retry prompt if you turn auto-skip off.
- **Dependency cycles are handled too**: portage's suggested temporary USE changes (e.g. `pillow -truetype`) are applied automatically and reverted at the end of the install.
- **Sane portage defaults**: stable branch (not `~arch`), `MAKEOPTS` from cores/RAM, `VIDEO_CARDS`
  auto-detected, optional official **binary package host** (signature-checked) for fast installs.
- **Better partitioning**: the default layout is sized for the machine (swap from RAM) with a 1 GiB boot partition and a btrfs root split into `home`, `snapshots`, `log` and `cache` subvolumes (one passphrase if encrypted). A **custom partitioning editor** lets you add, resize, reorder and delete partitions with ext4/btrfs/swap and per-mountpoint control, with a live preview of the resulting table.
- **Reworked menu**: sections, a live status line, a layout preview and a final review screen before anything is written.
- **Extras**: optional Flatpak with Flathub (plus the Discover app store on KDE Plasma), the xone Xbox wireless driver, and NVIDIA's proprietary driver with open kernel modules (auto-selected for RTX 50 series).
- **Bug fixes** (partition numbers >= 10, `-c` config option, DNS symlink for systemd-resolved, unchecked downloads, ...).

### Install Gentoo: exact commands

Everything below is typed in the **live environment** (an [Arch Linux ISO](https://archlinux.org/download/) is the recommended one) as root. **The disk you select will be erased.**

**1. Boot the ISO in UEFI mode** and check it:

```bash
ls /sys/firmware/efi >/dev/null && echo "UEFI ok" || echo "booted in BIOS mode"
```

**2. Connect to the internet.** Ethernet works automatically. For Wi-Fi:

```bash
iwctl
# inside iwctl:
#   device list
#   station wlan0 scan
#   station wlan0 get-networks
#   station wlan0 connect "YourNetwork"
#   exit
ping -c 2 gentoo.org
```

**3. Install the tools and download the installer:**

```bash
pacman -Sy --needed git dialog
git clone https://github.com/zeylorya/gentoo-forge
cd gentoo-forge
```

**4. Configure.** This opens the menu and writes `gentoo.conf`. Pick your disk, init system, bootloader, desktop, user and kernel, then choose **>> Review and install**:

```bash
./configure
```

**5. Install.** (Skip this if you chose *Review and install*, it already starts the install.) It asks for confirmation before it touches the disk:

```bash
./install
```

**6. Reboot into the new system:**

```bash
umount -R /tmp/gentoo-install/root 2>/dev/null
reboot
```

Remove the USB/ISO when the machine restarts.

**If something is wrong after the install** you can re-enter the system any time from the live ISO:

```bash
cd gentoo-forge
./install --chroot /tmp/gentoo-install/root
```

(If the live ISO was rebooted, mount the new root at `/tmp/gentoo-install/root` and the EFI partition at `/tmp/gentoo-install/root/boot` first.)

Always try it in a VM first (`tests/create-vm-gentoo.sh`). A desktop install wants at least 40 GB of disk and 4 GiB of RAM. You can also write `gentoo.conf` by hand from `gentoo.conf.example` and run `./install`.

### Tuned kernel (optional)

By default the prebuilt `gentoo-kernel-bin` is installed. In `./configure` set **Kernel** to *Tuned* (or `KERNEL_TYPE=tuned` in `gentoo.conf`) to compile `gentoo-sources` during the install instead (roughly 15 to 60 minutes):

| Option | Values | What it does |
|---|---|---|
| `KERNEL_CPU_OPT` | `native` (default), `x86-64-v3`, `generic` | Optimises for this CPU. `native` kernels may not boot on other CPUs. |
| `KERNEL_PREEMPT` | `dynamic` (default), `full`, `lazy` (6.13+), `voluntary`, `none` | Preemption model. `dynamic` is full preemption you can change at boot with `preempt=`. |
| `KERNEL_HZ` | `1000` (default), `300`, `250`, `100` | Timer frequency. |
| `KERNEL_SCHED_EXT` | `false` (default), `true` | Builds sched_ext so BPF schedulers (`scx_*`) can be loaded. Needs BTF and `pahole`, longer build. |
| `KERNEL_MODULES` | `live` (default), `full` | `live` keeps only the modules the live system uses, `full` keeps all of them. |

The kernel starts from the live system's config, keeps boot-critical drivers (NVMe/SATA/virtio, ext4/btrfs/FAT, EFI, LUKS/RAID) built in, adds USB, input, sound, Wi-Fi, Bluetooth and GPU (AMD/Intel) drivers, and is installed through `installkernel` + dracut like the distribution kernel. If the build fails, the distribution kernel is installed instead. ZFS root always uses the distribution kernel. This path is untested on real hardware, so try it in a VM first.

### Failed commands are skipped automatically

With `AUTO_SKIP_FAILED_COMMANDS=true` (default; toggle in the menu) a failing command is logged and the install continues. The skipped commands are listed at the end and saved in `/root/skipped-commands.log`, so you can fix them afterwards from the booted system. Disk partitioning and formatting failures still stop the install, because carrying on would be unsafe. Set it to `false` to get the old interactive shell/retry/abort/continue prompt.

### What the installer does

1. Partitions and formats the disk (optionally LUKS / RAID / ZFS / btrfs), downloads and GPG-verifies the stage3.
2. In the chroot: creates accounts, syncs portage, sets locale/timezone/hostname, writes `make.conf`
   (`MAKEOPTS`, `VIDEO_CARDS`, binhost `FEATURES`), selects the profile, updates `@world`.
3. Installs firmware, `installkernel`, dracut and `gentoo-kernel-bin`; installs the bootloader.
4. Sets up networking, sudo and the desktop; enables the needed services.

### Optional desktop extras (`contrib/`)

Not installed by the installer; copy them in after the first boot if you want them.

- `contrib/quickshell/shell.qml`: lavender/black Quickshell bar for niri (niri and Quickshell are in the GURU overlay and need `~amd64` keywords; for Quickshell either accept `dev-cpp/cpptrace ~amd64` or build with `-crash-handler`). Untested on a real niri session.
- `contrib/quickshell-hyprland/`: a fuller Quickshell shell for Hyprland (see its own README). Hyprland is no longer in the main Gentoo tree; it comes from the `hyproverlay` overlay.
- `contrib/gentoo.dialogrc`: the TUI colour theme.

### Updating the kernel

Nothing special: `emerge -auDN @world` pulls a new `gentoo-kernel-bin`, and `installkernel`
generates the initramfs and the systemd-boot entry for it (EFI) or updates the syslinux boot
partition via a hook (BIOS). Old kernels stay selectable in the boot menu until you clean them up
(`eclean-kernel` / `emerge --depclean`).

### Notes and limits

- **GNOME Boxes / VMs:** enable EFI/UEFI for the VM (Boxes: look for the EFI option in the VM's or app preferences, naming varies by version); BIOS also works but is least tested. Pick the `qxl` or `virgl` graphics option (auto-detected).
- **COSMIC is experimental:** not in the main tree; installed from `fsvm88/cosmic-overlay` and compiled from source (several hours).
- **EFI is the well-trodden path.** BIOS uses syslinux on a small FAT partition plus a kernel hook; it is the least tested.
- Binary packages only match with the default USE flags and the stable branch; anything else is compiled.
  With the binhost, native `CPU_FLAGS_X86` are not set, so pre-built packages stay usable.
- **NVIDIA:** choosing `nvidia` as video card installs the proprietary driver with the open kernel modules (required for RTX 50 series, selected automatically for them); nouveau is blacklisted then. Other cards use the open-source drivers.
- **Flatpak:** the option installs `sys-apps/flatpak` and adds Flathub. Flatpak apps (Steam, Discord, ...) are managed with `flatpak` or, on Plasma, the Discover store, which only lists Flatpak apps; normal Gentoo packages still use `emerge`. If Flathub cannot be reached during the install, run `flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo` after the first boot.
- **xone (Xbox wireless):** built from the GURU overlay as an out-of-tree module; if it fails, the install continues and prints a warning.
- On OpenRC, PipeWire has to be started per session (see the gentoo wiki, `gentoo-pipewire-launcher`).
- Optional desktop packages that do not exist in the tree at install time are skipped with a warning
  instead of aborting the installation.

### Troubleshooting

If an `emerge` fails it is skipped and listed at the end (see above). With `AUTO_SKIP_FAILED_COMMANDS=false` the installer asks what to do instead.
You can re-enter the finished or half-finished system at any time with `./install --chroot /tmp/gentoo-install/root`.
See the upstream project for a more detailed FAQ on disk layouts, LUKS and ZFS.

### License

MIT, see `LICENSE`. Based on [oddlama/gentoo-install](https://github.com/oddlama/gentoo-install).
