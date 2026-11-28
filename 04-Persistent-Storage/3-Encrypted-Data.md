
# Encrypted Data

## 1. Introduction

Encryption is an important part of data protection in Tails.

Persistent Storage uses encryption to protect selected files and settings saved on the Tails USB stick.

This means that someone who obtains the USB stick should not be able to read the contents of Persistent Storage without successfully unlocking it.

However, encryption does not guarantee complete protection against every attack.

Understanding how encryption works and when it protects your data is essential for secure storage.

## 2. What Is Encryption?

Encryption is the process of transforming readable information (plaintext) into an unreadable form (ciphertext) using a cryptographic algorithm and a key.

The original information can be recovered through decryption using the appropriate key.

### Simplified Example

```text
Original Data
     |
     v
Encryption Process
     |
     v
Encrypted Data
     |
     v
Storage
```

To access the original information:

```text
Encrypted Data
     |
     v
Decryption Process
     |
     v
Original Data
```

Without the required key, properly encrypted data should be computationally infeasible to recover.

## 3. How Persistent Storage Uses Encryption

Persistent Storage is encrypted using LUKS, a Linux disk-encryption format.

LUKS protects the contents of the Persistent Storage partition when it is locked.

When you create Persistent Storage:

1. You choose a passphrase.
2. Tails creates the encrypted storage area.
3. The passphrase is used to unlock access to the encrypted storage.
4. The encrypted data remains protected when Persistent Storage is locked.

When you unlock Persistent Storage, Tails makes its contents available to the running session.

## 4. The Role of the Passphrase

Your passphrase is used to unlock Persistent Storage.

Its strength is important because a weak passphrase can make unauthorized access easier.

### Good Passphrase Practices

- Use a long passphrase.
- Choose several random words.
- Avoid predictable personal information.
- Never reuse an important account password.
- Do not share your passphrase.
- Store recovery information securely if necessary.

A strong passphrase helps protect against attempts to guess or crack it.

**Important:** If you forget your passphrase, Tails cannot simply reset it and recover your existing encrypted data.

## 5. Locked vs Unlocked Storage

One of the most important security distinctions is whether Persistent Storage is locked or unlocked.

| State | Security Characteristics |
|---|---|
| Locked | The contents remain encrypted and are not normally accessible without unlocking. |
| Unlocked | The contents are available to the running Tails session and can be accessed by authorized processes. |

Encryption at rest protects stored information when Persistent Storage is locked.

It does not provide the same protection while the storage is unlocked and in use.

For example, malware or an attacker who compromises your running session may be able to access files that are currently available.

## 6. What Encryption Does Not Protect Against

Encryption is powerful, but it has limitations.

### Weak Passphrases

A predictable or short passphrase can make unauthorized access easier.

### Compromised Systems

If the computer is compromised while Persistent Storage is unlocked, an attacker may access available information.

### Physical Access

Someone with physical access to your computer may attempt to compromise the device or interfere with your session.

### Information Shared Online

Encryption does not protect information that you voluntarily send to websites, applications, or other people.

### Backups and External Storage

Files copied outside Persistent Storage may not receive the same encryption protection.

For example, copying a sensitive document to an unencrypted USB drive can expose that document even if your Tails Persistent Storage remains encrypted.

## 7. Practical Exercise

### Exercise: Observe Encrypted Storage Behavior

1. Start Tails.
2. Create Persistent Storage if you have not already done so.
3. Save a test document in the Persistent folder.
4. Shut down Tails.
5. Restart Tails.
6. Before unlocking Persistent Storage, observe that its contents are not available through the normal Tails interface.
7. Enter your passphrase to unlock it.
8. Open the Persistent folder.
9. Verify that your test document is accessible.

This exercise demonstrates the difference between locked and unlocked Persistent Storage.

Do not attempt to modify encrypted partitions manually for this exercise.

## 8. Security Recommendations

- Use a strong and unique passphrase.
- Keep Persistent Storage locked when you do not need it.
- Avoid leaving an unlocked session unattended.
- Shut down Tails when you finish working.
- Do not store sensitive files on unencrypted external drives.
- Keep secure backups of important information.
- Understand that encryption protects stored data, not every aspect of your activity.

## 9. Key Takeaways

- Encryption transforms readable information into protected ciphertext.
- Tails Persistent Storage uses LUKS encryption.
- A passphrase is required to unlock Persistent Storage.
- Locked storage protects its contents at rest.
- Unlocked storage is accessible to the running session.
- Encryption cannot protect information against every form of compromise.
- Secure file handling and good operational security remain essential.

## 10. Official Documentation

- [Tails: Persistent Storage](https://tails.net/doc/persistent_storage/)
- [Tails: Creating Persistent Storage](https://tails.net/doc/persistent_storage/create/)
- [Cryptsetup / LUKS Documentation](https://gitlab.com/cryptsetup/cryptsetup)

## 11. Navigation

- [← Previous: Create Persistent Storage](./2-Create-Persistent-Storage.md)
- [Next → Privacy Research](../05-Privacy-Research/0-README.md)
- [Back to Persistent Storage](./0-README.md)
- [Back to Main README](../README.md)
