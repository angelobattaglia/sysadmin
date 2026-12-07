# Arch Linux

These are my notes for installing Arch Linux from scratch on a UEFI machine (in my case a ThinkPad T440p).

The official [Installation guide](https://wiki.archlinux.org/title/Installation_guide) on the Arch Wiki is always the most up-to-date source, so keep it open in another tab. What this page adds is the *why* behind each step, plus the little things that tripped me up along the way.

If you want to really understand what's going on under the hood, the [Gentoo AMD64 Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64) is worth a read too. Gentoo makes you do everything by hand, so its explanations of partitioning, chroot and bootloaders go deeper than most.

## Before you start

You'll need:

- A USB stick with the Arch ISO written to it. The [Bootable USB](bootable_usb.md) page covers how to do that with `dd`.
- A way to get online during the install: an Ethernet cable, Wi-Fi, or your phone's hotspot.
- A disk you're happy to wipe. **Everything on it will be erased.**

> **About disk names:** I use `/dev/sda` throughout, because that's what the T440p's SATA drive is called. NVMe drives are named differently: the disk is `/dev/nvme0n1` and its partitions are `/dev/nvme0n1p1`, `/dev/nvme0n1p2` and so on. Swap those in wherever you see `/dev/sda1`, `/dev/sda2`, ...

Boot from the USB stick (on ThinkPads, press F12 at power-on to get the boot menu). You'll end up at a root shell with a `root@archiso` prompt. Everything below starts from there.

## 1. Set the keyboard layout

The live system starts with a US keyboard layout. If yours is different, fix this first: otherwise characters like `/`, `-` and `|` end up on the wrong keys and every command becomes a guessing game.

List the available layouts (here filtered down to the Italian ones):

```shell
localectl list-keymaps | grep '^it'
```

Then load the one you want:

```shell
loadkeys it
```

This only lasts until the next reboot. We'll make it permanent for the installed system in step 12.

## 2. Check that you booted in UEFI mode

This guide sets up a UEFI system: a GPT partition table, an EFI partition, and GRUB for UEFI. Make sure the machine actually booted the USB stick in UEFI mode:

```shell
cat /sys/firmware/efi/fw_platform_size
```

If it prints `64`, you're good. If it says *No such file or directory*, the machine booted in old-style BIOS ("legacy") mode. Go into the firmware settings, set the boot mode to UEFI (and turn off anything called "CSM" or "Legacy"), then boot the USB stick again.

## 3. Get online

The installer downloads every package from the internet, so you need a working connection before going any further.

**Ethernet or USB tethering:** plug in the cable, or connect your phone over USB and turn on *USB tethering* in its settings. This usually just works: the live system picks up an address automatically.

**Wi-Fi (including your phone's hotspot):** the live system comes with `iwd`, a Wi-Fi daemon, and `iwctl`, an interactive tool for talking to it. Start it with:

```shell
iwctl
```

The prompt changes to `[iwd]#`. From now on, what you type goes to iwd, not to the normal shell. First, find the name of your wireless card:

```shell
device list
```

It's usually `wlan0`, which is what I'll use below. Scan for networks, then list what was found:

```shell
station wlan0 scan
station wlan0 get-networks
```

Connect to your network using its name (the SSID). Put the name in quotes if it contains spaces. iwctl will then ask for the password.

```shell
station wlan0 connect "My Phone"
```

Type `exit` to leave iwctl and get back to the normal shell.

> **Card switched off?** If `device list` shows your card as powered off, run `rfkill unblock wifi` from the normal shell and try again. On laptops with a physical Wi-Fi switch, make sure that's on too.

The wiki's [iwd page](https://wiki.archlinux.org/title/Iwd) has more details if you get stuck.

### Check the connection

```shell
ping -c 3 archlinux.org
```

`-c 3` sends three packets and then stops. If you get replies, you're online. If you see `Temporary failure in name resolution`, the connection isn't up yet, so go back and check the steps above.

## 4. Sync the clock

Packages are signed, and those signatures are checked against the current date. A clock that's way off can make the install fail with confusing key errors. The live system syncs its clock over the internet (via NTP) on its own once you're online; this just makes sure that's switched on:

```shell
timedatectl set-ntp true
```

Check it:

```shell
timedatectl status
```

Look for `System clock synchronized: yes`. Don't worry if the time zone shows UTC: the live system doesn't care, and we'll set the real time zone for the installed system in step 11.

## 5. Partition the disk

We're going to split the disk into three partitions:

| # | Size | Type | What it's for |
|---|------|------|---------------|
| 1 | 1 GiB | EFI System | Holds the bootloader. The UEFI firmware (the modern replacement for the BIOS) looks here when the machine starts up. |
| 2 | 2 GiB | Linux swap | Overflow space for when RAM fills up. |
| 3 | The rest | Linux filesystem | The system itself and all your files. This becomes `/`. |

A word on sizes. 1 GiB for the EFI partition is what the wiki currently recommends: GRUB only needs a few megabytes of it, but if you ever switch to a bootloader that keeps the kernels there as well, you'll be glad of the room. 2 GiB of swap is fine for everyday use. If you want to hibernate, make it at least as big as your RAM.

First, find out what your disk is called:

```shell
lsblk
```

(`fdisk -l` shows the same thing in more detail.) Look at the sizes to make sure you've got the right disk. The USB stick shows up in that list too, and you don't want to wipe it by mistake.

Then open the disk in `fdisk`:

```shell
fdisk /dev/sda
```

`fdisk` is interactive: you type one-letter commands and it asks you questions. Nothing is written to the disk until the very last command (`w`), so if you get lost, press `q` to quit without saving and start over.

Here's the whole session. "Enter" means just press Enter to accept the default.

| You type | What it does |
|----------|--------------|
| `g` | Creates a new, empty GPT partition table. GPT is the modern partition layout that UEFI expects. Whatever partitions were on the disk before are gone. |
| `n`, Enter, Enter, `+1G` | New partition 1, starting at the default position, 1 GiB long. |
| `n`, Enter, Enter, `+2G` | New partition 2, 2 GiB long. |
| `n`, Enter, Enter, Enter | New partition 3, taking up all the remaining space. |
| `t`, `1`, `uefi` | Changes the type of partition 1 to *EFI System*. |
| `t`, `2`, `swap` | Changes the type of partition 2 to *Linux swap*. |
| `p` | Prints the partition table, so you can check it before saving. |
| `w` | Writes everything to the disk and quits. |

A few things that might catch you out:

- **The default first sector (2048).** Just accept it. `fdisk` picks a starting point that lines up with the disk's physical blocks, which is good for performance.
- **"Partition #1 contains a vfat signature. Do you want to remove the signature?"** This shows up if the disk had something on it before. Answer `Y`: it only clears out leftovers of the old filesystem. Then carry on with the next `n`.
- **Why change the types at all?** Every new partition starts out as *Linux filesystem*. The firmware looks for the *EFI System* type to find the bootloader, so partition 1 really needs it. Marking partition 2 as *Linux swap* keeps things tidy and lets tools recognize it.
- **Made a mistake with a type?** Just run `t` again on that partition. At the type prompt you can press `L` to see every type with its number, and type the number instead of the name (on current versions, 1 is *EFI System* and 19 is *Linux swap*).

When you print the table with `p`, you should see three partitions with the sizes and types from the table at the top of this step.

## 6. Format the partitions

A partition is just an empty slice of the disk. Before you can store anything on it, it needs a filesystem (or, for swap, a swap signature).

The EFI partition has to be FAT32, because that's the format UEFI firmware knows how to read:

```shell
mkfs.fat -F 32 /dev/sda1
```

Set up the swap partition and switch it on:

```shell
mkswap /dev/sda2
swapon /dev/sda2
```

The main partition gets ext4, the standard, battle-tested Linux filesystem:

```shell
mkfs.ext4 /dev/sda3
```

## 7. Mount the partitions

To install anything onto the new partitions, they have to be attached ("mounted") somewhere in the live system's folder tree. By convention that's `/mnt`. The root partition goes there, and the EFI partition goes where the new system will expect to find it, `/boot/efi`:

```shell
mount /dev/sda3 /mnt
mount --mkdir /dev/sda1 /mnt/boot/efi
```

`--mkdir` creates the `/mnt/boot/efi` folder first, since it doesn't exist yet.

> **Do this now, not later.** The EFI partition has to be mounted before you generate fstab in step 9. If you only mount it later from inside the chroot, it never makes it into fstab, so the installed system won't mount it at boot and future GRUB updates quietly land in the wrong place.

## 8. Install the base system

`pacstrap` installs packages into the new system under `/mnt`, rather than into the live USB. Install the essentials along with a few things you'll need straight away. It's much easier to grab them now than to reboot and discover you have no editor and no way to get online.

```shell
pacstrap -K /mnt base linux linux-firmware intel-ucode networkmanager neovim sudo grub efibootmgr dosfstools
```

| Package | Why it's there |
|---------|----------------|
| `base` | The minimal set of packages that make up an Arch system. |
| `linux` | The kernel. |
| `linux-firmware` | Firmware for Wi-Fi cards, GPUs and other hardware. Without it, a lot of hardware simply won't work. |
| `intel-ucode` | CPU bug and security fixes, loaded at boot. On an AMD processor, use `amd-ucode` instead. |
| `networkmanager` | Handles wired and Wi-Fi connections on the installed system. |
| `neovim` | A text editor. `base` doesn't include one, and we have config files to edit. Use `nano` or `vim` if you prefer. |
| `sudo` | Lets your normal user run commands as root. |
| `grub`, `efibootmgr` | The bootloader, plus the tool GRUB uses to register itself with the UEFI firmware. |
| `dosfstools` | Tools for FAT filesystems, so the installed system can check the EFI partition. |

The `-K` flag sets up a fresh set of package signing keys inside the new system, instead of copying the ones from the USB stick.

> **Forgot something?** No big deal. Once you're inside the chroot (step 10), `pacman -S <package>` installs it straight into the new system. Use `pacman -S`, not `pacman -Sy`: refreshing the package lists without upgrading everything else is a "partial upgrade", and that's a classic way to break an Arch system.

## 9. Generate fstab

`/etc/fstab` is the list of partitions the system mounts every time it boots. Rather than writing it by hand, let `genfstab` look at what's currently mounted under `/mnt` and write it for you:

```shell
genfstab -U /mnt >> /mnt/etc/fstab
```

`-U` refers to each partition by its UUID, a unique ID stored on the filesystem itself, instead of by a name like `/dev/sda3`. Device names can change (when you plug in another disk, for example), but UUIDs don't.

Check that the file lists the root partition, the EFI partition and the swap:

```shell
cat /mnt/etc/fstab
```

Only run `genfstab` once: `>>` appends to the file, so a second run duplicates every entry. If that happens, open the file and delete the copies.

## 10. Chroot into the new system

```shell
arch-chroot /mnt
```

"chroot" stands for *change root*. From now on, `/` means your new installation on `/dev/sda3` rather than the USB stick, and every command you run (including `pacman`) acts on the new system. The prompt changes to `[root@archiso /]#` to show you're inside.

Everything from here up to step 16 happens inside the chroot.

## 11. Time zone and hardware clock

Point `/etc/localtime` at your time zone:

```shell
ln -sf /usr/share/zoneinfo/Europe/Rome /etc/localtime
```

Not in Rome? Time zones are organized as `Region/City`; browse them with `ls /usr/share/zoneinfo`.

Then copy the current time to the hardware clock, the battery-powered clock on the motherboard that keeps time while the computer is off:

```shell
hwclock --systohc
```

This stores the time in UTC, which is what Linux expects. If you dual-boot with Windows, which keeps the hardware clock in local time instead, the two will disagree about the time. The wiki's [System time](https://wiki.archlinux.org/title/System_time#Time_standard) page explains how to fix that.

## 12. Language and keyboard

The *locale* sets the system language and how dates, numbers and currencies are formatted. Open the list of available locales:

```shell
nvim /etc/locale.gen
```

Find the line `#en_US.UTF-8 UTF-8` and delete the `#` at the start to enable it. If you also want Italian formats, uncomment `it_IT.UTF-8 UTF-8` too.

(Quick Neovim help: type `/en_US.UTF-8` and press Enter to jump to the line, press `x` to delete the `#` under the cursor, then type `:wq` and Enter to save and quit.)

Now build the locales you picked:

```shell
locale-gen
```

Tell the system which one to use:

```shell
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

And make the keyboard layout from step 1 permanent, so you're not typing on a US layout at the login prompt:

```shell
echo "KEYMAP=it" > /etc/vconsole.conf
```

## 13. Hostname

The hostname is your computer's name on the network, and it also shows up in your shell prompt. Pick whatever you like; I named mine after the laptop:

```shell
echo "t440p" > /etc/hostname
```

Optionally, add it to `/etc/hosts` as well. The system can work out its own name without this, but a few programs still read this file directly:

```shell
nvim /etc/hosts
```

```text
127.0.0.1   localhost
::1         localhost
127.0.1.1   t440p.localdomain t440p
```

Replace `t440p` with the hostname you picked.

## 14. Users and passwords

Right now the only account is `root`, which can do absolutely anything. Give it a password first:

```shell
passwd
```

Then create your everyday user. You'll log in as this user and use `sudo` only when you need admin rights, rather than working as root all the time. That way, one typo can't wreck the whole system.

```shell
useradd -m -G wheel angelo
passwd angelo
```

Use your own username, of course.

- `-m` creates a home folder for the user (`/home/angelo`).
- `-G wheel` adds the user to the `wheel` group. On Arch, `wheel` is the traditional "admins" group, and in a moment we'll let its members use `sudo`.

> **What about `audio`, `video`, `optical`, `storage`?** Older guides add the user to these groups as well. You don't need to anymore: systemd automatically gives whoever is logged in at the machine access to the sound card, the screen and removable drives, and adding these groups by hand is discouraged.

### Let the wheel group use sudo

The rules for who can use `sudo` live in `/etc/sudoers`. Don't edit that file directly. Use `visudo`, which checks your changes for mistakes before saving them, so a typo can't lock you out of `sudo`. By default `visudo` opens `vi`, which isn't installed, so tell it to use Neovim:

```shell
EDITOR=nvim visudo
```

Find this line and remove the `#` in front of it:

```text
# %wheel ALL=(ALL:ALL) ALL
```

It means "members of the `wheel` group can run any command, as any user, after typing their own password". Save and quit.

## 15. Install the bootloader (GRUB)

The bootloader is the first program that runs when the machine starts: it loads the Linux kernel and hands control over to it. Install GRUB onto the EFI partition:

```shell
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
```

- `--target=x86_64-efi`: we're booting a 64-bit UEFI system.
- `--efi-directory=/boot/efi`: where the EFI partition is mounted. If you leave this out, GRUB assumes `/boot/efi`; if the partition is mounted anywhere else, it fails with *cannot find EFI directory*. That's the most common reason this step goes wrong.
- `--bootloader-id=GRUB`: the name this entry gets in the firmware's boot menu.

Then generate GRUB's configuration:

```shell
grub-mkconfig -o /boot/grub/grub.cfg
```

This finds the kernel (and the `intel-ucode` microcode) in `/boot` and writes GRUB's boot menu. Run it again whenever you change GRUB's settings in `/etc/default/grub`. Kernel updates don't need it, because the kernel files keep the same names.

### If the machine boots straight into the firmware setup

Some firmware, notably on some MSI motherboards, ignores the boot entry that `grub-install` registers. After rebooting you land straight in the BIOS/UEFI setup screen, as if no OS were installed. The fix is to also install GRUB to the *fallback path* (`EFI/BOOT/BOOTX64.EFI`), a location every UEFI firmware checks:

```shell
grub-install --target=x86_64-efi --efi-directory=/boot/efi --removable
```

It doesn't hurt to run both commands. (Thanks to Ryan in the comments of Open Source Home's Arch install video for this one.)

### Dual-booting?

If there's another OS on the machine (Windows, say) that you want in the GRUB menu, install `os-prober`:

```shell
pacman -S os-prober
```

Then open `/etc/default/grub`, uncomment the line `GRUB_DISABLE_OS_PROBER=false`, and run `grub-mkconfig -o /boot/grub/grub.cfg` again.

## 16. Make sure you'll have internet after the reboot

This is the step that's easiest to forget. The live USB came with its own networking tools, but the new system only has what you installed into it. We installed NetworkManager back in step 8; now tell systemd to start it at every boot:

```shell
systemctl enable NetworkManager
```

> **Don't also enable `iwd`.** NetworkManager handles Wi-Fi with its own backend. If `iwd.service` runs too, the two fight over the Wi-Fi card, and connections drop or never come up at all.

## 17. Leave the chroot and reboot

```shell
exit
umount -R /mnt
```

`exit` leaves the chroot and takes you back to the live USB. `umount -R` unmounts `/mnt` and everything mounted inside it (the EFI partition included), which also makes sure everything has actually been written to the disk.

Then:

- **On a real machine:** run `reboot`, and pull out the USB stick once the screen goes dark.
- **In a virtual machine:** run `shutdown now`, remove the ISO from the VM's virtual CD drive in its settings, then start the VM again. Otherwise it'll happily boot back into the installer.

## 18. First boot

You should see the GRUB menu, then a text login prompt. Log in with the user you created.

To connect to Wi-Fi from now on, use NetworkManager. `nmtui` gives you a simple menu:

```shell
nmtui
```

Or do it in one line (`--ask` makes it prompt for the password):

```shell
nmcli --ask device wifi connect "My Phone"
```

Check the connection with `ping -c 3 archlinux.org`, then bring the system fully up to date:

```shell
sudo pacman -Syu
```

## What's next

You now have a minimal Arch system: a text console, networking and `sudo`, but no graphical desktop yet. From here:

- [i3wm](i3wm.md) covers setting up the i3 window manager on a ThinkPad.
- [Starter](Starter.md) covers everyday command-line tools like `sed`, `awk`, `grep` and `fdisk`.

Still to write up on this page: managing drives and partitions after the install (`lsblk`, `fdisk`, `resize2fs`, `tune2fs` and friends).
