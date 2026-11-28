
# Welcome Screen

## 1. Introduction

After Tails finishes booting, the **Welcome Screen** appears before the desktop.

This screen allows you to configure basic settings for your session, unlock an existing Persistent Storage, and choose optional security or accessibility settings.

You can keep the default configuration in most situations and start Tails directly.

## 2. Language and Region

The **Language & Region** section allows you to configure three options.

| Setting | Purpose |
|---|---|
| Language | Changes the language used by the Tails interface. |
| Keyboard Layout | Configures the keyboard layout so that the keys produce the expected characters. |
| Formats | Configures regional formats such as date, time, measurement units, first day of the week, and paper size. |

Choose the appropriate language and keyboard layout before starting your session.

**Important:** The keyboard layout matters when entering passwords and commands. Make sure it matches your physical keyboard.

## 3. Persistent Storage

If an encrypted Persistent Storage already exists on your USB stick, the Welcome Screen allows you to unlock it.

1. Locate the Persistent Storage section.
2. Enter your passphrase.
3. Select **Unlock** or **Unlock Encryption**, depending on the interface version.
4. Wait for the storage to be unlocked.

Once unlocked, the persistent data and enabled features become available during your session.

If you have not created Persistent Storage yet, you can select **Create Persistent Storage**. Tails will guide you to its configuration after the desktop starts.

For more information, see:

- [What Is Persistent Storage?](../04-Persistent-Storage/1-What-is-Persistent-Storage.md)
- [Create Persistent Storage](../04-Persistent-Storage/2-Create-Persistent-Storage.md)

## 4. Additional Settings

The **Additional Settings** section provides optional configuration before starting Tails.

Select the **+** button to display the available settings.

### Administration Password

By default, no administration password is configured.

You can set one if you need administrative privileges for tasks such as:

- Installing additional software.
- Accessing internal hard disks.
- Performing system administration tasks.

The password is valid only for the current Tails session.

**Security recommendation:** Leave this option disabled unless you have a specific administrative task. Setting an administration password increases the consequences of someone gaining access to your running session.

### MAC Address Anonymization

A MAC address is a hardware identifier assigned to a network interface.

Tails enables MAC address anonymization by default. This feature attempts to replace the original MAC address with a randomized address when connecting to a network.

Its purpose is to make it harder for a local network to identify and track your device using its original hardware address.

Disabling this feature may be necessary in some network environments where anonymization causes connectivity problems.

**Recommendation:** Keep MAC address anonymization enabled unless you have a specific compatibility reason to disable it.

Remember that MAC address anonymization does not make your device completely unidentifiable.

### Network Connection

The Welcome Screen provides a setting to disable all networking.

This can be useful when you want to start an offline session, for example, when working with local documents without needing an Internet connection.

If you need Tor or other network services, do not disable networking.

## 5. Accessibility Options

Tails provides accessibility features through the accessibility menu in the top panel.

Depending on your needs, you can enable options such as:

- Screen reader.
- Large text.
- Other assistive technologies.

These options can help make the interface easier to use.

## 6. Start Tails

After configuring the required settings:

1. Review your language and keyboard layout.
2. Unlock Persistent Storage if you need it.
3. Review Additional Settings and enable only the options you require.
4. Select **Start Tails**.
5. Wait for the desktop to load.

If you do not need any custom settings, you can simply select **Start Tails** using the default configuration.

## 7. Security Recommendations

Before starting a session, consider the following:

- Use the correct keyboard layout before entering passwords.
- Keep MAC address anonymization enabled in normal circumstances.
- Do not configure an administration password unless necessary.
- Unlock Persistent Storage only when you need access to its contents.
- Disable networking if your task does not require an Internet connection.
- Avoid changing security settings without understanding their purpose.

The default configuration is designed to be safe for most users.

## 8. Navigation

- [← Previous: Boot Tails from a USB Stick](../02-Installation/5-Boot-from-USB.md)
- [Next → Connect to Tor](./2-Connect-to-Tor.md)
- [Back to First Steps](./0-README.md)
- [Back to Main README](../README.md)
