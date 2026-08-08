# Create Persistent Storage

> Persistent Storage allows selected data and settings to remain available between Tails sessions. This guide explains how to create the encrypted persistent area on a Tails USB.

---

## Before You Start

```text
[ ] Tails USB is working correctly
[ ] Tails has successfully booted
[ ] You understand what Persistent Storage does
[ ] You have chosen a strong passphrase
[ ] Important data has been backed up
```

The creation process modifies storage on the Tails USB.

---

## Important Warning

> [!WARNING]
> Creating Persistent Storage changes the storage structure of the Tails USB.
> Follow the current official Tails instructions carefully and use a strong,
> memorable passphrase.

The passphrase protects access to the persistent data. A strong passphrase reduces risk, but no passphrase can protect against every possible attack.

---

## Open the Persistent Storage Configuration

Tails provides a dedicated Persistent Storage configuration interface.

```text
Tails Desktop
     ↓
Persistent Storage
     ↓
Create Persistent Storage
     ↓
Choose passphrase
     ↓
Confirm passphrase
     ↓
Create
```

Exact menu locations and button labels can change between Tails releases. Follow the current official Tails interface.

---

## Create the Passphrase

- Use a strong passphrase.
- Make it difficult for others to guess.
- Do not reuse a weak or exposed password.
- Store it securely if necessary.
- Do not share it.

```text
Strong passphrase
        ↓
Protects access to
Persistent Storage
```

---

## Creation Process

```text
Start Tails
    ↓
Open Persistent Storage
    ↓
Choose Create
    ↓
Set a passphrase
    ↓
Confirm the passphrase
    ↓
Wait for creation to finish
    ↓
Persistent Storage available
```

The exact interface and steps can change between Tails releases.

---

## After Creation

Creating the encrypted persistent area is not the same as enabling every persistence feature.

```text
Create Persistent Storage
          ↓
Configure Persistence
          ↓
Choose supported features
          ↓
Use Persistent Storage
```

[Next → Configure Persistence](./Configure-Persistence.md)

---

## Verification Checklist

```text
[ ] Persistent Storage creation completed
[ ] Passphrase was accepted
[ ] Persistent Storage is available
[ ] No unexpected error appeared
[ ] Ready to configure persistence features
```

> If creation fails, stop and consult the current official Tails documentation rather than repeatedly modifying the USB without understanding the problem.

---

## Common Mistakes

- Forgetting the Persistent Storage passphrase
- Using a weak or reused passphrase
- Assuming all Tails data becomes persistent
- Skipping the configuration step
- Following outdated tutorials
- Modifying the Tails USB with unrelated tools

---

##  Official Documentation

**https://tails.net/**

The current official Tails documentation is the source of truth for the exact Persistent Storage creation interface.

---

## Quick Knowledge Check

1. Why is Persistent Storage optional?
2. Why is the passphrase important?
3. Does creating Persistent Storage automatically save everything?
4. What should you do after creating Persistent Storage?

---

## Navigation

[← What Is Persistent Storage](./What-is-Persistent-Storage.md)

[Next → Configure Persistence](./Configure-Persistence.md)