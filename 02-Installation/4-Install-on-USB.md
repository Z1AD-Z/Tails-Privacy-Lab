
# Install Tails on a USB Stick

## 1. Introduction

After downloading and verifying Tails, the next step is to prepare a bootable USB stick.

The installation procedure depends on the operating system used to prepare the USB device.

This chapter focuses on installing Tails from Windows using the official procedure recommended by the Tails project.

The procedure uses two USB sticks:

- An intermediary USB stick used to start Tails.
- A primary USB stick that will contain your final Tails installation.

## 2. Requirements

Before starting, prepare the following:

| Requirement | Description |
|---|---|
| Computer | Compatible 64-bit PC |
| Operating system | Windows 8 or later |
| USB stick 1 | At least 8 GB for the primary Tails installation |
| USB stick 2 | At least 8 GB for the intermediary Tails installation |
| Tails image | Official, downloaded and verified USB image |
| Rufus | Officially recommended Windows USB-writing tool |
| Internet connection | Required for downloading the necessary files |

**Important:** All existing data on the USB stick selected for installation will be lost.

Back up important files before proceeding.

## 3. Understanding the Two-USB Procedure

The current official Windows installation procedure uses an intermediary Tails environment.

This is necessary because the manual installation process cannot be performed directly from a Tails USB stick onto itself.

The process can be represented as follows:

```text
             WINDOWS COMPUTER
                    |
                    v
          Download Tails USB Image
                    |
                    v
            Verify the Image
                    |
                    v
          Download and Open Rufus
                    |
                    v
       Install Intermediary Tails
          on USB Stick 2
                    |
                    v
          Boot Intermediary Tails
                    |
                    v
       Install Tails by Cloning
                    |
                    v
          Primary Tails USB 1
```

The intermediary USB stick allows you to run Tails while preparing the primary USB stick.

## 4. Download Rufus

Rufus is a free and open-source utility used to create bootable USB drives.

The Tails project recommends Rufus for installing Tails from Windows.

Official website:

https://rufus.ie/

Download Rufus and save it to your usual Downloads folder.

Do not save Rufus on either of the USB sticks being prepared.

**Security note:** Tails stopped recommending balenaEtcher for Windows installations in 2025 because of privacy concerns related to information shared by the application.

## 5. Install the Intermediary Tails USB

The first installation step is to write the downloaded Tails USB image to the intermediary USB stick.

### Step 1: Open Rufus

1. Locate the downloaded Rufus executable.
2. Open Rufus.
3. Confirm the security prompt if Windows displays one.
4. Review the update policy dialog as described in the official Tails instructions.

### Step 2: Connect the Intermediary USB Stick

1. Insert the USB stick intended for the intermediary Tails installation.
2. Wait for Rufus to detect it.
3. Check the Device field carefully.

Make sure that the selected device is the intermediary USB stick.

### Step 3: Select the Tails Image

1. Click **Select** in Rufus.
2. Navigate to the location where you saved the downloaded Tails image.
3. Select the verified USB image.

The correct image uses the `.img` extension.

Do not select the ISO image.

### Step 4: Write the Image

1. Verify the selected USB device one more time.
2. Click **Start**.
3. Confirm any required prompts.
4. Wait until Rufus finishes writing the image.
5. Close Rufus.

The intermediary Tails USB is now prepared.

### Important

After installation, the USB stick may no longer appear normally in Windows File Explorer.

This is expected because Tails uses a different partition layout from a conventional Windows USB drive.

Do not format the USB stick just because Windows does not display it normally.

## 6. Start the Intermediary Tails

Once Rufus has finished:

1. Follow the official instructions to restart the computer from the intermediary USB stick.
2. Open the computer's boot menu or use the supported Windows restart procedure.
3. Select the USB device.
4. Wait for the Tails bootloader to appear.
5. Allow Tails to start.
6. Configure the Welcome Screen and enter the desktop.

For detailed boot instructions, see:

[Boot from USB](./5-Boot-from-USB.md)

## 7. Install Tails on the Primary USB Stick

After successfully starting the intermediary Tails environment, continue with the official installation procedure.

The primary USB stick is the device that will contain your final Tails installation.

General procedure:

1. Keep the intermediary Tails running.
2. Connect the primary USB stick.
3. Make sure you have selected the correct target device.
4. Follow the official instructions for installing Tails by cloning.
5. Wait for the cloning process to finish.
6. Shut down Tails using its normal shutdown procedure.
7. Disconnect the USB devices as instructed.

The primary USB stick is now prepared to start Tails.

For the complete cloning procedure and the current application interface, follow the official instructions:

https://tails.net/install/windows/

Do not improvise the cloning process or select a device without checking its identity and capacity.

## 8. Important Security Considerations

Before and during installation:

- Download Tails only from its official website.
- Verify the downloaded image before writing it.
- Use a computer and operating system you trust.
- Check the selected USB device before every destructive operation.
- Back up important data before installation.
- Do not interrupt the writing or cloning process.
- Keep the intermediary USB separate from the primary USB.

Remember that installing Tails does not automatically erase all recoverable information from a USB stick.

Some data may still be recoverable using advanced forensic techniques.

## 9. Installation Checklist

### Preparation
- [ ] I have downloaded the official Tails USB image.
- [ ] I have verified the downloaded image.
- [ ] I have prepared two USB sticks.
- [ ] I have backed up important data.
- [ ] I have downloaded Rufus from its official website.

### Intermediary Installation
- [ ] I opened Rufus.
- [ ] I selected the correct intermediary USB stick.
- [ ] I selected the verified `.img` file.
- [ ] I completed the writing process.
- [ ] I successfully started the intermediary Tails.

### Primary Installation
- [ ] I connected the primary USB stick.
- [ ] I followed the official cloning instructions.
- [ ] I checked the target device before installation.
- [ ] The cloning process completed successfully.

## 10. Summary

Installing Tails from Windows requires an intermediary USB stick and a primary USB stick.

The intermediary environment allows Tails to be started independently of Windows so that the primary USB stick can be prepared.

The essential steps are:

1. Download and verify the official Tails USB image.
2. Use Rufus to prepare the intermediary USB.
3. Boot the computer from the intermediary USB.
4. Install Tails on the primary USB using the official cloning procedure.
5. Prepare to boot from the primary USB.

Once installation is complete, the next step is to start Tails from the primary USB stick.

## 11. Official Resources

- [Tails - Install from Windows](https://tails.net/install/windows/)
- [Rufus - Official Website](https://rufus.ie/)
- [Tails - System Requirements](https://tails.net/doc/about/requirements/)
- [Tails - Known Hardware Compatibility Issues](https://tails.net/support/known_issues/)

## Navigation

[Previous: Verify Tails](./3-Verify-Tails.md)

[Back to Installation](./0-README.md)

[Next: Boot from USB](./5-Boot-from-USB.md)
