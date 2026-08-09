# Install Tails on USB

> This step writes the verified Tails image to a USB drive and makes the USB bootable.

---

## Before You Continue

```text
Download Tails
      ↓
Verify Tails
      ↓
Flash Tails to USB
      ↓
Boot from USB
```

> Only continue after successfully verifying the Tails download.

[← Verify Tails](./Verify-Tails.md)

---

## What Does "Flashing" Mean?

Flashing is not the same as simply copying the `.iso` file onto a USB drive. A flashing tool writes the image in the structure the computer's firmware expects, so the drive becomes bootable rather than just a storage device holding a file.

```text
Tails ISO
   │
   ▼
USB Flashing Tool
   │
   ▼
Bootable USB
   │
   ▼
Computer can boot Tails
```

---

##  Windows — Using Rufus

Rufus can be used to write a Tails ISO image to a USB drive on Windows, when compatible with the current Tails installation instructions.

Basic workflow:

```text
1. Connect the USB drive
2. Open Rufus
3. Select the correct USB device
4. Select the verified Tails ISO
5. Start the write/flash process
6. Confirm the warning about data being erased
7. Wait for Rufus to finish
8. Safely eject the USB
```

> Rufus will erase the selected USB drive. Double-check the selected device before starting.

Specific Rufus settings are not listed here, since the correct options depend on the current official Tails instructions and can change between releases. Follow the settings shown on the official installation page at the time you install.

---

## Other Operating Systems

Users on Linux or macOS should follow the current official Tails installation method for their platform.

```text
Windows
   └── Rufus / current official method

Linux
   └── Current official Tails method

macOS
   └── Current official Tails method
```

The exact supported method and tool can change between Tails releases, so always confirm the current instructions rather than relying on a fixed set of steps.

---

## Important Warning

> [!WARNING]
> Flashing Tails will erase the existing contents of the selected USB drive.
> Make sure you have selected the correct USB device and backed up important data.

Never select a disk containing important data by mistake.

---

## Flashing Checklist

```text
[ ] Tails image downloaded
[ ] Tails image verified
[ ] USB drive connected
[ ] Correct USB drive identified
[ ] Important USB data backed up
[ ] Flashing tool opened
[ ] Verified Tails image selected
[ ] Correct USB selected
[ ] Flashing completed successfully
[ ] USB safely ejected
```

---

## What the USB Contains

After flashing, the USB is no longer simply a storage device containing an ISO file. It contains the bootable Tails environment written from that image.

---

## Common Mistakes

- Copying the ISO file instead of flashing it
- Selecting the wrong USB drive
- Skipping verification
- Using an outdated flashing method
- Removing the USB before the flashing process finishes
- Forgetting to back up important USB data

---

##  Official Documentation

**https://tails.net/install/**

Always check the current official Tails instructions, since supported installation methods and requirements can change.

---

## Navigation

[← Verify Tails](./3-Verify-Tails.md)

[Next → Boot from USB](./5-Boot-from-USB.md)