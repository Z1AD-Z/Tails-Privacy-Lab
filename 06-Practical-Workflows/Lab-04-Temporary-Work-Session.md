
# Lab 04 — Temporary Work Session

## 1. Lab Overview

This lab demonstrates how to use Tails for a temporary computing session without intentionally retaining personal activity between sessions.

Tails is designed to run from a USB drive and provide an amnesic working environment by default.

You will start Tails, perform basic tasks, manage temporary files, and shut down the system.

### Objectives

By completing this lab, you should be able to:

- Start a temporary Tails session.
- Understand the amnesic nature of Tails.
- Connect to the Tor network.
- Perform basic tasks without using Persistent Storage.
- Distinguish temporary files from persistent data.
- Shut down Tails properly.

### Requirements

- A USB drive containing Tails.
- A computer capable of booting from USB.
- An Internet connection.
- A basic task to perform during the session.

## 2. Start Tails

1. Insert the Tails USB drive.
2. Restart the computer.
3. Open the boot menu.
4. Select the USB drive.
5. Wait for Tails to start.
6. Complete the Welcome Screen.

For detailed instructions:

- [Boot from USB](../02-Installation/5-Boot-from-USB.md)
- [Welcome Screen](../03-First-Steps/1-Welcome-Screen.md)

## 3. Connect to the Tor Network

After Tails starts:

1. Follow the connection instructions.
2. Connect to the Tor network.
3. Wait until the connection is established.
4. Open Tor Browser.

For additional information:

- [Connect to Tor](../03-First-Steps/2-Connect-to-Tor.md)

## 4. Perform Temporary Tasks

During this session, perform a few basic activities.

Examples:

- Read public documentation.
- Browse educational websites.
- Review technical information.
- Create a temporary text file.
- Download a harmless sample file.

Avoid using personal accounts or entering sensitive information.

The purpose is to understand how Tails handles temporary activity.

## 5. Understand Temporary Storage

Tails uses temporary working storage for normal session activity.

By default, information stored in temporary working areas is not retained after a complete shutdown.

However, not every storage location behaves the same way.

| Storage Location | Expected Behavior |
|---|---|
| Temporary working memory | Cleared when the session ends |
| Persistent Storage | Retained intentionally and encrypted |
| External USB drives | May retain files saved to them |
| Internal computer disks | Existing data is not automatically erased |

Do not assume that every connected storage device is automatically cleaned when Tails shuts down.

For additional information:

- [What Is Persistent Storage?](../04-Persistent-Storage/1-What-is-Persistent-Storage.md)

## 6. Create a Temporary File

Open a text editor and create a simple test file.

For example:

```text id="p2q4hv"
Temporary Tails Session

This file was created during a temporary session.
It does not contain personal or sensitive information.
```

Save the file in a temporary location, such as the default working area.

Do not save it in Persistent Storage or on an external drive if you want to test temporary session behavior.

## 7. Review Your Session

Before shutting down:

1. Close unnecessary browser tabs.
2. Close the applications you opened.
3. Check whether the test file is stored outside Persistent Storage.
4. Identify any files you intentionally saved to external devices.
5. Make sure you do not need to retain any temporary information.

Remember that temporary session behavior does not automatically erase data deliberately saved to persistent or external storage.

## 8. Shut Down Tails

When your work is complete:

1. Open the system menu.
2. Select the shutdown option.
3. Wait for Tails to finish shutting down.
4. Remove the USB drive when it is safe to do so.

A complete shutdown ends the temporary session.

For detailed instructions:

- [Shutdown](../03-First-Steps/5-Shutdown.md)

## 9. Start a New Session

After shutting down:

1. Boot Tails again from the USB drive.
2. Complete the Welcome Screen.
3. Open the file manager.
4. Check whether the temporary test file is still available.

The file should not be retained if it was saved only in temporary working storage.

This demonstrates the amnesic behavior of Tails.

## 10. Practical Checklist

### Before the Session

- [ ] Boot Tails from USB.
- [ ] Complete the Welcome Screen.
- [ ] Connect to the Tor network.
- [ ] Define the temporary task.

### During the Session

- [ ] Use temporary working storage.
- [ ] Avoid personal accounts.
- [ ] Avoid saving unnecessary sensitive information.
- [ ] Understand where downloaded files are stored.

### Before Shutdown

- [ ] Close applications.
- [ ] Review temporary files.
- [ ] Check for files saved to external storage.
- [ ] Confirm that no required data will be lost.
- [ ] Shut down Tails properly.

### After Restart

- [ ] Start a new Tails session.
- [ ] Check the temporary test file.
- [ ] Confirm that temporary data was not retained.

## 11. Lab Observations

Record your observations:

| Observation | Result |
|---|---|
| Tails started successfully | |
| Tor connection established | |
| Temporary file created | |
| Temporary file location | |
| Tails shut down successfully | |
| Temporary file available after restart | |

Answer the following questions:

1. What does it mean when Tails is described as amnesic?
2. Why is Persistent Storage optional?
3. Are files saved to external USB drives automatically erased?
4. Does shutting down Tails erase existing data from the computer's internal disk?
5. Why should you check where files are saved before shutting down?

## 12. Lab Conclusion

In this lab, you used Tails for a temporary computing session.

You learned how temporary working storage differs from Persistent Storage and external storage.

You also observed how a complete shutdown ends the temporary session and why users must understand where their files are saved.

## 13. References

- [Tails Official Website](https://tails.net/)
- [Tails Documentation](https://tails.net/doc/)
- [Persistent Storage](../04-Persistent-Storage/0-README.md)

## 14. Navigation

- [← Previous: Lab 03 — Secure File Handling](./Lab-03-Secure-File-Handling.md)
- [Back to Practical Workflows](./0-README.md)
- [Next → Lab 05: Session Cleanup](./Lab-05-Session-Cleanup.md)
- [Back to Main README](../README.md)
