# 02 — Installation

> Learn how to safely download, verify, install, and boot Tails from a USB drive.

---

## Chapter Objective

This chapter covers the complete installation workflow, from checking requirements to starting your first Tails session:

```text
Requirements
     ↓
Download Tails
     ↓
Verify Download
     ↓
Install to USB
     ↓
Boot from USB
     ↓
Start Tails
```

Verification is one of the most important steps in this chapter. Installing an unverified operating system image undermines the privacy and security goals covered in [`01-Introduction/`](../01-Introduction/README.md).

---

## Requirements

Before starting, you will need:

- A compatible computer
- A USB flash drive
- An internet connection
- The ability to boot the computer from USB
- Sufficient USB storage, according to current Tails requirements

> Requirements may change between Tails releases. Always check the current official documentation.

---

## Installation Modules

| Module | Topic | Purpose |
|---|---|---|
| 01 | Requirements | Check hardware and preparation |
| 02 | Download Tails | Obtain Tails from official sources |
| 03 | Verify Tails | Verify authenticity and integrity |
| 04 | Install on USB | Create a bootable Tails USB |
| 05 | Boot from USB | Start Tails on a computer |

[Requirements →](./Requirements.md)
[Download Tails →](./Download-Tails.md)
[Verify Tails →](./Verify-Tails.md)
[Install on USB →](./Install-on-USB.md)
[Boot from USB →](./Boot-from-USB.md)

---

## Installation Workflow

```text
┌───────────────┐
│  Requirements │
└───────┬───────┘
        ↓
┌───────────────┐
│ Download Tails│
└───────┬───────┘
        ↓
┌───────────────┐
│ Verify Tails  │
└───────┬───────┘
        ↓
┌───────────────┐
│ Install USB   │
└───────┬───────┘
        ↓
┌───────────────┐
│ Boot from USB │
└───────┬───────┘
        ↓
┌───────────────┐
│ Start Tails   │
└───────────────┘
```

---

## Important Security Principle

> [!WARNING]
> Download Tails only from official sources and verify the download before
> installation. Do not blindly install an unverified operating-system image.

The detailed verification procedure is covered in [`Verify-Tails.md`](./3-Verify-Tails.md).

---

##  Official Tails Documentation

**https://tails.net/**

Tails installation procedures and system requirements can change between releases. Always consult the official documentation alongside this repository before proceeding.

---

##  Chapter Goal

By the end of this chapter, you should be able to:

- Prepare a computer and USB drive for Tails
- Obtain Tails from an official source
- Verify the downloaded Tails image
- Create a bootable Tails USB
- Boot a computer from the USB
- Start a Tails session

---

## Navigation

[← Introduction](../01-Introduction/README.md)

[Next → Requirements](./1-Requirements.md)