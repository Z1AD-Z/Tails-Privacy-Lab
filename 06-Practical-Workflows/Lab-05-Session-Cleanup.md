
# Lab 05 — Session Cleanup

## 1. Lab Overview

This lab focuses on properly ending a Tails session and understanding what happens to temporary data when the system shuts down.

Tails is designed to minimize the information retained after a session. However, users must understand the difference between temporary working storage, Persistent Storage, and external storage devices.

The objective is to practice responsible session cleanup without assuming that every file or connected storage device is automatically erased.

### Objectives

By completing this lab, you should be able to:

- Review files created during a Tails session.
- Identify temporary and persistent data.
- Remove unnecessary temporary files.
- Understand the limitations of file deletion.
- Shut down Tails properly.
- Understand what information may remain after shutdown.

### Requirements

- A USB drive containing Tails.
- A computer capable of booting from USB.
- An Internet connection.
- Basic familiarity with the Tails desktop and file manager.

## 2. Start a Tails Session

1. Insert the Tails USB drive.
2. Restart the computer.
3. Boot from the USB drive.
4. Complete the Welcome Screen.
5. Connect to the Tor network.

For detailed instructions:

- [Boot from USB](../02-Installation/5-Boot-from-USB.md)
- [Welcome Screen](../03-First-Steps/1-Welcome-Screen.md)
- [Connect to Tor](../03-First-Steps/2-Connect-to-Tor.md)

## 3. Review Session Activity

During the session, you may have:

- Opened websites using Tor Browser.
- Downloaded files.
- Created temporary documents.
- Opened applications.
- Stored information in Persistent Storage.

Before shutting down, review the information created during the session.

Identify which files are temporary and which files need to be retained.

## 4. Identify Storage Locations

Understanding storage locations is essential before performing cleanup.

| Storage Location | Behavior After Shutdown |
|---|---|
| Temporary working storage | Normally discarded |
| Persistent Storage | Retained and encrypted |
| External USB storage | Files may remain |
| Internal computer disk | Existing data is not automatically erased |

Do not confuse Tails' amnesic behavior with guaranteed erasure of every connected storage device.

For additional information:

- [What Is Persistent Storage?](../04-Persistent-Storage/1-What-is-Persistent-Storage.md)
- [Encrypted Data](../04-Persistent-Storage/3-Encrypted-Data.md)

## 5. Remove Unnecessary Temporary Files

If you downloaded files that are no longer required:

1. Open the file manager.
2. Navigate to the directory containing the downloads.
3. Identify unnecessary files.
4. Close applications using those files.
5. Delete the files.
6. Empty the trash if necessary.

Be careful not to delete information that you intentionally need to retain.

Deleting a file does not guarantee forensic erasure from every storage device.

## 6. Review Persistent Storage

If Persistent Storage is enabled:

1. Identify files intentionally saved there.
2. Check whether they need to be retained.
3. Remove information that is no longer necessary.
4. Close applications that are using Persistent Storage.
5. Lock or close Persistent Storage according to the available interface before shutting down.

Persistent Storage is designed to retain selected information between sessions.

It is encrypted, but its contents are accessible while it is unlocked.

For additional information:

- [Create Persistent Storage](../04-Persistent-Storage/2-Create-Persistent-Storage.md)

## 7. Close Applications

Before shutting down:

- Close Tor Browser.
- Close the file manager.
- Close text editors.
- Close terminal windows.
- Close other applications you opened.

This helps ensure that applications finish their current operations before the system shuts down.

## 8. Shut Down Tails

When cleanup is complete:

1. Open the system menu.
2. Select the shutdown option.
3. Wait for the shutdown process to finish.
4. Remove the USB drive when it is safe to do so.

For detailed instructions:

- [Shutdown](../03-First-Steps/5-Shutdown.md)

A complete shutdown ends the temporary Tails session.

## 9. Understand What Remains

After shutdown, the following distinctions are important:

- Temporary working data is normally discarded.
- Data intentionally saved in Persistent Storage remains.
- Files saved to external USB drives may remain.
- Existing data on the computer's internal disk is not automatically erased.
- Information already shared with websites or other services cannot be retrieved simply by shutting down Tails.

Tails helps reduce local traces, but it cannot undo information already disclosed externally.

## 10. Practical Checklist

### Before Cleanup

- [ ] Review downloaded files.
- [ ] Identify temporary documents.
- [ ] Identify files stored in Persistent Storage.
- [ ] Check whether external storage devices contain saved files.

### During Cleanup

- [ ] Remove unnecessary temporary files.
- [ ] Review Persistent Storage contents.
- [ ] Close applications.
- [ ] Avoid deleting files that must be retained.

### Before Shutdown

- [ ] Confirm that required information is saved.
- [ ] Close Tor Browser.
- [ ] Close other applications.
- [ ] Lock or close Persistent Storage when applicable.
- [ ] Shut down Tails properly.

### After Shutdown

- [ ] Wait for the shutdown process to complete.
- [ ] Remove the USB drive safely.
- [ ] Remember that external and persistent data may remain.

## 11. Lab Observations

Record your results:

| Observation | Result |
|---|---|
| Temporary files reviewed | |
| Unnecessary files deleted | |
| Persistent Storage checked | |
| Applications closed | |
| Tails shut down successfully | |
| External storage checked | |

Answer the following questions:

1. What happens to temporary working data after Tails shuts down?
2. Why does Persistent Storage retain information?
3. Are files saved to external USB drives automatically deleted?
4. Does deleting a file guarantee forensic erasure?
5. Can shutting down Tails remove information already shared with a website?
6. Why is it important to distinguish temporary and persistent storage?

## 12. Lab Conclusion

In this lab, you practiced reviewing and cleaning up a Tails session.

You learned how to distinguish temporary data from information intentionally retained in Persistent Storage or saved to external devices.

You also understood that shutting down Tails ends the temporary session but does not erase every form of stored or externally disclosed information.

## 13. References

- [Tails Official Website](https://tails.net/)
- [Tails Documentation](https://tails.net/doc/)
- [Persistent Storage](../04-Persistent-Storage/0-README.md)
- [Shutdown](../03-First-Steps/5-Shutdown.md)

## 14. Navigation

- [← Previous: Lab 04 — Temporary Work Session](./Lab-04-Temporary-Work-Session.md)
- [Back to Practical Workflows](./0-README.md)
- [Next Section → Security Limitations](../07-Security-Limitations/0-README.md)
- [Back to Main README](../README.md)
