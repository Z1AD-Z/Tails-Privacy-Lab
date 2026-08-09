# Session Cleanup

> A simple workflow for safely finishing a Tails session.

Cleanup means reviewing what was created, downloaded, or stored during the session before shutting down.

---

## Objective

The goal is to:

- Review session activity
- Identify necessary files
- Remove unnecessary data
- Review Persistent Storage
- Close applications
- Safely shut down Tails

Cleanup does not guarantee complete forensic erasure.

---

## Cleanup Workflow

```text
Finish Task
    ↓
Review Files
    ↓
Identify Necessary Data
    ↓
Remove Unnecessary Data
    ↓
Review Persistent Storage
    ↓
Close Applications
    ↓
Shutdown Tails
```

---

## Step 1 — Finish the Task

> Before cleaning up, make sure the intended research or work is complete.

```text
[ ] Is the task finished?
[ ] Do I need any files later?
[ ] Did I download anything?
[ ] Did I create any documents or screenshots?
```

---

## Step 2 — Review Files

```text
Files
 ├── Needed
 │    └── Keep appropriately
 │
 └── Not Needed
      └── Remove
```

Common examples: downloads, documents, screenshots, temporary files, and exported research notes.

[Secure File Handling](./Secure-File-Handling.md)

---

## Step 3 — Review Persistent Storage

> If Persistent Storage was enabled, review what was intentionally saved there.

```text
Persistent Storage
       ↓
Do I still need this data?
     ↙       ↘
   Yes        No
    ↓          ↓
 Keep        Remove
```

Persistent Storage is specifically designed to retain selected information between Tails sessions.

[Persistent Storage](../04-Persistent-Storage/README.md)

---

## Step 4 — Remove Unnecessary Data

> Remove files and information that are no longer needed.

```text
[ ] Unnecessary downloads
[ ] Temporary documents
[ ] Unneeded screenshots
[ ] Duplicate files
[ ] Unnecessary research notes
```

> Deleting a file should not be interpreted as a guarantee of secure or forensic erasure.

---

## Step 5 — Close Applications

```text
Tor Browser
     ↓
Other Applications
     ↓
Close Applications
     ↓
Review Desktop
```

Closing applications helps ensure the session is finished before shutdown.

---

## Step 6 — Shutdown Tails

> Use the normal Tails shutdown procedure rather than simply removing the USB while the system is running.

[Shutdown](../03-First-Steps/Shutdown.md)

```text
Shutdown
   ↓
Wait for Tails to completely power off
   ↓
Remove USB when appropriate
```

---

## Final Cleanup Checklist

```text
### Session Cleanup

[ ] Task completed
[ ] Downloads reviewed
[ ] Created files reviewed
[ ] Unnecessary files removed
[ ] Persistent Storage reviewed
[ ] Necessary files retained
[ ] Applications closed
[ ] Tails shutdown normally
[ ] USB removed after shutdown
```

---

## Common Mistakes

| Mistake | Why It Matters |
|---|---|
| Forgetting downloaded files | Unnecessary information may remain |
| Saving everything to Persistent Storage | Increases retained data |
| Removing the USB while running | Can interrupt the system |
| Assuming deletion guarantees erasure | Deletion is not the same as guaranteed forensic removal |
| Forgetting personal information in files | Files may contain identifying content |

---

## Important Reminder

> [!WARNING]
> Tails is designed to reduce traces on the computer, but no cleanup workflow
> should be treated as a guarantee of complete data destruction or anonymity.
> External systems, websites, accounts, hardware, and intentionally retained
> data are outside the scope of a simple session cleanup.

---

## Quick Knowledge Check

1. Why should downloaded files be reviewed before shutdown?
2. Why should Persistent Storage be reviewed?
3. Why should applications be closed before shutdown?
4. Why should the USB not simply be removed while Tails is running?
5. Does deleting a file guarantee complete forensic erasure?

---

##  Chapter Complete

You should now be able to:

- Start a privacy-conscious Tails workflow
- Conduct basic web research
- Handle downloaded files carefully
- Use temporary work sessions
- Review and clean up a Tails session
- Properly shut down Tails

You are now ready to move from basic workflows toward more advanced Tails concepts and practical exercises.

---

## Navigation

[← Temporary Work Session](./Temporary-Work-Session.md)

[← Practical Workflows](./README.md)

[Next Chapter → Advanced Concepts](../07-Advanced-Concepts/README.md)