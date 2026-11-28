
# Common Mistakes When Using Tails

## 1. Introduction

Tails provides privacy and security protections, but incorrect usage can reduce their effectiveness.

Many privacy risks come from misunderstandings about how Tails, Tor, and Persistent Storage work.

This chapter presents common mistakes and explains how to avoid them.

## 2. Assuming Tails Guarantees Complete Anonymity

One of the most common mistakes is believing that Tails makes every activity anonymous.

Tails helps protect supported Internet traffic through Tor, but it cannot prevent users from revealing personal information.

For example:

- Logging into personal accounts.
- Sharing a real name.
- Providing a phone number.
- Uploading identifiable photographs.
- Reusing personal usernames.

**How to avoid this mistake:**

Understand your threat model and avoid sharing identifying information during privacy-sensitive activities.

For more information:

- [Privacy vs Anonymity](../01-Introduction/3-Privacy-vs-Anonymity.md)

## 3. Using the Unsafe Browser for Normal Browsing

The Unsafe Browser is not routed through Tor.

Using it for ordinary web browsing can expose your original network IP address to websites.

It is intended for specific situations, such as accessing captive portals.

**How to avoid this mistake:**

- Use Tor Browser for normal web browsing.
- Use the Unsafe Browser only when necessary.
- Close it after completing the required task.

## 4. Logging Into Personal Accounts

Logging into personal accounts can directly identify you.

For example, using a personal email or social media account may associate your activity with your real identity.

Tor does not hide information that you voluntarily provide to a website.

**How to avoid this mistake:**

Avoid using personal accounts during research sessions where identity protection is important.

## 5. Installing Unnecessary Browser Extensions

Additional browser extensions may introduce privacy and security risks.

They can:

- Request access to browsing information.
- Change browser behavior.
- Introduce vulnerabilities.
- Make your browser configuration more distinctive.

**How to avoid this mistake:**

Keep Tor Browser's default configuration unless a specific requirement justifies a change.

## 6. Downloading Files Without Verification

Downloading files from unknown sources can expose users to malicious content.

Files may also contain metadata that reveals information about their origin.

**How to avoid this mistake:**

- Prefer official download sources.
- Verify file integrity when possible.
- Inspect file types.
- Avoid opening suspicious attachments.
- Review metadata before sharing files.

For more information:

- [Downloads and Metadata](../05-Privacy-Research/6-Downloads-and-Metadata.md)
- [Lab 03 — Secure File Handling](../06-Practical-Workflows/Lab-03-Secure-File-Handling.md)

## 7. Misunderstanding Persistent Storage

Some users assume that Tails automatically saves all their files.

Others believe that every file disappears after shutdown.

Both assumptions are incorrect.

Tails uses temporary working storage by default, while Persistent Storage retains selected information between sessions.

External storage devices may also retain files independently of Tails.

**How to avoid this mistake:**

Understand where files are saved before shutting down.

For more information:

- [Persistent Storage](../04-Persistent-Storage/0-README.md)
- [Lab 04 — Temporary Work Session](../06-Practical-Workflows/Lab-04-Temporary-Work-Session.md)

## 8. Forgetting to Shut Down Tails Properly

Simply closing applications does not end a Tails session.

A complete shutdown is necessary to end the temporary working environment.

**How to avoid this mistake:**

1. Close unnecessary applications.
2. Review temporary files.
3. Check Persistent Storage.
4. Use the system shutdown option.
5. Wait for the shutdown process to complete.

For additional information:

- [Shutdown](../03-First-Steps/5-Shutdown.md)
- [Lab 05 — Session Cleanup](../06-Practical-Workflows/Lab-05-Session-Cleanup.md)

## 9. Ignoring Physical Security

Tails cannot prevent someone from observing an unlocked computer or accessing an active session.

Physical risks include:

- Shoulder surfing.
- Unauthorized physical access.
- Hardware keyloggers.
- Theft of an unlocked device.

**How to avoid this mistake:**

Keep the computer physically secure and never leave an active session unattended.

## 10. Ignoring Updates

Using outdated software can expose users to known vulnerabilities.

Tails updates include security fixes and improvements.

**How to avoid this mistake:**

Keep Tails updated and follow the official update instructions.

Official resource:

- [Tails Documentation](https://tails.net/doc/)

## 11. Assuming Tor Protects Every Application

Tails routes supported Internet traffic through Tor, but users should not assume that every possible application or external device behaves identically.

**How to avoid this mistake:**

Understand which applications are supported and follow the official Tails documentation.

Avoid bypassing Tails network protections or changing advanced networking configurations without understanding the consequences.

## 12. Common Mistakes Summary

| Mistake | Recommended Practice |
|---|---|
| Assuming complete anonymity | Understand the limitations of Tails and Tor |
| Using the Unsafe Browser normally | Use Tor Browser for ordinary browsing |
| Logging into personal accounts | Avoid linking activity to personal identities |
| Installing unnecessary extensions | Keep default browser settings |
| Downloading untrusted files | Verify sources and inspect files |
| Misunderstanding Persistent Storage | Know where data is saved |
| Forgetting to shut down | Perform a complete shutdown |
| Ignoring physical security | Protect the computer and active session |
| Using outdated software | Keep Tails updated |
| Assuming every application uses Tor | Understand supported network behavior |

## 13. Key Takeaways

- Incorrect usage can reduce the effectiveness of privacy protections.
- Tor does not hide identities revealed through personal accounts.
- The Unsafe Browser is not routed through Tor.
- Browser extensions can introduce additional risks.
- Downloaded files should be handled carefully.
- Persistent Storage retains selected information.
- A complete shutdown is important.
- Physical security and software updates remain essential.

## 14. Navigation

- [← Previous: What Tails Does Not Protect](./1-What-Tails-does-not-protect.md)
- [Back to Security Limitations](./0-README.md)
- [Next → Operational Security](./3-Operational-Security.md)
- [Back to Main README](../README.md)
