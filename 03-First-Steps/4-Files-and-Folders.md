# Files and Folders

Tails provides a normal desktop file-management environment, but its storage behavior differs from a conventional installed operating system.

---

## File Manager

Tails includes a graphical file manager for:

- Browsing folders
- Opening files
- Creating folders
- Copying and moving files
- Managing removable storage

---

## Temporary Session Data

```text
Tails starts
    ↓
Create / use files
    ↓
Tails session
    ↓
Shutdown
    ↓
Session ends
```

Tails is designed to minimize persistence by default: files created during a normal session are generally not intended to remain afterward. This does not mean that no data can ever remain on hardware or external devices under any circumstances — it describes Tails' default design intent, not an absolute guarantee.

---

## Persistent Storage

```text
Temporary Session
       │
       ├── Normal session data
       │
       └── Session ends

Persistent Storage
       │
       └── Selected data can remain
             between sessions
```

Tails provides an optional encrypted Persistent Storage feature for selected files and settings. Configuration is covered later in this repository.

[Learn more → Persistent Storage](../04-Persistent-Storage/0-README.md)

---

## External USB Drives

You can connect additional USB storage devices to Tails.

- Files on external drives are not automatically protected simply because Tails is running.
- Important data should be encrypted when appropriate.
- Always safely eject external storage before removing it.

---

## Downloads

> Files downloaded during a Tails session should be treated carefully, especially when they contain sensitive information.

Downloaded files can contain metadata or other identifying information.

---

## Simple Mental Model

```text
                     Tails
                       │
          ┌────────────┴────────────┐
          ↓                         ↓
   Temporary Session        Persistent Storage
          │                         │
   Ends with session          Selected data
          │                    survives sessions
          ↓                         ↓
      Shutdown                 Next session
```

This is a simplified model.

---

## Important Reminder

> [!WARNING]
> Running an application or opening a file inside Tails does not automatically
> make that file safe. Treat downloaded files and external storage carefully.

---

## Quick Checklist

```text
[ ] Know how to open the file manager
[ ] Understand temporary session data
[ ] Understand Persistent Storage
[ ] Know that external USB storage is separate
[ ] Safely eject removable storage
[ ] Treat downloaded files carefully
```

---

## Quick Knowledge Check

1. What happens to normal session data when Tails shuts down?
2. What is Persistent Storage?
3. Is an external USB drive automatically protected by Tails?
4. Why should downloaded files be treated carefully?

---

## Navigation

[← Tor Browser](./3-Tor-Browser.md)

[Next → Shutdown](./5-Shutdown.md)