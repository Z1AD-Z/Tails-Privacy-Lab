# What is Tails?

Tails is a Linux-based operating system built specifically around privacy and anonymity.

---

## What is Tails?

- Tails is a Linux-based operating system, based on Debian.
- It is designed with privacy and anonymity as core goals, not optional features.
- It runs as a **Live OS**, typically booted from a USB drive rather than installed on a computer's internal storage.
- It includes a curated set of privacy-oriented applications, pre-configured with safe defaults.
- It integrates the **Tor network** to provide network-level privacy for supported traffic.

---

## How it Works — High Level

```text
USB
 ↓
Tails OS
 ↓
Privacy Tools
 ↓
Tor
 ↓
Internet
```

You boot a computer from a Tails USB drive instead of its normal operating system. Tails then loads its bundled privacy tools, which route their supported network traffic through Tor before it reaches the internet. This flow is what allows Tails to be used without relying on the host computer's own operating system or storage.

---

## Key Characteristics

| Feature | Description |
|---|---|
| Live OS | Runs from removable media |
| Privacy | Designed to reduce unnecessary data exposure |
| Tor | Provides network anonymity features |
| Ephemeral | Sessions are designed to minimize persistence |
| Persistent Storage | Optional encrypted storage for selected data |

---

## Important Limitation

> **Tails is not a magic anonymity or security solution.** User behavior, applications, accounts, hardware, and the threat model still matter.

---

## When to Use Tails

- Privacy-focused browsing
- Legitimate research
- Learning about privacy technologies
- Using a shared computer
- Cybersecurity education

---

## What to Learn Next

[← Introduction](./README.md)
[Next → How Tails Works](./How-Tails-Works.md)