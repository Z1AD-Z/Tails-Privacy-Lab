
# How Tails Works

## 1. Introduction

Tails is a live operating system designed to provide a privacy-focused environment.

Unlike a conventional operating system that is normally installed on a computer's internal drive, Tails is usually started from a USB stick.

Its design combines several mechanisms:

- A live operating system environment.
- Network traffic routing through the Tor network.
- Restrictions on direct internet connections.
- Temporary session data.
- Optional encrypted Persistent Storage.

Understanding how these components work together helps explain both the capabilities and limitations of Tails.

## 2. Boot Process

When a computer starts, its firmware initializes the hardware and identifies available boot devices.

If the USB stick containing Tails is selected as the boot device, the computer loads Tails instead of the operating system installed on its internal drive.

The general boot sequence is:

```text
Computer Starts
      |
      v
BIOS / UEFI
      |
      v
USB Boot Device Selected
      |
      v
Tails Bootloader
      |
      v
Linux Kernel and System Components
      |
      v
Tails Desktop Environment
      |
      v
Welcome Screen
      |
      v
Tails Session
```

Once the system has started, the user can access the desktop and available applications.

Tails runs independently of the operating system installed on the computer's internal drive.

However, booting from a USB stick does not mean that the computer's hardware or firmware is automatically trustworthy.

## 3. Tails System Architecture

Tails combines the operating system, privacy tools, applications, and network restrictions into one environment.

The following diagram provides a simplified conceptual overview:

```text
+------------------------------------------+
|                  USER                    |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
|             TAILS DESKTOP                |
|                                          |
|  +-------------+   +------------------+  |
|  | Applications|   | Privacy Tools    |  |
|  |             |   |                  |  |
|  | Tor Browser |   | Encryption Tools |  |
|  | Thunderbird |   | Password Manager |  |
|  | Utilities   |   | Other Tools      |  |
|  +-------------+   +------------------+  |
|                    |                     |
|                    v                     |
|        Network Restrictions              |
|        and Tor Integration               |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
|                TOR NETWORK               |
|                                          |
|       Entry Relay / Guard                |
|                    |                     |
|                    v                     |
|             Middle Relay                 |
|                    |                     |
|                    v                     |
|              Exit Relay                  |
+------------------------------------------+
                    |
                    v
+------------------------------------------+
|           DESTINATION SERVER             |
+------------------------------------------+
```

This is a conceptual representation, not a complete diagram of Tails' internal implementation.

Tails also includes system services, security mechanisms, and other components that are not represented here.

## 4. How Internet Traffic Is Handled

One of the main characteristics of Tails is that internet connections are routed through the Tor network by default.

Tails is designed to prevent applications from connecting directly to the internet outside Tor.

If an application attempts to establish an internet connection without using the supported Tor routing mechanisms, the connection is blocked by default.

This reduces the risk of accidentally exposing the user's original IP address through an application that is not configured to use Tor.

The simplified traffic flow is:

```text
Application
     |
     v
Tails Network Restrictions
     |
     v
Tor Network
     |
     v
Destination Server
```

This protection does not mean that every type of network communication is supported.

For example, UDP and ICMP connections cannot go through Tor and are blocked in Tails.

Local network connections are a separate case and are not necessarily anonymous or routed through Tor.

## 5. Understanding the Tor Network

Tor is a network designed to help users communicate with destinations without revealing their original network location directly to those destinations.

Instead of connecting directly to a website, Tor Browser establishes a connection through a circuit of Tor relays.

### 5.1. Tor Circuit

A typical Tor circuit uses three relays:

| Relay | Role |
|---|---|
| Entry Relay (Guard) | Receives the connection from the user's Tor client. It can see the user's IP address but does not normally know the final destination. |
| Middle Relay | Forwards traffic between the entry and exit relays. |
| Exit Relay | Connects to the destination server and sends the traffic to it. |

Simplified connection:

```text
User
  |
  v
Entry Relay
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

Each relay has limited knowledge about the connection.

No single relay in a normal circuit is designed to know both the user's original IP address and the final destination.

### 5.2. Encryption Between Relays

Tor uses multiple layers of encryption to protect data as it travels through the circuit.

Each relay processes the layer intended for it and forwards the remaining traffic.

However, Tor does not automatically provide end-to-end encryption between the user's browser and the destination website.

For example:

- With HTTPS, the connection between the browser and the website is encrypted.
- With HTTP, traffic between the exit relay and the website is not encrypted.

For this reason, HTTPS remains important when using Tor.

### 5.3. Tor Browser

Tor Browser is configured to work with the Tor network.

It includes privacy protections designed to reduce tracking and browser fingerprinting.

It also helps users avoid some common configuration mistakes that could expose identifying information.

However, logging into personal accounts, sharing identifying information, or changing browser behavior can still compromise anonymity.

## 6. Session Data and Memory

Tails is designed to operate as an amnesic live system.

During a session, applications and system components use memory to process information and perform tasks.

By default, Tails does not normally retain session data on the computer's internal storage.

When the computer shuts down, information held in volatile memory is normally lost.

The simplified lifecycle is:

```text
Tails Starts
     |
     v
Temporary Session Created
     |
     v
User Performs Activities
     |
     v
Session Data Exists in Memory
     |
     v
Tails Shuts Down
     |
     v
Volatile Memory Loses Its Contents
```

This design helps reduce the amount of information left behind after a session.

It does not guarantee complete forensic erasure or eliminate every possible trace.

## 7. Persistent Storage

Although Tails is designed to avoid retaining session data by default, users can configure an optional feature called Persistent Storage.

Persistent Storage allows selected information to remain available between sessions.

It is stored in an encrypted area on the Tails USB stick.

Depending on the features configured, it can retain selected files, settings, and other supported data.

The basic concept is:

```text
                  TAILS USB
                      |
          +-----------+-----------+
          |                       |
          v                       v
   Tails System            Persistent Storage
          |                       |
          v                       v
   Temporary Session       Encrypted Data
          |                       |
          v                       v
   Lost at Shutdown        Available Again
                           After Unlocking
```

Persistent Storage is optional.

Users should carefully consider which information they need to keep because retained information may create additional risks if the USB stick is lost or compromised.

For more information, see [Persistent Storage](../04-Persistent-Storage/0-README.md).

## 8. What Happens When Tails Shuts Down?

When Tails shuts down:

1. Running applications are closed.
2. The active session ends.
3. Temporary data held in volatile memory is normally lost.
4. Persistent Storage remains on the USB stick.
5. The computer can then boot another operating system.

The shutdown process helps limit the retention of session information.

However, information saved to external devices, online services, or Persistent Storage is not automatically removed.

For practical shutdown instructions, see [Shutdown](../03-First-Steps/5-Shutdown.md).

## 9. Summary

Tails combines several privacy-focused mechanisms:

- It starts from removable media.
- It runs independently of the computer's installed operating system.
- It routes internet connections through Tor by default.
- It blocks unsupported direct internet connections.
- It uses an amnesic design to reduce session data retention.
- It provides optional encrypted Persistent Storage.

These mechanisms work together to provide a privacy-focused environment.

However, Tails does not guarantee complete anonymity or protection against every security threat.

Understanding how its components work is essential for using it responsibly.

## 10. Additional Resources

- [How Tails Works](https://tails.net/doc/about/)
- [Why Does Tails Use Tor?](https://tails.net/doc/anonymous_internet/tor/why/)
- [Tor Project - How Tor Works](https://support.torproject.org/about-tor/)
- [Tor Project - HTTPS and Tor](https://support.torproject.org/about-tor/security/https-encryption-and-tor/)
- [Tails Persistent Storage](https://tails.net/doc/persistent_storage/)

## Navigation

[Previous: What Is Tails?](./1-What-is-Tails.md)

[Back to Introduction](./0-README.md)

[Next: Privacy vs. Anonymity](./3-Privacy-vs-Anonymity.md)
