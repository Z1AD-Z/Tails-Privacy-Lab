
# System Requirements

## 1. Introduction

Before installing Tails, it is important to verify that your computer and USB stick meet the necessary requirements.

Tails is designed to run on compatible PC computers from a USB stick without requiring a traditional installation on the internal drive.

However, not every computer is compatible with Tails.

This chapter explains the minimum requirements, recommended USB specifications, and hardware compatibility considerations.

## 2. Computer Requirements

According to the official Tails documentation, Tails works on most PC computers that are less than 10 years old.

The following requirements must be considered:

| Component | Requirement |
|---|---|
| Processor architecture | 64-bit x86-64 processor |
| RAM | 3 GB recommended for smooth operation |
| Boot capability | Ability to start from a USB stick or DVD reader |
| Operating system | No specific installed operating system required |

Tails does not support 32-bit or ARM processors.

### 2.1. RAM

Tails recommends at least 3 GB of RAM for smooth operation.

It may work with less memory, but performance can be reduced and instability or crashes may occur.

For a more comfortable experience, additional RAM can be beneficial.

### 2.2. Processor Compatibility

Tails requires a compatible 64-bit x86-64 processor.

It does not support:

- 32-bit processors.
- ARM processors.
- PowerPC processors.

Make sure your computer uses a supported processor architecture before attempting installation.

### 2.3. Boot Compatibility

Your computer must be capable of booting from a USB device.

Most modern PCs support this feature through their BIOS or UEFI firmware.

You may need to open the boot menu or change the boot order to start Tails from the USB stick.

The exact procedure depends on your computer manufacturer.

## 3. Hardware Compatibility

Although Tails works on many PC computers, some hardware components may cause compatibility problems.

### 3.1. Graphics Cards

Some graphics cards are not fully compatible with Tails.

The official documentation specifically warns that Nvidia and AMD Radeon graphics cards often do not work correctly.

Compatibility depends on the specific hardware and available Linux drivers.

Before installing Tails, check the official list of known hardware compatibility issues.

### 3.2. Unsupported Devices

Tails does not work on:

- Smartphones.
- Tablets.
- Raspberry Pi devices.
- Mac computers with Apple processors such as M1 and M2.

Some older Mac computers with Intel processors may still work.

For the latest compatibility information, consult the official documentation.

## 4. USB Stick Requirements

A USB stick is required to install and run Tails.

### 4.1. Minimum Capacity

The official minimum USB capacity is:

**8 GB**

A USB stick with more storage capacity can be useful, especially if you plan to configure Persistent Storage.

Remember that all existing data on the USB stick will be erased during installation.

Back up any important files before proceeding.

### 4.2. USB Quality

The quality of the USB stick matters.

A low-quality or unreliable USB device can cause:

- Slow system startup.
- Poor overall performance.
- File corruption.
- Problems with Persistent Storage.

The official Tails documentation recommends buying new USB sticks from well-known manufacturers.

Examples include:

- Kingston.
- Samsung.
- SanDisk.

Purchase USB devices from reputable sellers to reduce the risk of counterfeit or compromised hardware.

### 4.3. USB Version

A USB 3.0 or later device is recommended for better transfer speeds.

USB 2.0 devices may still work, but they can be slower.

Make sure your computer also has a compatible USB port to benefit from the higher transfer speeds.

## 5. Recommended Setup

For this project, the following configuration is a practical starting point:

| Component | Recommendation |
|---|---|
| Computer | Compatible PC computer |
| Processor | 64-bit x86-64 |
| RAM | At least 3 GB |
| USB capacity | 8 GB minimum |
| USB version | USB 3.0 or later preferred |
| USB manufacturer | Kingston, Samsung, SanDisk, or another reputable brand |
| Boot mode | USB boot supported by BIOS or UEFI |

These recommendations are intended to provide a comfortable experience. They do not guarantee compatibility with every computer.

## 6. Additional Considerations

Before starting the installation, keep the following points in mind:

- Back up all important data stored on your USB stick.
- Use a new and reliable USB device.
- Check your computer's processor architecture.
- Verify that your computer can boot from USB.
- Review known hardware compatibility issues.
- Make sure your computer is connected to a reliable power source during installation.

If you plan to use Persistent Storage, consider purchasing a second USB stick for backups.

The official Tails documentation recommends having two USB sticks, ideally three, when using Persistent Storage and managing manual upgrades.

## 7. Requirements Checklist

Use this checklist before continuing:

### Computer
- [ ] My computer has a compatible 64-bit x86-64 processor.
- [ ] My computer has at least 3 GB of RAM.
- [ ] My computer supports USB booting.
- [ ] I have checked hardware compatibility.

### USB Stick
- [ ] I have a USB stick with at least 8 GB of capacity.
- [ ] My USB stick is from a reliable manufacturer.
- [ ] I have backed up any important data.
- [ ] I understand that installation will erase the USB stick.

### Preparation
- [ ] I have a reliable internet connection for downloading Tails.
- [ ] I have access to my computer's boot menu or firmware settings.

## 8. Summary

Before installing Tails, make sure your computer meets the hardware requirements and your USB stick has sufficient capacity.

The most important requirements are:

- A compatible 64-bit x86-64 processor.
- At least 3 GB of RAM recommended.
- USB boot capability.
- An 8 GB USB stick minimum.

Hardware compatibility and USB quality can affect the overall experience.

Once these requirements are verified, you can proceed to downloading Tails.

## 9. Official Resources

- [Tails - System Requirements and Recommended USB Sticks](https://tails.net/doc/about/requirements/)
- [Tails - Known Hardware Compatibility Issues](https://tails.net/support/known_issues/)
- [Tails - Installation Guide](https://tails.net/install/)

## Navigation

[Previous: Installation](./0-README.md)

[Next: Download Tails](./2-Download-Tails.md)
