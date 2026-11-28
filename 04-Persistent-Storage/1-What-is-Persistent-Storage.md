
# What Is Persistent Storage?

## 1. Introduction

Tails is designed to forget most of the activity performed during a session.

By default, files and settings created in the temporary working environment are not preserved after shutdown.

However, some users need to keep specific information between sessions.

For this purpose, Tails provides **Persistent Storage**, an encrypted storage area on the Tails USB stick that allows selected files and configurations to survive shutdowns.

## 2. What Is Persistent Storage?

Persistent Storage is an encrypted area created on the same USB stick as Tails.

It allows you to retain selected data between different Tails sessions.

Examples include:

- Personal documents.
- Browser bookmarks.
- Wi-Fi passwords.
- Additional software configurations.
- Certain application settings.

The available features depend on which Persistent Storage options you enable.

## 3. How Does It Work?

Persistent Storage uses encryption to protect stored information.

When you create it, you choose a passphrase that is required to unlock it.

The general process is:

```text
Create Persistent Storage
          |
          v
Choose a Passphrase
          |
          v
Encrypted Storage Is Created
          |
          v
Shut Down Tails
          |
          v
Data Remains Encrypted
          |
          v
Start Tails Again
          |
          v
Enter Passphrase
          |
          v
Persistent Storage Is Unlocked
          |
          v
Access Your Saved Data
```

When Persistent Storage is locked, its contents are protected by encryption.

After unlocking it, Tails makes the data associated with your enabled features available during the session.

## 4. Temporary Storage vs Persistent Storage

Understanding the difference between temporary and persistent data is essential.

| Characteristic | Temporary Working Environment | Persistent Storage |
|---|---|---|
| Purpose | Work during the current session | Keep selected data between sessions |
| Encryption | Depends on the storage mechanism | Encrypted Persistent Storage |
| Survives shutdown | Normally no | Yes |
| Requires a passphrase to access | Not generally | Yes |
| Typical content | Temporary files and session data | Documents, bookmarks, selected settings |

**Important:** Persistent Storage does not automatically save everything you do in Tails. Only data associated with the features you enable is preserved.

## 5. Persistent Storage Features

Tails allows you to choose which types of information should be preserved.

Depending on the current Tails version, available features can include:

| Feature | Purpose |
|---|---|
| Personal Data | Store personal files and documents. |
| Welcome Screen | Remember selected Welcome Screen settings. |
| Tor Browser Bookmarks | Preserve browser bookmarks. |
| Wi-Fi | Remember Wi-Fi network passwords. |
| Additional Software | Install selected additional software automatically. |
| Thunderbird | Preserve supported email application data and settings. |
| GnuPG | Preserve OpenPGP keys and configuration. |
| SSH Client | Preserve SSH keys and configuration. |

The available options can change between Tails versions.

You should enable only the features you actually need.

## 6. Security and Limitations

Persistent Storage improves convenience, but it also introduces additional security considerations.

### Encryption

Persistent Storage is encrypted to protect its contents when locked.

However, encryption does not protect data against every threat.

For example, if someone obtains your passphrase, they may be able to unlock your storage.

### Passphrase Protection

Your passphrase is the main protection for accessing Persistent Storage.

Follow these recommendations:

- Choose a long and difficult-to-guess passphrase.
- Avoid using personal information.
- Never share your passphrase.
- Do not store it in an easily accessible location.
- Keep a secure backup of important information.

If you forget your passphrase, recovering the encrypted data may not be possible.

### Persistent Storage Is Not Hidden

Persistent Storage is encrypted, but it is not hidden.

Someone who has physical access to your USB stick may be able to determine that Persistent Storage exists.

Encryption protects its contents; it does not guarantee that its existence cannot be discovered.

### Data Can Be Exposed While Unlocked

Once Persistent Storage is unlocked, its enabled data becomes available to the running Tails session.

Encryption at rest does not protect information against every threat while it is being accessed.

For this reason, protect your running session and shut down Tails when you finish.

## 7. When Should You Use Persistent Storage?

Persistent Storage is useful when you regularly use Tails and need to retain specific information.

For example:

- Keeping research documents between sessions.
- Preserving browser bookmarks.
- Saving Wi-Fi credentials.
- Keeping supported application configurations.
- Maintaining selected security-related keys.

If your objective is to perform a completely temporary session without retaining information, you may prefer not to use Persistent Storage.

## 8. Key Takeaways

- Persistent Storage is an encrypted area on the Tails USB stick.
- It allows selected files and settings to survive shutdowns.
- Access requires a passphrase.
- You choose which Persistent Storage features to enable.
- Persistent Storage is encrypted but not hidden.
- Its contents are more exposed while unlocked.
- Forgetting the passphrase can make stored data unrecoverable.

## 9. Navigation

- [← Previous: First Steps](../03-First-Steps/5-Shutdown.md)
- [Next → Create Persistent Storage](./2-Create-Persistent-Storage.md)
- [Back to Persistent Storage](./0-README.md)
- [Back to Main README](../README.md)
