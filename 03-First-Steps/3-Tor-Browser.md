
# Tor Browser

## 1. Introduction

**Tor Browser** is a web browser based on Mozilla Firefox and configured to access the Internet through the Tor network.

In Tails, Tor Browser is the primary application for web browsing.

It is designed to reduce tracking, limit browser fingerprinting, and protect the user's network location by routing connections through Tor.

However, Tor Browser does not guarantee complete anonymity. Your browsing behavior, account logins, downloaded files, and personal information can still reveal your identity.


## 2. Open Tor Browser

The following screenshot shows Tor Browser running in Tails.

![Tor Browser running in Tails](../assets/tor-browser.png)

The browser interface provides access to the address bar, navigation controls, tabs, and privacy-related settings.

To start Tor Browser:

1. Make sure Tails is connected to the Tor network.
2. Open the Applications menu.
3. Select **Internet → Tor Browser**, or use the available Tor Browser shortcut.
4. Wait for the browser to open.
5. Enter a website address in the address bar.

If Tor is not connected, resolve the connection issue before attempting to browse.

## 3. How Tor Browser Works

Tor Browser sends its network traffic through the Tor network.

Instead of connecting directly to a website, the browser uses a Tor circuit containing three relays.

```text
Your Computer
      |
      v
Tor Browser
      |
      v
Entry Guard
      |
      v
Middle Relay
      |
      v
Exit Relay
      |
      v
Website
```

Each relay has a limited view of the connection:

- **Entry Guard:** Knows the user's IP address but does not normally know the final destination.
- **Middle Relay:** Passes traffic between the entry and exit relays.
- **Exit Relay:** Connects to the destination website but does not normally know the user's original IP address.

The circuit is designed so that no single relay normally knows both the user's original IP address and the final destination.

## 4. Privacy Features

Tor Browser includes several features designed to improve privacy.

### 4.1 Anti-Tracking Protections

Tor Browser includes protections against common tracking techniques.

These protections help reduce the ability of websites to identify users across browsing sessions.

### 4.2 Fingerprinting Resistance

Browser fingerprinting collects technical characteristics of a browser and device to create an identifying profile.

Tor Browser attempts to reduce fingerprinting by making its users' browser configurations more similar.

This makes it harder for websites to distinguish one Tor Browser user from another based on technical characteristics.

### 4.3 Security Levels

Tor Browser provides different security levels that control certain browser features.

The available levels are:

| Security Level | Description |
|---|---|
| Standard | Enables normal browser functionality with Tor Browser's default privacy protections. |
| Safer | Disables some features that may be used in attacks or tracking. |
| Safest | Disables additional features, which may affect how some websites function. |

You can change the security level through the browser's security settings.

**Recommendation:** Use the Standard level for ordinary browsing. Consider Safer or Safest when accessing potentially risky content, understanding that some websites may not work correctly.

## 5. HTTPS and Website Encryption

Tor protects the route between your computer and the Tor network, but it does not automatically encrypt every connection between the Tor exit relay and the destination website.

For this reason, HTTPS remains important.

HTTPS encrypts communication between your browser and the website, helping protect information from being read or modified in transit.

Whenever possible:

- Prefer HTTPS websites.
- Check the address bar before entering sensitive information.
- Do not ignore browser certificate warnings.
- Avoid entering passwords on suspicious websites.

## 6. Good Browsing Practices

### Avoid Personal Accounts

Logging into personal accounts can identify you even when using Tor.

For example, signing into your personal email or social media account connects your browsing activity to an account associated with your identity.

### Do Not Install Unnecessary Extensions

Additional browser extensions can introduce security risks and make your browser configuration more distinctive.

Use the default Tor Browser configuration unless you have a specific and well-understood reason to change it.

### Avoid Changing Browser Settings Without Understanding Them

Changing certain settings can reduce fingerprinting resistance or weaken privacy protections.

Keep the default configuration whenever possible.

### Be Careful with Downloads

Downloaded documents and applications can contain identifying information or malicious content.

Some documents may also contact external resources when opened outside Tor.

Follow the recommendations in:

- [Downloads and Metadata](../05-Privacy-Research/6-Downloads-and-Metadata.md)

### Do Not Use Torrent Applications Through Tor

Tor is not designed for high-volume peer-to-peer file sharing.

Torrent applications can expose your real IP address and create risks for other Tor users.

Avoid using Tor for torrent downloads.

## 7. Common Mistakes

| Mistake | Why It Is a Problem |
|---|---|
| Logging into personal accounts | Can directly associate activity with your identity. |
| Installing unnecessary extensions | May increase fingerprinting and attack surface. |
| Ignoring HTTPS | Can expose traffic between the Tor exit relay and the website. |
| Opening downloaded files without caution | May expose information or execute malicious content. |
| Using torrent applications | Can expose your IP address and overload the Tor network. |
| Assuming Tor guarantees anonymity | User behavior can still reveal identity. |

## 8. Verify Your Browser Connection

You can check whether Tor Browser is using the Tor network by visiting:

https://check.torproject.org/

The page provides an indication of whether your browser is connected through Tor.

Remember that this check only verifies the browser connection. It does not guarantee that every activity on your computer is anonymous.

## 9. Key Takeaways

- Tor Browser is the main web browser used in Tails.
- It routes browsing traffic through the Tor network.
- Its privacy protections help reduce tracking and fingerprinting.
- HTTPS remains important when accessing websites.
- Personal accounts and careless browsing behavior can reveal your identity.
- Tor Browser improves privacy but does not guarantee complete anonymity.

## 10. Official Documentation

- [Tails: Tor Browser](https://tails.net/doc/anonymous_internet/Tor_Browser/)
- [Tor Project: Tor Browser](https://www.torproject.org/download/)
- [Tor Browser Manual](https://tb-manual.torproject.org/)

## 11. Navigation

- [← Previous: Connect to Tor](./2-Connect-to-Tor.md)
- [Next → Files and Folders](./4-Files-and-Folders.md)
- [Back to First Steps](./0-README.md)
- [Back to Main README](../README.md)
