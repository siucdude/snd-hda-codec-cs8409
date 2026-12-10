# Linux sound driver for 2017–2019 iMacs and 2016–2017 MacBook Pros

**Supports Linux kernel 6.17 and kernel 7.0.**

These Macs use a Cirrus Logic **CS8409** audio chip. With the driver that ships in Linux, the
built-in speakers and headphone jack often stay silent. This driver gets them working again.

| Linux kernel | Status |
|---|---|
| **7.0** (Ubuntu 26.04, Ubuntu 24.04 HWE, Zorin OS 18.2) | ✅ Tested and working with version **1.1** or newer (iMac18,3, Zorin OS 18.2, kernel 7.0.0-44: boots cleanly, both speakers play). Headphone jack not yet tested on 7.0. **Do not use 1.0** (see warning below) |
| **6.17** | ✅ Tested and working (iMac18,3, 27" 5K) |
| Older than 6.17 | ❌ Use the original driver by [egorenar](https://github.com/egorenar/snd-hda-codec-cs8409) |

To see your kernel version, run `uname -r`.

> [!WARNING]
> **Version 1.0 stops kernel 7.0.10 and newer from booting.** Ubuntu's 7.0.0-44 is one of
> these kernels. If you installed 1.0 and your Mac now freezes or restarts during startup:
> restart, hold **Shift** (or press **Esc**), open **Advanced options**, start your older
> 6.17 kernel, and run:
> ```bash
> sudo dkms remove snd-hda-codec-cs8409/1.0 --all
> sudo rm -rf /usr/src/snd-hda-codec-cs8409-1.0
> ```
> Then install version 1.1 as described below. Cause: kernel 7.0.10 added a field to an
> internal sound structure. Version 1.0's copy of that structure was 8 bytes too short, so the
> kernel crashed while loading the driver.

---

## Does my Mac need this?

Supported models:

- **iMac 2017–2019:** iMac18,1, iMac18,2, iMac18,3 (27" 5K), iMac19,1
- **MacBook Pro 2016–2017:** MacBookPro13,1, MacBookPro14,2, MacBookPro14,3

To check your Mac, run these two commands:

```bash
cat /sys/class/dmi/id/product_name
cat /proc/asound/card*/codec#* | grep Codec
```

If the second command shows `Cirrus Logic CS8409`, this driver is for you.

---

## Install (recommended)

This method uses **DKMS**, which rebuilds the driver automatically every time your kernel
updates, so you only install it once and your sound keeps working.

### 1. Install the tools

**Ubuntu, Zorin OS, Linux Mint, Pop!_OS, Debian**
```bash
sudo apt install git dkms gcc make linux-headers-$(uname -r)
```
DKMS can only rebuild the driver for a new kernel if that kernel's headers are installed too.
On Ubuntu-based systems, install the headers package that matches your kernel package so they
arrive with every kernel update. For example, on the Ubuntu 24.04 HWE kernel (which gives
Zorin OS 18.2 kernel 7.0):
```bash
sudo apt install linux-headers-generic-hwe-24.04
```

**Fedora**
```bash
sudo dnf install git dkms gcc make kernel-devel
```

**Arch Linux**
```bash
sudo pacman -S git dkms gcc make linux-headers
```

### 2. Remove any older copy of this driver

Skip this step on a fresh install.

**Upgrading from DKMS version 1.0** (1.0 crashes kernel 7.0.10 and newer at startup):
```bash
sudo dkms remove snd-hda-codec-cs8409/1.0 --all
sudo rm -rf /usr/src/snd-hda-codec-cs8409-1.0
```

**Installed before with `sudo make install`?** Remove those copies so they don't conflict with
the DKMS one, then refresh each kernel's module list:
```bash
sudo rm -f /lib/modules/*/updates/snd-hda-codec-cs8409.ko
for k in $(ls /lib/modules); do sudo depmod -a "$k"; done
```

### 3. Download and install the driver

```bash
git clone https://github.com/siucdude/snd-hda-codec-cs8409.git
cd snd-hda-codec-cs8409
sudo mkdir -p /usr/src/snd-hda-codec-cs8409-1.1
sudo cp *.c *.h Makefile dkms.conf /usr/src/snd-hda-codec-cs8409-1.1/
sudo dkms add snd-hda-codec-cs8409/1.1
sudo dkms install snd-hda-codec-cs8409/1.1
```

`dkms install` builds the driver only for the kernel that is running now. DKMS builds it
automatically for kernels you install later. If a newer kernel is **already installed** but you
haven't started it yet (for example, you're on 6.17 and 7.0 is waiting), build for it too:
```bash
ls /lib/modules                                            # lists your installed kernels
sudo dkms install snd-hda-codec-cs8409/1.1 -k 7.0.0-44-generic   # use your version
```

### 4. Restart your computer

That's it. Your speakers and headphone jack should now work.

---

## Check that it's working

```bash
uname -r                           # the kernel you're running
dkms status                        # should say: snd-hda-codec-cs8409/1.1, <your kernel>, ...: installed
modinfo -n snd-hda-codec-cs8409    # path should contain "updates/dkms"
lsmod | grep cs8409                # should list snd_hda_codec_cs8409 (the driver is loaded)
aplay -l                           # should list "CS8409/CS42L83 Analog"
sudo dmesg | grep -i cs8409        # should show "autoconfig for CS8409", and no errors
```

The kernel log will also say that `snd_hda_codec_cs8409` "taints kernel" because it is
out-of-tree and unsigned. That is expected for any driver installed this way.

Then test the speakers. You should hear "Front Left" from the left and "Front Right" from the
right:
```bash
speaker-test -c 2 -t wav -l 1
```
Finally, plug in headphones and check that the sound moves to them.

---

## Troubleshooting

**No sound after a kernel update**
Run `dkms status`. If the new kernel isn't listed as `installed`, make sure its headers are
installed (Ubuntu: `sudo apt install linux-headers-$(uname -r)`) and run
`sudo dkms install snd-hda-codec-cs8409/1.1`, then restart.

**Sound worked before and stopped after upgrading the kernel**
Restart, hold **Shift** (or press **Esc**) while the computer starts, open
**Advanced options**, and pick your previous kernel. Your sound will work there while you
fix the new one.

**Secure Boot**
If Secure Boot is turned on, DKMS may ask you to create a password and enroll a key on the
next restart. Follow the blue on-screen prompts, or the driver will not load.

**Still stuck?**
Open an [issue](https://github.com/siucdude/snd-hda-codec-cs8409/issues) and include your
Mac model, `uname -r`, and the output of `sudo dmesg | grep -i cs8409`.

---

## Manual install (without DKMS)

Only use this if you can't use DKMS. You'll need to repeat it after **every** kernel update.

```bash
make
sudo make install
sudo reboot
```

To build for a kernel you've installed but haven't started yet, add its version to both
commands, for example `make KVER=7.0.0-44-generic` and `sudo make install KVER=7.0.0-44-generic`.

---

## Uninstall

```bash
sudo dkms remove snd-hda-codec-cs8409/1.1 --all
sudo rm -rf /usr/src/snd-hda-codec-cs8409-1.1
```

Restart, and Linux goes back to its built-in driver.

---

## What's changed in this fork

- Updated for the audio driver changes in Linux kernel 6.17.
- **1.1:** fixed a boot crash on kernel 7.0.10 and newer. Tested on kernel 7.0.0-44. The bundled `hda_local.h` now matches
  the kernel's `struct hda_multi_out` layout on both 6.17 and 7.0. If your distribution kernel
  has a different layout, override the check by adding
  `-DHDA_MULTI_OUT_HAS_SHARE_SPDIF_KCTL=0` (or `=1`) to `KBUILD_EXTRA_CFLAGS` in the `Makefile`.
- Added DKMS support for automatic rebuilds after kernel updates.
- Fixed `make install KVER=...` so it installs correctly for a kernel other than the one running.
- Cleaned up compiler warnings.

## Credits

- **Alexander Egorenkov** ([egorenar](https://github.com/egorenar/snd-hda-codec-cs8409)), for the
  original driver this fork is based on and the CS8409 TAS5764L support.
- The community members, including milan475, who reverse-engineered and tested the Apple
  hardware quirks.

## License

GPL-2.0-or-later, the same as the Linux kernel.
