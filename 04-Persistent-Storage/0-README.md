
# 04 - Persistent Storage

Tails is designed to minimize the amount of information retained on the computer between sessions.

However, some information may need to remain available after shutting down. Persistent Storage provides an encrypted storage area on the Tails USB stick for selected files and settings.

This section explores its purpose, configuration, and security considerations.

## Learning Objectives

By the end of this section, you should be able to:

- Explain the purpose of Persistent Storage.
- Understand the difference between temporary and persistent data.
- Understand how Persistent Storage is protected by encryption.
- Create and configure Persistent Storage.
- Identify the types of information that can be retained.
- Understand the importance of protecting the Persistent Storage passphrase.

## Understanding Data Persistence

A normal Tails session and Persistent Storage have different purposes:

| Storage Type | Purpose |
|---|---|
| Temporary session data | Information used during the current session |
| Persistent Storage | Selected information retained between sessions |

The following diagram illustrates the general concept:

```text
Tails Session
     |
     v
Create or Download Data
     |
     v
Is Persistence Needed?
     |
  +--+--+
  |     |
 No    Yes
  |     |
  v     v
Keep    Save to
Temporarily Persistent Storage
  |     |
  v     v
Shutdown Retained Data
```

## Chapters

| Chapter | Topic | Description |
|---|---|---|
| 01 | [What Is Persistent Storage?](./1-What-is-Persistent-Storage.md) | Understanding its purpose and how it works |
| 02 | [Create Persistent Storage](./2-Create-Persistent-Storage.md) | Creating and configuring the encrypted storage area |
| 03 | [Encrypted Data](./3-Encrypted-Data.md) | Understanding encryption, data protection, and security considerations |

## Recommended Learning Order

1. Understand why Persistent Storage exists.
2. Learn how temporary and persistent data differ.
3. Follow the official procedure to create Persistent Storage.
4. Explore the available configuration options.
5. Understand how encryption protects retained information.
6. Review the risks associated with storing sensitive data.

## Security Considerations

Persistent Storage is useful, but retaining information introduces additional responsibilities.

- Store only information that you actually need between sessions.
- Choose a strong and unique passphrase.
- Never share your Persistent Storage passphrase.
- Protect the physical USB stick from unauthorized access.
- Understand that encryption protects locked storage, not information while it is accessible during an unlocked session.
- Review stored information regularly.
- Keep backups of important information when appropriate.

Persistent Storage does not make every file or application automatically secure. Its protection depends on the encryption mechanism, the strength and confidentiality of the passphrase, and the security of the device.

## Official Documentation

For current instructions and supported configuration options, consult:

- [Persistent Storage Documentation](https://tails.net/doc/persistent_storage/)
- [Tails Security Warnings](https://tails.net/doc/about/warnings/)

## Expected Result

After completing this section, you should understand how Persistent Storage works, when it is appropriate to use it, and how to make informed decisions about retaining sensitive information.

The next section explores online privacy concepts and the techniques websites use to collect information about visitors.

## Navigation

[Previous: First Steps](../03-First-Steps/0-README.md)

[Back to Main Repository](../README.md)

[Next: Privacy Research](../05-Privacy-Research/0-README.md)
