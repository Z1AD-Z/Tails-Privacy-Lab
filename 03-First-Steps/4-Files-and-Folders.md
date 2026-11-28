
# Files and Folders

## 1. Introduction

Tails provides a graphical desktop environment that allows users to manage files and folders, access applications, and perform everyday tasks.

Files are managed through the file manager, which provides access to available storage devices and directories.

Understanding how Tails handles files is important because its amnesic design affects what happens to data after shutdown.

## 2. Tails Desktop Environment

After starting Tails, you arrive at the desktop environment.

![Tails Desktop](../assets/tails-desktop.png)

The desktop provides access to:

- The Applications menu.
- System settings and network controls.
- The file manager.
- Open application windows.
- Removable storage devices.

The exact appearance may vary depending on the Tails version.

## 3. Open the File Manager

To open the file manager:

1. Open the Applications menu.
2. Navigate to the file manager, or select the Files shortcut if available.
3. Wait for the file manager window to appear.

The file manager allows you to browse directories, create folders, copy files, move files, rename files, and delete files.

## 4. Understanding the File System

Tails uses a Linux file system hierarchy.

Some important directories include:

| Directory | Purpose |
|---|---|
| `/home/amnesia/` | Home directory of the default Tails user. |
| `/home/amnesia/Desktop/` | Desktop directory. |
| `/home/amnesia/Downloads/` | Default download location. |
| `/home/amnesia/Documents/` | Documents directory. |
| `/tmp/` | Temporary files directory. |

The availability and contents of directories may vary depending on the running session and enabled features.

## 5. Temporary Files and Amnesic Behavior

One of the main characteristics of Tails is its amnesic design.

By default, data stored in the working session is not intended to persist after shutdown.

For example:

- Files created in the default working environment are normally lost after shutdown.
- Browser history and session data are not intended to be retained between sessions.
- Changes made outside Persistent Storage are generally not preserved.

This helps reduce the amount of information left behind after using Tails.

**Important:** Do not assume that every file on every connected storage device is temporary. Files saved to external drives or Persistent Storage can remain available after shutdown.

## 6. Working with External USB Drives

Tails can access external storage devices, such as USB flash drives and external hard disks.

A typical workflow is:

1. Connect the external storage device.
2. Open the file manager.
3. Locate the connected device in the sidebar.
4. Open it to browse its contents.
5. Copy or move the required files.
6. Safely eject the device before disconnecting it.

### Security Recommendations

- Connect only storage devices you trust.
- Avoid opening unknown or suspicious files.
- Scan files with appropriate security tools when possible.
- Do not leave sensitive information on unencrypted removable storage.
- Safely eject storage devices before removing them.

## 7. Persistent Storage

If you need to keep files between Tails sessions, you can use Persistent Storage.

Persistent Storage is an encrypted area on the Tails USB stick that can retain selected data across shutdowns.

Depending on the features you enable, it can store:

- Personal files.
- Documents.
- Browser bookmarks.
- Certain application settings.
- Other supported persistent data.

Persistent Storage is optional. Its contents are available after you unlock it with your passphrase.

For more information:

- [What Is Persistent Storage?](../04-Persistent-Storage/1-What-is-Persistent-Storage.md)
- [Create Persistent Storage](../04-Persistent-Storage/2-Create-Persistent-Storage.md)

## 8. Practical Exercise

Perform the following exercise to understand how Tails handles temporary files.

### Exercise: Create a Temporary File

1. Start Tails.
2. Open the file manager.
3. Navigate to the Documents directory.
4. Create a new folder named `Tails-Practice`.
5. Inside it, create a text file named `session-test.txt`.
6. Write a short test message.
7. Shut down Tails.
8. Restart Tails and check whether the folder still exists.

The purpose of this exercise is to observe the difference between temporary session data and persistent storage.

Do not use important personal files for this exercise.

## 9. Key Takeaways

- Tails provides a graphical file manager for everyday file operations.
- Files stored in the default working environment are generally not preserved after shutdown.
- External storage devices can retain data independently of Tails.
- Persistent Storage allows selected data to survive between sessions.
- Sensitive files should be stored securely and handled carefully.

## 10. Navigation

- [← Previous: Tor Browser](./3-Tor-Browser.md)
- [Next → Shutdown](./5-Shutdown.md)
- [Back to First Steps](./0-README.md)
- [Back to Main README](../README.md)
