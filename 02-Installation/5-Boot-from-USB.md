# Boot Tails from USB

> After creating the Tails USB, the next step is to restart the computer and boot from the USB instead of the normal operating system.

---

## Before You Start

```text
Download
   ↓
Verify
   ↓
Install on USB
   ↓
Boot from USB
   ↓
Tails starts
```

```text
[ ] Tails USB was created successfully
[ ] The Tails download was verified
[ ] Important USB data was backed up
[ ] USB is connected to the computer
[ ] Computer is ready to restart
```

---

## Boot Menu

Most computers provide a temporary boot menu that lets you select the USB device for a single startup, without permanently changing the normal boot configuration.

```text
Computer starts
      ↓
Boot Menu key
      ↓
Select USB device
      ↓
Tails starts
```

Common boot-menu keys include:

```text
F12
F9
F8
Esc
```

The exact key depends on the computer manufacturer and model. If you're unsure which key to press, check your manufacturer's documentation.

![Tails Boot Screen](../assets/boot-screen.png)
---

## Windows / UEFI Systems

Most modern computers use UEFI firmware. The general process is the same regardless of manufacturer:

- Restart the computer.
- Open the temporary boot menu.
- Select the USB device containing Tails.
- Confirm the selection.
- Wait for Tails to start.

Do not disable Secure Boot unless the current official Tails documentation specifically instructs you to.

---

## Selecting the USB

The USB may appear in the boot menu under its manufacturer's name, a generic device name, or a UEFI USB entry:

```text
Boot Menu
────────────────────────
Windows Boot Manager
UEFI: USB Storage Device
Internal SSD
Network Boot
────────────────────────
```

Select the entry corresponding to your Tails USB.

---

## Tails Starts

```text
USB
 ↓
Tails Boot
 ↓
Tails Welcome Screen
 ↓
Tails Desktop
```

Startup may take a moment. This is expected.

---

## If the Computer Boots Windows Instead

1. Restart the computer.
2. Open the temporary boot menu again.
3. Confirm the correct USB device is selected.
4. Try another USB port if necessary.
5. Check the current official Tails troubleshooting documentation.

---

## If the USB Does Not Appear

```text
[ ] USB is connected correctly
[ ] USB was created successfully
[ ] Tails image was verified
[ ] Try another USB port
[ ] Check the computer's boot menu
[ ] Check current Tails hardware/boot documentation
```

---

## Important Security Reminder

> [!WARNING]
> Always verify that you are booting the Tails USB you intentionally created.
> Do not use an unknown or untrusted USB device for sensitive activity.

---

##  Installation Complete

At this point you should have:

- Downloaded Tails from the official source
- Verified the Tails download
- Created a bootable Tails USB
- Successfully booted Tails from USB

The next chapter focuses on the first steps inside Tails.

---

## Navigation

[← Install on USB](./4-Install-on-USB.md)

[← Installation](./0-README.md)

[Next Chapter → First Steps](../03-First-Steps/0-README.md)