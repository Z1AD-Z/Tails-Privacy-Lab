
# What Tails Does Not Protect

## 1. Introduction

Tails is designed to help users preserve their privacy and anonymity online.

It routes supported Internet connections through the Tor network and provides an amnesic operating environment.

However, Tails is not a complete security solution.

Understanding its limitations is essential to using it responsibly.

This chapter explains common situations in which Tails cannot fully protect users.

## 2. Information You Voluntarily Share

Tails cannot prevent you from revealing personal information voluntarily.

For example:

- Logging into a personal email account.
- Using personal social media accounts.
- Providing your real name.
- Sharing your phone number.
- Uploading personal photographs.
- Providing identifying information in online forms.

Even when using Tor, a website can identify you through information you provide.

**Example:**

```text
User connects through Tor
          |
          v
Website receives Tor exit IP
          |
          v
User logs into personal account
          |
          v
Website identifies the account
```

Using Tor does not make personal account activity anonymous.

## 3. Malware and Software Vulnerabilities

Tails includes security protections, but it cannot guarantee protection against every malicious file or software vulnerability.

Potential risks include:

- Malicious documents.
- Compromised applications.
- Browser vulnerabilities.
- Exploitation of the operating system.
- Hardware or firmware vulnerabilities.

Opening an untrusted file may expose the system to risks.

For this reason:

- Download files only from trusted sources.
- Avoid opening suspicious attachments.
- Keep Tails updated.
- Avoid unnecessary software installation.
- Treat unexpected files with caution.

## 4. Activities Outside Tor

Tails routes supported Internet traffic through Tor, but not every activity performed on a computer is necessarily protected in the same way.

For example:

- Activities performed in another operating system.
- Data saved to an external storage device.
- Information entered into applications that are not routed through Tor.
- Actions performed using another device.

The user must understand which applications and network connections are covered by Tails.

Do not assume that simply running Tails makes every device or application anonymous.

## 5. Network-Level Observation

Tor helps protect the relationship between a user's original IP address and the destination website.

However, an observer monitoring the local network may still be able to detect that a connection to the Tor network is being established.

For example, an Internet service provider may observe connections to Tor infrastructure.

Tor does not automatically hide the fact that Tor is being used.

## 6. Traffic Correlation

Tor uses multiple relays to separate knowledge of the user's original IP address from the destination website.

However, Tor does not eliminate every traffic-analysis risk.

A sufficiently capable observer monitoring both ends of a connection may attempt to correlate traffic patterns and timing.

This is one reason Tor should not be considered a guarantee of complete anonymity.

## 7. Physical Access to the Computer

Tails provides protections for temporary session data, but it cannot protect against every physical attack.

Potential risks include:

- Someone observing your screen.
- Someone recording your activity with a camera.
- Hardware keyloggers.
- Compromised firmware.
- Physical access to an unlocked session.
- Theft of an unlocked Persistent Storage session.

Always consider the physical security of the computer and surrounding environment.

## 8. Persistent Storage

Persistent Storage allows selected information to remain available between Tails sessions.

It is encrypted, but it introduces additional considerations.

For example:

- The encryption passphrase must remain private.
- Data is accessible while Persistent Storage is unlocked.
- Files intentionally saved there remain after shutdown.
- An unlocked session may expose stored information to someone with access to the computer.

Persistent Storage is useful, but it does not provide protection against every threat.

For more information:

- [Persistent Storage](../04-Persistent-Storage/0-README.md)
- [Encrypted Data](../04-Persistent-Storage/3-Encrypted-Data.md)

## 9. Unsafe Browser

Tails includes an Unsafe Browser for specific purposes, such as accessing captive portals on certain networks.

Its traffic is not routed through Tor.

Using it for ordinary browsing can expose your real network IP address to websites.

Use it only when necessary and follow the official Tails documentation.

## 10. User Behavior and Operational Security

Technical protections cannot compensate for every unsafe decision.

Examples of risky behavior include:

- Reusing personal accounts.
- Sharing identifying information.
- Downloading files from unknown websites.
- Disabling privacy protections without understanding the consequences.
- Leaving Persistent Storage unlocked.
- Saving sensitive files to unencrypted external devices.

Operational security requires consistent and careful behavior.

For additional information:

- [Operational Security](./3-Operational-Security.md)

## 11. What Tails Helps Protect Against

Tails provides several important protections:

| Protection | How Tails Helps |
|---|---|
| Local traces from temporary sessions | Uses an amnesic environment by default |
| Original IP exposure to destination websites | Routes supported Internet traffic through Tor |
| Persistent data exposure when locked | Encrypts Persistent Storage |
| Some forms of browser tracking | Includes Tor Browser privacy protections |
| Network traffic interception | Uses Tor and HTTPS where supported |

These protections have limitations and depend on correct use.

## 12. Key Takeaways

- Tails does not prevent users from revealing their identities.
- It does not guarantee protection against malware or every vulnerability.
- Not every application or network activity is necessarily routed through Tor.
- Network observers may detect Tor usage.
- Traffic correlation remains a potential threat.
- Physical access and compromised hardware can undermine security.
- Persistent Storage retains selected information intentionally.
- User behavior remains an important part of operational security.

## 13. Navigation

- [Back to Security Limitations](./0-README.md)
- [Next → Common Mistakes](./2-Common-Mistakes.md)
- [Practical Workflows](../06-Practical-Workflows/0-README.md)
- [Back to Main README](../README.md)
