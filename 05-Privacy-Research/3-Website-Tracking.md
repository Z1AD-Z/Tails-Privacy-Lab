# Website Tracking

Websites can collect information about visitors for purposes such as analytics, personalization, advertising, security, and fraud prevention.

---

## What Is Website Tracking?

> Website tracking is the collection and analysis of information about a visitor's interactions with a website or online service.

Tracking can occur through multiple mechanisms rather than one single technology.

---

## What Can a Website Learn?

| Information | Example |
|---|---|
| IP address | Network address visible to the destination |
| Browser information | Browser type and version |
| Device information | Screen size or operating-system details |
| Pages visited | URLs and navigation |
| Referrer | Previous page that linked to the site |
| Cookies | Stored identifiers |
| Account information | Identity associated with a login |
| Interaction data | Clicks, searches, forms |

The exact information available depends on the website, browser, network, and user configuration.

---

## Common Tracking Mechanisms

**Cookies** — Small pieces of data used to maintain sessions, preferences, or identifiers.

**Tracking Pixels** — Small resources that can be used to record that content was loaded or interacted with.

**Browser Fingerprinting** — Using combinations of browser and device characteristics to help distinguish visitors.

**Server Logs** — Web servers can record information about requests and interactions.

---

## Basic Tracking Flow

```text
User
 ↓
Browser
 ↓
Website
 ↓
Request
 ↓
Website Server
 ↓
Logs / Cookies / Analytics
 ↓
Collected Information
```

Website tracking can happen even without a user explicitly creating an account.

---

## What Tor Changes

```text
Without Tor

User
 ↓
Internet
 ↓
Website
```

```text
With Tor

User
 ↓
Tor Network
 ↓
Website
```

Tor generally prevents the destination website from seeing your direct IP address.

> Tor does not prevent websites from collecting information that the user voluntarily provides or information available through normal web interactions.

---

## What Tails + Tor Browser Can Help With

The Tails environment and Tor Browser can reduce certain forms of exposure, including:

- Direct IP exposure to websites
- Persistent local browsing history
- Some forms of browser fingerprinting
- Persistent tracking mechanisms

Not all tracking is blocked.

---

## What They Cannot Prevent

- Logging into personal accounts
- Entering identifying information
- Revealing personal details
- Unsafe downloads
- Malicious websites
- Information intentionally shared with websites
- All forms of fingerprinting or tracking

> [!WARNING]
> Privacy tools reduce certain forms of exposure, but they cannot prevent
> information that you voluntarily provide to a website.

---

## Practical Privacy Habits

- Use the Tor Browser included with Tails.
- Avoid unnecessary personal information.
- Be cautious with logins.
- Treat unfamiliar websites carefully.
- Avoid unnecessary downloads.
- Keep Tails updated.
- Understand what information you are providing before submitting a form.

---

## Simple Mental Model

```text
Website
   │
   ├── Network Information
   ├── Browser Information
   ├── Cookies
   ├── Interaction Data
   └── Account Information
            ↓
       Privacy Exposure
```

Different sources of information can sometimes be combined.

---

## Quick Knowledge Check

1. What is website tracking?
2. What information can a website collect?
3. What are cookies used for?
4. What does Tor change from the website's perspective?
5. Can Tor prevent information that you voluntarily provide?

---

## Navigation

[← Search Engines](./3-Search-Engines.md)

[Next → Browser Fingerprinting](./4-Browser-Fingerprinting.md)