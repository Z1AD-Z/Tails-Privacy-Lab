# Shutdown Tails

Properly shutting down Tails ends the current session and is an important part of using a Live operating system.

---

## Before Shutdown

```text
[ ] Save anything that needs to be kept
[ ] Close applications
[ ] Finish downloads or transfers
[ ] Safely eject external storage
[ ] Check Persistent Storage if it is being used
```

Data intended to survive the session should be stored using the appropriate persistent storage mechanism before shutting down.

---

## Shutdown Workflow

```text
Finish your work
       ↓
Save required data
       ↓
Close applications
       ↓
Safely eject external devices
       ↓
Shut down Tails
       ↓
Computer powers off / restarts
       ↓
Tails session ends
```

The exact shutdown interface may vary between Tails releases. Follow what the current desktop shows rather than a fixed set of steps.

---

## What Happens to the Session?

> Tails is designed to minimize persistence of normal session data. When the session ends, data that was not intentionally stored for persistence is generally not available in the next Tails session.

This does not mean that everything is deleted, that no traces remain, that the computer is completely clean, or that shutdown guarantees anonymity. Persistent Storage and external devices are separate considerations, covered below.

---

## Persistent Storage

| Data | After Shutdown |
|---|---|
| Normal session data | Generally not available in the next session |
| Data intentionally saved in Persistent Storage | Can remain available |
| Data stored on external USB drives | Remains on that device |

Persistent Storage is covered in detail in the next chapter.

[Learn more → Persistent Storage](../04-Persistent-Storage/0-README.md)

---

## Important Security Reminder

> [!WARNING]
> Shutting down Tails does not guarantee that no information exists elsewhere.
> External devices, network activity, hardware, applications, and user actions
> can all involve information outside the Tails session itself.

---

## If You Need to Start Tails Again

```text
Shutdown
   ↓
Insert Tails USB
   ↓
Boot from USB
   ↓
Start a new Tails session
```

[Boot from USB →](../02-Installation/5-Boot-from-USB.md)

---

##  First Steps Complete

You should now understand:

- The Tails Welcome Screen
- How Tails connects to Tor
- How to use Tor Browser
- How files and folders work
- How to safely end a Tails session

The next chapter explores Persistent Storage and how selected data can safely persist between Tails sessions.

---

## Navigation

[← Files and Folders](./4-Files-and-Folders.md)

[← First Steps](./0-README.md)

[Next Chapter → Persistent Storage](../04-Persistent-Storage/0-README.md)