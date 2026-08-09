# Tor Browser

Tor Browser is the main web browser used in Tails for accessing websites through the Tor network.

![Tor Browser in Tails](../assets/tor-browser.png)
---

## What Is Tor Browser?

- Tor Browser is based on Firefox.
- It is configured to work with the Tor network.
- It is designed to reduce certain forms of tracking and fingerprinting.
- In Tails, it is integrated into the Tails/Tor environment.

Tor Browser does not make a user completely anonymous on its own; it reduces certain risks while others still depend on configuration and behavior.

---

## How It Works in Tails

```text
You
 ↓
Tor Browser
 ↓
Tails
 ↓
Tor Network
 ↓
Website
```

The browser's network traffic is handled through Tails' Tor connection, established as covered in [Connect to Tor](./2-Connect-to-Tor.md).

---

## Opening Tor Browser

```text
Tails Desktop
     ↓
Tor Browser
     ↓
Wait for Tor connection
     ↓
Open website
```

Ensure the Tor connection is established before using network applications. Exact menu names and interface locations can change between Tails releases, so follow what the current desktop shows.

---

## Basic Safe Browsing Practices

- Prefer HTTPS websites.
- Be careful when downloading files.
- Do not install unnecessary browser extensions.
- Avoid entering personal information when anonymity matters.
- Do not assume every website is trustworthy.
- Keep Tails updated.
- Follow the current Tails/Tor Browser documentation.

---

## Personal Accounts and Anonymity

```text
Tor Browser
     ↓
Tor Network
     ↓
Website
     ↓
Personal Account
     ↓
Identity can be associated with activity
```

> [!WARNING]
> Tor can protect the network connection, but it cannot prevent you from
> identifying yourself through the information or accounts you provide.

---

## Browser Fingerprinting

Websites can collect information about a browser and device configuration to help distinguish individual users. Tor Browser is designed with privacy protections intended to reduce this kind of fingerprinting.

---

## Downloads and Files

Downloading a file does not automatically make it safe to open or share.

- Downloaded files can contain sensitive metadata.
- Opening downloaded files with external applications can have privacy implications.
- Be cautious with documents and other files obtained online.

---

## Quick Checklist

```text
[ ] Tor connection established
[ ] Tor Browser opened
[ ] HTTPS used when available
[ ] Personal information avoided when appropriate
[ ] Downloads treated carefully
[ ] Suspicious websites/files avoided
```

---

## Quick Knowledge Check

1. What is Tor Browser?
2. Why does Tails use Tor Browser?
3. Why can logging into a personal account affect anonymity?
4. Does Tor Browser guarantee complete anonymity?

---

## Navigation

[← Connect to Tor](./2-Connect-to-Tor.md)

[Next → Files and Folders](./4-Files-and-Folders.md)