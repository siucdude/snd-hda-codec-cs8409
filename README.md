# snd-hda-codec-cs8409

A Linux kernel audio driver for the Cirrus Logic CS8409 HDA bridge chip, providing support for various Apple devices such as the iMac 27" 5K and MacBook Pro.

This repository includes modernization patches to ensure compatibility with **Linux Kernel 6.17** and later.

## Features
- Audio playback and capture support for CS8409.
- Dynamic jack detection (headphones vs. speakers).
- Modernized HDA operations and API usage for Kernel 6.17+.
- Cleaned up compiler warnings for a strict build environment.

## Installation

### Prerequisites
Make sure you have the Linux kernel headers and build essentials installed for your distribution:

**Ubuntu/Debian**
```bash
sudo apt install gcc linux-headers-generic make patch wget
```

**Fedora**
```bash
sudo dnf install gcc kernel-devel make patch wget
```

**Arch Linux**
```bash
sudo pacman -S gcc linux-headers make patch wget
```

**Void Linux**
```bash
sudo xbps-install -S gcc make linux-headers patch wget
```

### Recommended: install with DKMS

DKMS rebuilds the driver automatically every time your kernel is updated, so audio keeps working after upgrades.

```bash
sudo apt install dkms        # Fedora: sudo dnf install dkms   Arch: sudo pacman -S dkms
git clone https://github.com/siucdude/snd-hda-codec-cs8409.git
cd snd-hda-codec-cs8409
sudo mkdir -p /usr/src/snd-hda-codec-cs8409-1.0
sudo cp *.c *.h Makefile dkms.conf /usr/src/snd-hda-codec-cs8409-1.0/
sudo dkms install snd-hda-codec-cs8409/1.0
```

Check it with `dkms status`, then reboot.

If you previously installed the driver manually with `sudo make install`, remove those copies first so they don't conflict with the DKMS one:
```bash
sudo rm -f /lib/modules/*/updates/snd-hda-codec-cs8409.ko
```

To uninstall: `sudo dkms remove snd-hda-codec-cs8409/1.0 --all`

### Manual Build and Install

Without DKMS you must repeat these steps after every kernel update.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/siucdude/snd-hda-codec-cs8409.git
   cd snd-hda-codec-cs8409
   ```

2. **Build the module:**
   ```bash
   make
   ```

3. **Install the module:**
   ```bash
   sudo make install
   ```
   To build and install for a kernel other than the one you are running (for example, a newly installed kernel before you reboot into it), add `KVER=<kernel version>` to both commands, e.g. `make KVER=7.0.0-44-generic` and `sudo make install KVER=7.0.0-44-generic`.

4. **Load the module:**
   ```bash
   sudo modprobe snd-hda-codec-cs8409
   ```
   *Note: You may need to reboot your system for the changes to take full effect and for the audio server to properly recognize the new hardware routing.*

## Verification
You can verify that the driver has loaded correctly by checking the kernel ring buffer:
```bash
dmesg | grep cs8409
```

You should also see the module listed in the loaded kernel modules:
```bash
lsmod | grep snd_hda_codec_cs8409
```

## Acknowledgments
A huge thank you to the original authors and contributors who made this driver possible:
- **Alexander Egorenkov** for the initial user i forked from and CS8409 TAS5764L support.
- The open-source community members (including milan475) who helped reverse-engineer and test the hardware quirks for Apple devices.

## License
This project is licensed under the GPL-2.0-or-later license, in accordance with the Linux Kernel module standards.
