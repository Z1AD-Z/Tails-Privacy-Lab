# Encrypted Data

Persistent Storage protects the data you choose to keep by storing it inside an encrypted area of the Tails USB.

---

## Why Encryption Matters

```text
Persistent Storage
       ↓
Contains selected data
       ↓
Data must be protected
       ↓
Encryption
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

The encrypted area is separate from the rest of the Tails system. Access to it requires the passphrase set when Persistent Storage was created.

---

## What Encryption Protects Against

Encryption is designed to protect persistent data if the USB drive is lost, stolen, or accessed by someone without the passphrase.

| Situation | Encryption's role |
|---|---|
| USB is lost or stolen | Data remains unreadable without the passphrase |
| USB is examined without authorization | Data remains unreadable without the passphrase |
| Passphrase is known to an attacker | Encryption no longer protects the data |

---

## What Encryption Does Not Do

Encryption protects the data at rest on the USB. It does not:

- Protect data while Tails is unlocked and running.
- Protect against a weak or compromised passphrase.
- Protect files after they have been copied elsewhere unencrypted.
- Make every application or file inside a session automatically safe.

---

## The Passphrase Is the Key

```text
Strong passphrase
        ↓
Effective protection

Weak or exposed passphrase
        ↓
Reduced protection
```

The strength of the encryption in practice depends heavily on the strength and secrecy of the passphrase. A strong, unique passphrase that is not written down insecurely or shared is essential to the protection Persistent Storage provides.

---

## Important Reminder

> [!WARNING]
> Encryption protects Persistent Storage only if the passphrase remains
> strong and confidential. Encryption cannot compensate for a weak or
> exposed passphrase.

---

## Quick Knowledge Check

1. What does encryption protect within Persistent Storage?
2. What role does the passphrase play in that protection?
3. Does encryption protect data once Tails is unlocked and running?
4. What happens to the protection if the passphrase is exposed?

---

## Navigation

[← Create Persistent Storage](./Create-Persistent-Storage.md)

[Next → Configure Persistence](./Configure-Persistence.md)