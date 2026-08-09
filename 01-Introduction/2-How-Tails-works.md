# How Tails Works

Tails works by combining a Live Operating System, a set of privacy-oriented applications, and the Tor network into a single, integrated environment.

---

## High-Level Architecture

```text
                ┌──────────────┐
                │   Computer   │
                └──────┬───────┘
                       │
                    USB Boot
                       │
                       ▼
                ┌──────────────┐
                │  Tails OS    │
                └──────┬───────┘
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
      Applications  Privacy      System
                    Tools        Services
          │
          ▼
         Tor
          │
          ▼
      Internet
```

The **computer** provides the hardware Tails boots on. **Tails OS** is the operating system layer loaded from USB. **Applications** are the programs you interact with directly, such as a browser or email client. **Privacy Tools** and **System Services** support those applications with encryption, isolation, and safe default configurations. Network-capable components route their supported traffic through **Tor** before it reaches the **Internet**.

---

## Booting Tails

```text
USB → Boot → Tails starts → Tails session
```

Tails is designed to run as a **Live Operating System**, meaning it starts directly from the USB drive rather than being installed on the computer's internal drive. Each boot produces a fresh Tails session independent of the host computer's normal operating system.

---

## Tails and Tor

```text
Application
     ↓
   Tails
     ↓
    Tor
     ↓
 Internet
```

Tails is configured to route supported network traffic through Tor, which relays that traffic through multiple nodes before it reaches its destination. This provides privacy and anonymity protections for that traffic, but it does not make the user completely anonymous — outcomes still depend on application behavior, configuration, and user actions.

---

## Session and Persistence

```text
Start Tails
    ↓
Use Tails
    ↓
Shutdown
    ↓
Session ends
```

By default, Tails is designed to minimize persistence: when a session ends, most data from that session does not remain. **Persistent Storage** is an optional, encrypted feature that allows selected data to remain between sessions. How to configure it is covered in a later lesson.

---

## Why the Architecture Matters

- Provides a portable, privacy-focused environment usable on different computers
- Reduces local data persistence by default
- Integrates Tor directly rather than requiring separate configuration
- Keeps the Tails session separate from the computer's normal operating environment
- Offers optional encrypted Persistent Storage when needed

---

## Important Limitation

> [!WARNING]
> Tails and Tor do not guarantee complete anonymity or security.
> Applications, user behavior, accounts, hardware, and the threat model still matter.

---

## Simple Mental Model

```text
USB
 ↓
Tails
 ↓
Privacy Tools
 ↓
Tor
 ↓
Internet
```

This is a simplified model intended to build intuition, not a complete representation of every component inside Tails.

---

## Navigation

[← What is Tails](./1-What-is-Tails.md)

[Next → Privacy vs Anonymity](./3-Privacy-vs-Anonymity.md)