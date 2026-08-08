# What Is Persistent Storage?

Tails normally operates as a live system; Persistent Storage allows selected data to remain available between sessions.

---

## The Basic Concept

```text
Normal Tails Session

Start Tails
    ↓
Use files/settings
    ↓
Shutdown
    ↓
Session data normally disappears


Persistent Storage

Start Tails
    ↓
Use selected persistent data
    ↓
Shutdown
    ↓
Start Tails again
    ↓
Selected data remains available
```

Persistent Storage does **not** make the entire Tails system persistent.

---

## What Is It?

> Persistent Storage is an encrypted storage area on the Tails USB that can store selected supported data and settings between Tails sessions.

- It is optional.
- It is stored on the Tails USB.
- It is encrypted.
- Only supported categories can be persisted.
- The user chooses what persistence features to enable.

---

## Temporary vs Persistent Data

| | Temporary Session | Persistent Storage |
|---|---|---|
| Survives shutdown | Generally no | Selected data: yes |
| Stored between sessions | No | Yes |
| Optional | No | Yes |
| Main purpose | Temporary work | Keep selected data/settings |
| Location | Tails session environment | Encrypted persistent area |

> Exact persistence behavior depends on the feature being used and the current Tails release.

---

## What Can Be Stored?

Tails supports persistence for specific categories, not arbitrary system data. Examples include:

- Personal files
- Certain application data
- Some configuration settings

> Available persistence features can change between Tails releases. Check the current official Tails documentation before configuring Persistent Storage.

---

## What Persistent Storage Does NOT Mean

Persistent Storage does **not** mean:

- Everything in Tails is saved.
- Everything on the USB is automatically persistent.
- Every application supports persistence.
- Persistent data is automatically safe from every threat.
- Tails becomes a normal permanently installed operating system.

---

## Security Model

```text
Tails USB
│
├── Tails System
│
└── Persistent Storage
       │
       └── Encrypted
             │
             └── Selected persistent data
```

The persistent area is protected by encryption and a passphrase, but the passphrase and physical control of the USB remain important.

---

## Privacy Trade-Off

```text
More Persistence
      ↕
More Convenience
      ↕
More Data Remaining
```

> Persistent Storage provides convenience because selected information survives between sessions, but this also means there is persistent information that could become a security or privacy concern if the USB or passphrase is compromised.

---

## Important Warning

> [!WARNING]
> Persistent Storage is not automatically appropriate for every use case.
> Only persist data and settings that you actually need.

---

## Quick Knowledge Check

1. What is Persistent Storage?
2. How is it different from a normal Tails session?
3. Does Persistent Storage save everything?
4. What privacy trade-off does persistence introduce?

---

## Navigation

[← Persistent Storage](./README.md)

[Next → Create Persistent Storage](./Create-Persistent-Storage.md)