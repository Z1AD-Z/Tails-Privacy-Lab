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

## Chapter Modules

| Module | Topic | Purpose |
|---|---|---|
| 01 | What Is Persistent Storage? | Understand the concept |
| 02 | Create Persistent Storage | Learn how to create it |
| 03 | Configure Persistence | Choose supported features |
| 04 | Use Persistent Storage | Work with persistent files/data |
| 05 | Security & Limitations | Understand risks and limitations |
| 06 | Disable / Delete Persistence | Understand how to remove it |

[What Is Persistent Storage →](./What-Is-Persistent-Storage.md)

[Create Persistent Storage →](./Create-Persistent-Storage.md)

[Configure Persistence →](./Configure-Persistence.md)

[Use Persistent Storage →](./Use-Persistent-Storage.md)

[Security & Limitations →](./Security-and-Limitations.md)

[Disable / Delete Persistence →](./Disable-or-Delete-Persistence.md)

---

## Persistence Workflow

```text
┌──────────────────────┐
│    Tails USB         │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Create Persistent    │
│ Storage              │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Configure Supported  │
│ Persistence Features │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Use Persistent Data  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Shutdown Tails       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Data Available in    │
│ Future Sessions      │
└──────────────────────┘
```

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

Persistent Storage features and procedures may change between Tails releases, so the current official documentation should always be treated as the source of truth.

---

##  Chapter Goal

By the end of this chapter, you should be able to:

- Explain what Persistent Storage is
- Understand why it is optional
- Create Persistent Storage
- Configure supported persistence features
- Store and access persistent data
- Understand the security implications
- Understand the limitations of persistence
- Remove Persistent Storage when appropriate

---

## Navigation

[← First Steps](../03-First-Steps/README.md)

[Next → What Is Persistent Storage](./What-Is-Persistent-Storage.md)