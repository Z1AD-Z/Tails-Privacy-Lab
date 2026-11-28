
# Shutdown Tails

## 1. Introduction

Tails is designed to leave as little information as possible on the computer after a session.

When Tails shuts down, it removes data stored in its temporary working environment. This is an important part of its amnesic design.

However, data saved to Persistent Storage or external storage devices can remain available after shutdown.

Understanding the shutdown process helps prevent accidental data exposure.

## 2. How to Shut Down Tails

To shut down Tails:

1. Save any files you need to keep.
2. Close open applications.
3. Safely eject external storage devices when possible.
4. Open the system menu in the top-right corner of the desktop.
5. Select **Power Off / Log Out**.
6. Choose **Power Off**.
7. Wait until the computer has completely shut down.

Avoid disconnecting the USB stick while Tails is still running.

## 3. What Happens During Shutdown?

Tails uses an amnesic design to reduce the amount of information left behind after a session.

During shutdown:

- Temporary working data is discarded.
- Running applications are closed.
- Session-related information stored in temporary memory is no longer available.
- The encrypted Persistent Storage remains on the USB stick.
- Files saved to external storage devices remain on those devices.

The exact behavior depends on where the data was stored and which features were used.

## 4. Temporary Data vs Persistent Data

It is important to distinguish between temporary session data and data intentionally saved for future sessions.

| Data Location | What Happens After Shutdown? |
|---|---|
| Default temporary working environment | Normally discarded. |
| Persistent Storage | Retained in encrypted form on the USB stick. |
| External USB drive | Remains on the external device. |
| Internal computer drive | Existing files are not automatically erased by shutting down Tails. |

**Important:** Tails does not automatically erase every file on every storage device connected to the computer.

## 5. Why Proper Shutdown Matters

A proper shutdown helps ensure that the Tails session ends correctly.

It also reduces the risk of:

- Losing files that are still being written.
- Interrupting storage operations.
- Corrupting data on removable devices.
- Leaving the computer running with an active session.

Always wait for the shutdown process to finish before removing the Tails USB stick.

## 6. Practical Exercise

### Exercise: Observe Amnesic Behavior

1. Start Tails.
2. Open the file manager.
3. Create a temporary file in the Documents directory.
4. Write a short test message.
5. Shut down Tails normally.
6. Restart Tails.
7. Check whether the temporary file is still present.

The expected result is that the file created in the default temporary working environment is not preserved.

For comparison, you can repeat the exercise using a folder configured for Persistent Storage.

Do not use important personal information during this exercise.

## 7. Security Recommendations

- Save important files only in appropriate persistent or external storage.
- Use encrypted storage for sensitive information.
- Safely eject external drives before disconnecting them.
- Wait until the shutdown process is complete.
- Do not assume that shutdown erases files saved outside Tails' temporary working environment.
- Protect your Persistent Storage passphrase.

## 8. Key Takeaways

- Tails is designed to minimize traces left behind after a session.
- Temporary working data is normally discarded during shutdown.
- Persistent Storage retains selected data between sessions.
- External storage devices retain their contents independently of Tails.
- Proper shutdown helps prevent data loss and storage corruption.

## 9. Navigation

- [← Previous: Files and Folders](./4-Files-and-Folders.md)
- [Next → Persistent Storage](../04-Persistent-Storage/0-README.md)
- [Back to First Steps](./0-README.md)
- [Back to Main README](../README.md)
