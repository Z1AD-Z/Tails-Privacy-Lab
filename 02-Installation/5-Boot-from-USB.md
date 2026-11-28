
# Boot Tails from a USB Stick

## 1. Introduction

After installing Tails on your USB stick, the next step is to start your computer from that USB drive.

This process is called **booting from USB**. Instead of loading Windows from the internal drive, your computer starts the Tails operating system from the USB stick.

The exact procedure depends on your computer manufacturer and firmware configuration.

## 2. Prepare Your Computer

Before starting:

- Make sure Tails has been installed correctly on your USB stick.
- Save your work and close open applications.
- Keep your computer connected to power if possible.
- If Windows is currently running, shut it down before connecting the Tails USB stick.

For additional caution, Tails recommends connecting the USB stick while Windows is shutting down rather than while Windows is already running. This reduces a theoretical risk of malware on the Windows system interfering with the USB stick.

## 3. Boot from USB on Windows

On Windows 8 or later, you can use the Advanced Startup menu.

1. Connect your Tails USB stick while Windows is shutting down.
2. Open the Windows Start menu.
3. Hold down the **Shift** key.
4. While holding Shift, select **Power → Restart**.
5. Wait for the Windows recovery menu.
6. Select **Use a device**.
7. Choose your USB drive, often listed as **USB HDD**.

Your computer should restart and attempt to boot from the selected USB device.

If the USB option is unavailable, use the computer's Boot Menu instead.

## 4. Access the Boot Menu

The Boot Menu lets you choose which device your computer should start from.

To access it:

1. Shut down your computer.
2. Connect the Tails USB stick.
3. Turn on the computer.
4. Immediately press the Boot Menu key repeatedly.
5. When the menu appears, select your USB device.
6. Press **Enter**.

The Boot Menu key varies depending on the manufacturer and model.

Common keys include:

| Manufacturer | Common Boot Menu Key |
|---|---|
| Acer | F12, F9, F2, Esc |
| ASUS | Esc |
| Dell | F12 |
| Fujitsu | F12, Esc |
| HP | F9 |
| Huawei | F12 |
| Intel | F10 |
| Lenovo | F12 or Novo button |
| MSI | F11 |
| Samsung | Esc, F12, F2 |
| Sony | F11, Esc, F10 |
| Toshiba | F12 |

These keys are common examples, not universal rules. Check your computer manufacturer's documentation if the menu does not appear.

## 5. Start Tails

After selecting the USB device:

1. Wait for the Tails bootloader screen.
2. Tails should start automatically after a short countdown.
3. Wait while the operating system loads.
4. The Welcome Screen should appear.

The first boot may take a little longer depending on your computer and USB device.

## 6. Troubleshooting

If Tails does not start, check the following.

### USB Stick Does Not Appear

Possible solutions:

- Wait a few minutes and check the Boot Menu again.
- Try another USB port.
- Avoid using a USB hub; connect the stick directly to the computer.
- Verify that Tails was installed correctly.
- Try another compatible USB stick.
- Check whether your computer supports booting from USB.

### The Computer Starts Windows Instead

Possible solutions:

- Open the Boot Menu again.
- Make sure you select the USB device rather than the internal drive.
- Try another Boot Menu key if necessary.
- Check your computer's firmware settings and manufacturer documentation.

### Tails Does Not Load Correctly

If the Tails bootloader appears but the system does not start correctly:

- Restart the computer and try again.
- Check that the downloaded Tails image was verified before installation.
- Reinstall Tails if the USB installation may be corrupted.
- Try another USB port or USB stick.

### Try Troubleshooting Mode

If Tails starts but encounters hardware compatibility problems, the bootloader may offer a **Troubleshooting Mode** option.

This mode disables some Linux kernel features that can cause problems on certain hardware. It may help with compatibility issues, but it is not a general solution for every boot problem.

## 7. Important Notes

- Booting Tails from USB does not automatically make every activity anonymous.
- Tails cannot protect you from every hardware, firmware, or network-level threat.
- Do not assume that selecting a USB device guarantees that Tails has started; wait for the Tails Welcome Screen.
- Always use the official Tails installation and troubleshooting documentation.

## 8. Official Documentation

- [Tails: Install from Windows](https://tails.net/install/windows/)
- [Tails: Starting Tails on a PC](https://tails.net/doc/first_steps/start/pc/)

## 9. Navigation

- [← Previous: Install Tails on a USB Stick](./4-Install-on-USB.md)
- [Next → Welcome Screen](../03-First-Steps/1-Welcome-Screen.md)
- [Back to Installation](./0-README.md)
- [Back to Main README](../README.md)
