
# What Is Tails?

## 1. Introduction

Tails (The Amnesic Incognito Live System) is a free, portable operating system designed to help protect users' privacy and anonymity.

It is based on Debian GNU/Linux and is normally started from a USB stick instead of the operating system installed on a computer.

Tails is designed to reduce the traces left by a user's activity on the computer and to route internet connections through the Tor network by default.

Its main purpose is to provide a privacy-focused environment that can be used on different computers without relying on their installed operating systems.

## 2. What Does Tails Mean?

The name Tails is an acronym:

**The Amnesic Incognito Live System**

Each part describes an important aspect of the operating system:

| Term | Meaning |
|---|---|
| Amnesic | Tails does not normally retain session data after shutdown, unless the user explicitly saves it using Persistent Storage or another storage device. |
| Incognito | Tails is designed to help protect users' privacy and anonymity when using the internet. |
| Live System | Tails runs directly from removable media, such as a USB stick, without requiring a traditional installation on the computer's internal drive. |

## 3. How Does Tails Work?

Tails is started from a USB stick. Instead of booting into Windows, macOS, or another installed operating system, the computer starts Tails.

During operation:

1. Tails runs as the active operating system.
2. Its applications provide tools for everyday tasks and privacy-conscious activities.
3. Internet connections are routed through the Tor network by default.
4. Session data is normally kept separate from the computer's internal storage.
5. When Tails shuts down, session data stored in memory is lost.

This design helps reduce the amount of information left on the computer after a session.

However, it does not guarantee that no trace can ever remain. Hardware, firmware, external devices, network infrastructure, and user behavior can introduce other risks.

## 4. Main Features

### 4.1. Portable Operating System

Tails can be started from a compatible USB stick on different computers.

It does not require a conventional installation on the computer's internal drive.

This makes it useful when a separate operating environment is needed.

### 4.2. Tor Network Integration

Tails routes internet connections through the Tor network by default.

Tor sends traffic through a series of relays to make it more difficult to associate a user's network connection with their destination.

This helps protect information such as the user's original IP address from the websites they visit.

However, Tor does not make users completely anonymous. Websites may still identify users through account logins, personal information, browser behavior, or other identifying actions.

### 4.3. Amnesic Design

By default, Tails is designed not to retain session data on the computer's internal storage.

When the system shuts down, information held in temporary memory is normally lost.

This reduces the amount of session information available to someone who later accesses the computer.

The behavior is different when users deliberately save information to Persistent Storage or another storage device.

### 4.4. Encrypted Persistent Storage

Tails includes an optional Persistent Storage feature.

It allows users to save selected files, settings, and other supported data between sessions in an encrypted area on the USB stick.

Persistent Storage is optional and must be configured by the user.

It provides convenience, but it also means that selected information remains available across sessions. Users should consider carefully what they choose to retain.

### 4.5. Privacy-Focused Applications

Tails includes a selection of applications configured with privacy and security in mind.

Examples include:

- Tor Browser for web browsing.
- Thunderbird for email.
- KeePassXC for password management.
- GnuPG tools for encryption and digital signatures.
- Additional utilities for working with documents and files.

The applications included may change between Tails releases. Consult the official documentation for the current list.

## 5. What Can Tails Help Protect?

Tails can help reduce several common privacy risks.

| Area | How Tails Helps |
|---|---|
| Local session data | Reduces the information normally retained on the computer's internal storage after shutdown. |
| Network privacy | Routes internet connections through Tor by default. |
| Separation of activities | Provides a separate operating environment from the computer's installed system. |
| Persistent information | Offers encrypted Persistent Storage for selected data. |
| Online tracking | Tor Browser includes protections designed to reduce tracking and browser fingerprinting. |

These protections have limitations and should not be interpreted as guarantees.

## 6. What Tails Does Not Guarantee

Tails is not a complete security solution.

It cannot automatically protect users against:

- Malware or compromised hardware.
- Hardware or firmware-level attacks.
- Physical surveillance.
- Identification through personal accounts.
- Personal information voluntarily disclosed online.
- Every possible network or traffic analysis attack.
- Unsafe handling of downloaded files.
- Mistakes in operational security.

Using Tails does not eliminate the need for a threat model and responsible security practices.

For more information, see [What Tails Does Not Protect Against](../07-Security-Limitations/1-What-Tails-does-not-protect.md).

## 7. When Is Tails Useful?

Tails can be useful in situations where users need a separate, privacy-focused operating environment.

Examples include:

- Conducting privacy-conscious online research.
- Browsing the internet through Tor.
- Working with sensitive documents.
- Using a temporary operating environment on a compatible computer.
- Learning about Linux, Tor, and privacy technologies.

Whether Tails is appropriate depends on the user's objectives, environment, and threat model.

## 8. Summary

Tails is a Debian-based live operating system designed to help protect privacy and anonymity.

Its main characteristics are:

- It runs from removable media such as a USB stick.
- It routes internet connections through Tor by default.
- It is designed to minimize session data retained on the computer.
- It provides optional encrypted Persistent Storage.
- It includes applications configured with privacy and security in mind.

Understanding both its capabilities and limitations is essential before using it for privacy-sensitive activities.

## 9. Additional Resources

- [Official Tails Website](https://tails.net/)
- [About Tails](https://tails.net/about/)
- [How Tails Works](https://tails.net/doc/about/)
- [Tails Security Warnings](https://tails.net/doc/about/warnings/index.en.html)
- [Tor Project](https://www.torproject.org/)

## Navigation

[Previous: Introduction](./0-README.md)

[Next: How Tails Works](./2-How-Tails-works.md)
