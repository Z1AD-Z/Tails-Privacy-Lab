
# Create Persistent Storage

## 1. Introduction

Persistent Storage allows you to keep selected files and settings between Tails sessions.

It is created on the Tails USB stick and protected by encryption.

Before creating it, make sure that:

- Tails is installed on a USB stick using the official installation procedure.
- You can successfully boot into Tails.
- You have enough free space on the USB stick.
- You have a secure passphrase prepared.

## 2. Open Persistent Storage

After starting Tails and reaching the desktop:

1. Open the **Applications** menu.
2. Navigate to **Tails**.
3. Select **Persistent Storage**.
4. Wait for the Persistent Storage application to open.

The application allows you to create and manage your encrypted storage.

## 3. Create Persistent Storage

If Persistent Storage has not already been created, the application offers the option to create it.

Follow these steps:

1. Select **Create Persistent Storage**.
2. Enter a passphrase in the **Passphrase** field.
3. Enter the same passphrase in the confirmation field.
4. Select **Create Persistent Storage**.
5. Wait until the creation process finishes.

The creation process normally takes only a short time.

**Important:** Do not interrupt the creation process or shut down your computer while Persistent Storage is being created.

## 4. Choose a Strong Passphrase

The passphrase protects access to your encrypted Persistent Storage.

Choose a passphrase that is:

- Long.
- Difficult to guess.
- Unique.
- Easy for you to remember.
- Unrelated to your personal information.

Tails recommends using a long passphrase made of five to seven random words.

Avoid:

- Your name or date of birth.
- Common passwords.
- Simple keyboard patterns.
- Passwords already used for other accounts.
- Famous quotations or predictable phrases.

**Important:** If you forget your Persistent Storage passphrase, Tails cannot recover it for you. You may permanently lose access to the encrypted data.

## 5. Configure Persistent Storage Features

After creating Persistent Storage, you can choose which features to enable.

Each feature determines which types of information are preserved between sessions.

Common options include:

| Feature | Purpose |
|---|---|
| Personal Documents | Stores files in the Persistent folder. |
| Welcome Screen | Saves selected language, keyboard, and additional settings. |
| Tor Browser Bookmarks | Preserves browser bookmarks. |
| Network Connections | Saves Wi-Fi passwords and network configuration. |
| Tor Bridge | Preserves the last successfully used Tor bridge. |
| Printers | Preserves printer configuration. |
| Additional Software | Automatically installs selected additional software. |
| Thunderbird | Preserves supported email application data. |
| GnuPG | Preserves OpenPGP keys and configuration. |
| SSH Client | Preserves SSH keys and configuration. |
| Dotfiles | Preserves selected configuration files. |

The exact list of available features depends on your Tails version.

### Recommended Configuration

For a first setup, enable only the features you actually need.

For example:

- Personal Documents, if you need to keep files.
- Tor Browser Bookmarks, if you need to preserve bookmarks.
- Network Connections, if you want to retain network settings.

Avoid enabling unnecessary features simply because they are available.

Some advanced features can introduce additional security risks if configured incorrectly.

## 6. Save Your Configuration

After selecting the required features:

1. Review your selections.
2. Select **Save** if the application requests confirmation.
3. Wait for the configuration to be applied.
4. Close the Persistent Storage application.

In current Tails versions, changes to Persistent Storage features are generally applied immediately. Follow any instructions displayed by your installed version.

## 7. Unlock Persistent Storage at Startup

After creating Persistent Storage, you can unlock it during future Tails startups.

1. Shut down Tails.
2. Boot again from the same Tails USB stick.
3. Wait for the Welcome Screen.
4. Locate the Persistent Storage section.
5. Enter your passphrase.
6. Select **Unlock Encryption**.
7. Continue starting Tails.

Once unlocked, the data associated with your enabled features becomes available during the session.

## 8. Verify That Persistent Storage Works

It is important to test Persistent Storage before relying on it for important files.

### Practical Exercise: Test Persistent Documents

1. Start Tails.
2. Unlock Persistent Storage from the Welcome Screen.
3. Open the file manager.
4. Navigate to **Places → Persistent**.
5. Create a folder named `Tails-Test`.
6. Create a text file named `persistence-test.txt`.
7. Write a short test message.
8. Shut down Tails normally.
9. Restart Tails from the same USB stick.
10. Unlock Persistent Storage again.
11. Open the Persistent folder.
12. Verify that the test file is still present.

If the file is available after restarting, the Persistent Documents feature is working as expected.

Do not use important personal information during this test.

## 9. Security Recommendations

- Use a strong and unique passphrase.
- Enable only the features you need.
- Never share your passphrase.
- Test Persistent Storage before storing important information.
- Keep backups of important files.
- Do not assume that encrypted storage protects data while it is unlocked.
- Avoid modifying advanced persistence settings unless you understand their consequences.

## 10. Key Takeaways

- Persistent Storage is created on the Tails USB stick.
- It is protected by encryption and a passphrase.
- You choose which features should preserve data.
- You can unlock it during the Welcome Screen.
- Always test persistence before relying on it.
- Losing the passphrase can result in permanent data loss.

## 11. Official Documentation

- [Tails: Creating Persistent Storage](https://tails.net/doc/persistent_storage/create/)
- [Tails: Configuring Persistent Storage](https://tails.net/doc/persistent_storage/configure/)

## 12. Navigation

- [← Previous: What Is Persistent Storage?](./1-What-is-Persistent-Storage.md)
- [Next → Encrypted Data](./3-Encrypted-Data.md)
- [Back to Persistent Storage](./0-README.md)
- [Back to Main README](../README.md)
