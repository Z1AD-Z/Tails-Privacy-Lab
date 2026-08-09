# Browser Fingerprinting

Websites can sometimes distinguish browsers by combining multiple technical characteristics, even when traditional cookies are not used.

---

## What Is Browser Fingerprinting?

> Browser fingerprinting is a technique that combines information about a browser and its environment to create a potentially identifying or distinguishing profile.

A fingerprint is not necessarily a person's identity by itself. Its privacy significance comes from the ability to distinguish or recognize a browser across interactions.

---

## What Information Can Contribute?

| Signal | Example |
|---|---|
| Browser | Browser type/version |
| Operating system | Platform information |
| Screen | Resolution or display characteristics |
| Language | Browser language settings |
| Time zone | Local time-zone configuration |
| Fonts | Available font information |
| Graphics | Rendering characteristics |
| Hardware | Certain exposed capabilities |

Browsers restrict access to many properties, and the exact available signals depend on the browser and current web standards.

---

## How Fingerprinting Works

```text
Website
   ↓
Collects browser signals
   ↓
Combines signals
   ↓
Creates a fingerprint
   ↓
Attempts to distinguish the browser
```

A single characteristic is usually not enough on its own; multiple characteristics can be combined to increase distinctiveness.

---

## Why Fingerprinting Matters

Fingerprinting can potentially be used to:

- Distinguish visitors
- Support tracking
- Detect returning browsers
- Combine information with other identifiers

> Fingerprinting does not automatically reveal a person's real-world identity.

---

## Tor Browser and Fingerprinting

> Tor Browser is designed to make users' browsers look more similar to one another, reducing the uniqueness of individual browser configurations.

```text
Many Users
   ↓
Similar Browser Configuration
   ↓
Harder to distinguish individual browsers
```

This is different from simply changing every browser setting to something unusual.

---

## Why Customization Can Be a Problem

> [!WARNING]
> Changing browser settings, installing unusual extensions, or creating a
> highly customized browser configuration can make a browser more distinctive
> and may reduce the privacy benefits of a standardized configuration.

---

## Tails + Tor Browser

```text
Tails
  ↓
Tor Network
  +
Tor Browser
  ↓
Privacy-oriented browsing environment
```

Tails and Tor Browser address different parts of the privacy problem: Tails provides the operating-system environment, Tor provides the network routing, and Tor Browser provides browser-level privacy protections. This combination does not eliminate fingerprinting completely.

---

## Fingerprinting vs Cookies

| Cookies | Fingerprinting |
|---|---|
| Stores information in the browser | Uses observable browser characteristics |
| Can be deleted | Can be harder to reset |
| Often uses explicit identifiers | Can work through combinations of signals |
| Browser storage is involved | Browser/device characteristics are involved |

Both can contribute to tracking.

---

## Practical Rules

```text
[ ] Use the Tor Browser included with Tails
[ ] Avoid unnecessary extensions
[ ] Avoid unnecessary customization
[ ] Keep Tails updated
[ ] Do not assume fingerprinting is completely prevented
[ ] Understand that websites can use multiple tracking methods
```

---

## Quick Knowledge Check

1. What is browser fingerprinting?
2. What types of information can contribute to a fingerprint?
3. Why can combining multiple signals be useful for tracking?
4. Why does Tor Browser aim for browser uniformity?
5. Why can excessive browser customization reduce privacy?

---

## Navigation

[← Website Tracking](./3-Website-Tracking.md)

[Next → Cookies & Sessions](./5-Cookies-and-Sessions.md)