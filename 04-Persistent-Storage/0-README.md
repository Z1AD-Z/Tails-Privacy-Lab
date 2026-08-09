# 04 — Persistent Storage

> Learn how Tails can securely preserve selected files, settings, and data between sessions.

---

## Chapter Objective

```text
Normal Tails Session
        ↓
Session ends
        ↓
Temporary data is lost

Persistent Storage
        ↓
Selected data is stored
        ↓
Available in future Tails sessions
```

Persistent Storage is **optional** and should only be enabled when you actually need data or settings to survive between sessions.

---

## What Is Persistent Storage?

> Persistent Storage is an encrypted storage area on the Tails USB that allows selected data and settings to survive when Tails is shut down.

- It is optional.
- It is encrypted.
- Only selected, supported data is persisted.
- It does not make everything inside Tails persistent.

---

## Chapter Workflow

```text
Understand Persistent Storage
          ↓
Create Persistent Storage
          ↓
Understand Encrypted Data
          ↓
Use Persistent Storage
```

---

## Chapter Modules

| Module | Topic | Purpose |
|---|---|---|
| 01 | What Is Persistent Storage? | Understand the concept |
| 02 | Create Persistent Storage | Learn how to create it |
| 03 | Encrypted Data | Understand how encryption protects persistent data |

[What Is Persistent Storage →](./1-What-is-Persistent-Storage.md)

[Create Persistent Storage →](./2-Create-Persistent-Storage.md)

[Encrypted Data →](./3-Encrypted-Data.md)

---

## What Can Be Persistent?

Tails supports persistence for specific categories of data and settings, depending on the current version. This is not an exhaustive list, since supported features can change between releases. Examples may include:

- Personal files
- Certain application settings
- Network configuration
- Additional supported data

Check the current official Tails documentation for the exact supported features.

---

## Security Considerations

> [!WARNING]
> Persistent Storage changes the privacy properties of a Tails USB.
> Data intentionally stored there can remain available between sessions.
> Protect the USB and its passphrase carefully.

- Persistence increases convenience.
- Persistence also creates data that remains on the device.
- Losing control of the USB can create additional risk.
- A strong passphrase is important.
- Persistence does not make every application or file safe.

---

## Persistence vs Temporary Session

| Feature | Temporary Session | Persistent Storage |
|---|---|---|
| Survives shutdown | No | Selected data: Yes |
| Stored between sessions | No | Yes |
| Optional | N/A | Yes |
| Encrypted | Session-dependent | Encrypted persistent area |
| Main benefit | Minimize persistence | Keep selected data/settings |

---

##  Official Documentation

**https://tails.net/**

The exact interface and labels may change between Tails releases. Consult the current official Tails documentation if your interface differs.

---

##  Chapter Goal

By the end of this chapter, you should be able to:

- Explain what Persistent Storage is
- Understand why it is optional
- Create Persistent Storage
- Understand how encryption protects persistent data
- Understand the limitations of persistence

---

## Navigation

[← First Steps](../03-First-Steps/0-README.md)

[Next → What Is Persistent Storage](./1-What-is-Persistent-Storage.md)