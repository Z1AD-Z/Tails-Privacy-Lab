# Connect to Tor

Tails is designed to use Tor for network privacy, and establishing the Tor connection is an important first step before browsing or using other network applications.

---

## Network Connection First

```text
Computer
   ↓
Network Connection
   ↓
Tails
   ↓
Tor
   ↓
Internet
```

Tails first needs a working network connection before it can establish a Tor connection. This may be through Wi-Fi, Ethernet, or another supported network connection, depending on your hardware.

---

## Connecting to Tor

Tails provides a Tor connection interface. Follow the current Tails interface to connect, since specific screens and labels can change between releases.

```text
Network available
      ↓
Open Tor connection
      ↓
Connect to Tor
      ↓
Tor connection established
      ↓
Use Internet applications
```

---

## How to Know It Is Connected

Confirm that Tails reports a successful Tor connection before using network applications. The exact visual indicators may change between Tails releases, so rely on what the current interface shows rather than a fixed description.

---

## What Tor Does

> Tor routes network traffic through a distributed network of relays designed to make it harder for a single observer to associate the user's connection with the final destination.

```text
You
 ↓
Tor Relay
 ↓
Tor Relay
 ↓
Tor Exit
 ↓
Internet
```

---

## Important Privacy Reminder

> [!WARNING]
> A Tor connection does not automatically make every activity anonymous.
> Logging into personal accounts, revealing identifying information, or
> making unsafe choices can still associate activity with your identity.

---

## Connection Checklist

```text
[ ] Network connection available
[ ] Tails Tor connection opened
[ ] Tor connection established successfully
[ ] Connection status checked
[ ] Ready to use network applications
```

---

## If Tor Does Not Connect

- Check that the computer has a working network connection.
- Wait and try again.
- Follow the current official Tails troubleshooting guidance.
- Do not randomly change advanced network settings.

**https://tails.net/**

---

## Quick Knowledge Check

1. Why does Tails use Tor?
2. What must be available before Tails can connect to Tor?
3. Does Tor guarantee complete anonymity?

---

## Navigation

[← Welcome Screen](./1-Welcome-Screen.md)

[Next → Tor Browser](./3-Tor-Browser.md)