# Common Mistakes

> Tails can provide strong privacy protections, but incorrect usage can reduce their effectiveness. Understanding common mistakes is an important part of using Tails responsibly.

---

## Mistake #1 — Logging Into Personal Accounts

```text
Tails
 ↓
Tor
 ↓
Personal Account
 ↓
Account Identity Known
```

> Tor protects the network path; it does not make an account anonymous.

---

## Mistake #2 — Revealing Personal Information

Real name, phone number, personal email, address, identifying documents, and personal usernames all fall into this category.

> Privacy tools cannot hide information that you intentionally provide to a website or person.

---

## Mistake #3 — Installing Unnecessary Extensions

Unnecessary browser modifications can increase complexity, introduce additional software, change browser behavior, and potentially affect fingerprinting protections.

> Prefer the standard Tor Browser configuration provided by Tails unless you have a specific, understood reason to change it.

---

## Mistake #4 — Downloading Everything

Unnecessary downloads create additional files, metadata, security risks, and unnecessary retained information.

```text
Need the file?
   ↓
 No → Don't download
   ↓
 Yes
   ↓
Verify source
   ↓
Download carefully
```

---

## Mistake #5 — Trusting Every Website

Using Tor does not make websites trustworthy. Common mistakes include clicking suspicious links, trusting unknown websites, ignoring HTTPS warnings, downloading unexpected files, and entering sensitive information without verification.

---

## Mistake #6 — Saving Too Much in Persistent Storage

Persistent Storage is useful when information needs to survive between sessions, but unnecessary storage increases the amount of retained information.

```text
Need the data later?
      ↓
   ┌──┴──┐
  Yes    No
   ↓      ↓
Store    Don't retain
```

[Persistent Storage](../04-Persistent-Storage/README.md)

---

## Mistake #7 — Assuming Tails Makes Everything Anonymous

> [!WARNING]
> Tails is not a guarantee of anonymity. Accounts, identifying information,
> websites, files, hardware, and user behavior can still affect privacy.

Network anonymity, identity, privacy, and security are related but distinct concepts, each requiring separate consideration.

---

## Mistake #8 — Using Untrusted Hardware

External devices can introduce risks: unknown USB drives, untrusted peripherals, public computers, and modified hardware all warrant caution.

---

## Mistake #9 — Ignoring Updates

Outdated software can contain known security vulnerabilities.

> Keep Tails updated according to the official Tails documentation.

---

## Mistake #10 — Forgetting to Clean Up

After completing a task, review downloads, documents, screenshots, Persistent Storage, and other unnecessary files.

[Session Cleanup](../06-Practical-Workflows/Session-Cleanup.md)

---

## Common Mistakes Table

| Mistake | Better Practice |
|---|---|
| Personal login | Avoid unnecessary personal accounts |
| Revealing identity | Minimize personal information |
| Unnecessary extensions | Keep the standard configuration |
| Downloading everything | Download only what is needed |
| Trusting every website | Verify sources |
| Saving everything | Store only necessary data |
| Assuming anonymity | Think in terms of threat models |
| Untrusted hardware | Use trusted devices |
| Ignoring updates | Keep Tails updated |
| Forgetting cleanup | Review the session before shutdown |

---

## The 5-Second Rule

```text
Before you:

LOGIN
  ↓
DOWNLOAD
  ↓
UPLOAD
  ↓
SHARE
  ↓
SAVE

STOP → THINK → ACT
```

Taking a few seconds to consider what information is being revealed can prevent many privacy mistakes.

---

## Final Checklist

```text
[ ] Am I revealing personal information?
[ ] Am I using a personal account?
[ ] Do I really need this download?
[ ] Is this website trustworthy?
[ ] Do I need to save this data?
[ ] Is my Tails installation updated?
[ ] Have I reviewed my session before shutdown?
```

---

## Quick Knowledge Check

1. Why can personal accounts reduce anonymity?
2. Why should unnecessary browser extensions be avoided?
3. Why should downloaded files be limited?
4. Why can excessive Persistent Storage be a problem?
5. Why is user behavior important when using Tails?

---

## Navigation

[← What Tails Does Not Protect](./1-What-Tails-does-not-protect.md)

[← Security Limitations](./0-README.md)

[Next → Threat Scenarios](./3-Operational-Security.md)