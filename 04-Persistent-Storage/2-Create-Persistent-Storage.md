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

## Opening Persistent Storage

Tails provides a dedicated Persistent Storage configuration interface.

```text
Tails Desktop
     ↓
Persistent Storage
     ↓
Create Persistent Storage
```

The exact interface and labels may change between Tails releases. Consult the current official Tails documentation if your interface differs.

---

## Creating the Persistent Storage

```text
Start Tails
    ↓
Open Persistent Storage
    ↓
Choose Create
    ↓
Set Passphrase
    ↓
Confirm Passphrase
    ↓
Creation Complete
    ↓
Persistent Storage Available
```

---

## Choosing a Passphrase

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

The steps above walk through the full creation process. Once creation completes, Persistent Storage is ready to use for supported data — there is no separate setup stage required beyond this point.

---

## Verification Checklist

```text
[ ] Persistent Storage creation completed
[ ] Passphrase was accepted
[ ] Persistent Storage is available
[ ] No unexpected error appeared
[ ] Ready to use Persistent Storage
```

> If creation fails, stop and consult the current official Tails documentation rather than repeatedly modifying the USB without understanding the problem.

---

## Common Mistakes

- Forgetting the Persistent Storage passphrase
- Using a weak or reused passphrase
- Assuming all Tails data becomes persistent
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

[← What Is Persistent Storage](./1-What-is-Persistent-Storage.md)

[Next → Encrypted Data](./3-Encrypted-Data.md)