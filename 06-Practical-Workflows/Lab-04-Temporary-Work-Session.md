# Temporary Work Session

> A practical workflow for completing a task without unnecessarily retaining session data.

A temporary session does not guarantee complete data removal or anonymity.

---

## Objective

This workflow teaches how to:

- Define a single task
- Start a fresh Tails session
- Use only the applications required
- Avoid unnecessary persistence
- Handle temporary files carefully
- Finish and shut down the session correctly

---

## When to Use This Workflow

- Reading public documentation
- Temporary web research
- Testing a privacy-focused browsing workflow
- Working with non-sensitive temporary files
- Accessing information without needing a long-term workspace

---

## Before Starting

```text
[ ] Task is clearly defined
[ ] Only necessary applications are needed
[ ] Persistent Storage is not required
[ ] Required files are already available or can be obtained safely
[ ] External devices are minimized
```

```text
Task
 ↓
Required Resources
 ↓
Temporary Session
```

---

## Start the Session

```text
Boot Tails
   ↓
Reach Desktop
   ↓
Connect to Tor
   ↓
Confirm Required Applications
```

Start from the trusted Tails USB and establish the Tor connection before performing network-based tasks.

[Boot from USB](../02-Installation/5-Boot-from-USB.md)

[Connect to Tor](../03-First-Steps/2-Connect-to-Tor.md)

---

## Perform Only the Required Task

> Keep the session limited to its intended purpose.

```text
Defined Task
    ↓
Required Applications
    ↓
Required Websites / Files
    ↓
Complete Task
```

- Avoid unnecessary websites.
- Avoid unnecessary downloads.
- Avoid personal accounts unless required.
- Do not install unnecessary software or browser extensions.
- Do not store information that is not needed.

---

## Temporary Data

Temporary files can still exist during a session, such as downloads, documents, browser data, screenshots, and temporary application files.

```text
Temporary Data
      ↓
Is it required?
   ↙        ↘
 Yes         No
 ↓            ↓
Use/keep    Remove
```

> Do not assume that deleting a file guarantees complete forensic erasure.

---

## Persistent Storage Decision

```text
Do I need this data later?
          ↓
       ┌──┴──┐
      No     Yes
      ↓       ↓
Temporary   Consider
Session     Persistent
            Storage
```

Persistent Storage should only be used when there is a legitimate reason to retain data between sessions.

[What is Persistent Storage?](../04-Persistent-Storage/2-What-is-Persistent-Storage.md)

---

## End the Session

```text
Task Complete
      ↓
Review Files
      ↓
Remove Unnecessary Data
      ↓
Close Applications
      ↓
Shutdown Tails
```

[Shutdown](../03-First-Steps/5-Shutdown.md)

---

## Complete Checklist

```text
### Before
[ ] Task defined
[ ] Required resources identified
[ ] Persistence requirement considered

### During
[ ] Only required applications used
[ ] Personal information minimized
[ ] Unnecessary downloads avoided
[ ] Temporary files monitored

### After
[ ] Unnecessary files removed
[ ] Persistent Storage reviewed
[ ] Applications closed
[ ] Tails shutdown
```

---

## Important Reminder

> [!WARNING]
> A temporary Tails session reduces unnecessary persistence, but it is not a
> guarantee that no information can ever remain or be recovered. Privacy and
> security depend on the complete environment, configuration, hardware, network,
> applications, and user behavior.

---

## Quick Knowledge Check

1. What is the purpose of a temporary work session?
2. Why should the task be defined before starting?
3. Why should unnecessary applications and downloads be avoided?
4. When might Persistent Storage be appropriate?
5. Does a temporary session guarantee complete data erasure?

---

## Navigation

[← Secure File Handling](./Lab-03-Secure-File-Handling.md)

[Next → Session Cleanup](./Lab-05-Session-Cleanup.md)