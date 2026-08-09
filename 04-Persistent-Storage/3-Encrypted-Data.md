# Encrypted Data

Persistent Storage protects the data you choose to keep by storing it inside an encrypted area of the Tails USB.

---

## Why Encryption Matters

```text
Persistent Data
      ↓
Encrypted Storage
      ↓
Passphrase Required
      ↓
Authorized Access
```

Without encryption, anyone with access to the USB drive could potentially read whatever data had been made persistent. Encryption ensures that the contents of Persistent Storage cannot be read without the correct passphrase.

---

## The Basic Model

```text
Tails USB
   │
   ├── Tails System (not encrypted the same way)
   │
   └── Persistent Storage
           │
           └── Encrypted
                   │
                   └── Readable only with the correct passphrase
```

The encrypted area is separate from the rest of the Tails system. Access to it requires the passphrase set when Persistent Storage was created, as covered in [Create Persistent Storage](./2-Create-Persistent-Storage.md).

---

## What the Passphrase Protects

| Situation | Encryption's role |
|---|---|
| USB is lost or stolen | Data remains unreadable without the passphrase |
| USB is examined without authorization | Data remains unreadable without the passphrase |
| Passphrase is known to an attacker | Encryption no longer protects the data |

---

## Encryption vs Anonymity

Encryption and anonymity solve different problems. Encryption protects the *contents* of Persistent Storage from being read without authorization. It says nothing about whether your activity while using Tails can be linked to your identity — that depends on network routing, account use, and behavior, not on how the USB stores data at rest.

---

## What Encryption Does Not Do

Encryption protects the data at rest on the USB. It does not:

- Protect data while Tails is unlocked and running.
- Protect against a weak or compromised passphrase.
- Protect files after they have been copied elsewhere unencrypted.
- Make every application or file inside a session automatically safe.
- Provide anonymity for your online activity.

---

## Losing the Passphrase

```text
Correct Passphrase
        ↓
Access to Persistent Storage

Lost or Forgotten Passphrase
        ↓
Persistent Storage cannot be accessed
```

There is no general way to recover Persistent Storage data without the passphrase. This is a direct consequence of how the encryption is designed to work: the same protection that keeps others out also keeps you out if the passphrase is lost.

---

## Store Only What Is Necessary

Because Persistent Storage retains data across sessions, it is worth periodically reviewing what has been stored and removing anything that is no longer needed. Encryption protects the data that exists — it does not reduce the risk that comes simply from having more sensitive data stored in one place.

---

## Important Reminder

> [!WARNING]
> Encryption protects Persistent Storage only if the passphrase remains
> strong and confidential. Encryption cannot compensate for a weak or
> exposed passphrase, and it does not make Persistent Storage a complete
> security solution on its own.

---

## Quick Knowledge Check

1. What does encryption protect within Persistent Storage?
2. What role does the passphrase play in that protection?
3. Does encryption protect data once Tails is unlocked and running?
4. What happens if the Persistent Storage passphrase is lost?
5. Why is encryption not the same as anonymity?

---

## Navigation

[← Create Persistent Storage](./2-Create-Persistent-Storage.md)

[← Persistent Storage](./0-README.md)

[Next Chapter → Privacy Research](../05-Privacy-Research/1-Privacy-Basics.md)