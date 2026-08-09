# Privacy Basics

Online privacy is about understanding what information is collected, who can access it, how it can be linked to a person, and how unnecessary exposure can be reduced.

---

## What Is Privacy?

> Privacy is the ability to control or limit how information about you, your activities, and your communications is collected, used, and exposed.

Privacy does not mean having nothing to hide. It means retaining control over what is shared and with whom, regardless of how sensitive that information is.

---

## What Information Can Be Exposed?

| Information | Example |
|---|---|
| Identity | Name, email, username |
| Location | IP address, GPS data |
| Activity | Websites visited, searches |
| Device | Browser and system characteristics |
| Files | Metadata, author information |
| Accounts | Login identities and profiles |

---

## Common Privacy Risks

```text
Online Activity
      ↓
┌─────────────────────┐
│ Tracking            │
│ Cookies             │
│ Fingerprinting      │
│ Metadata            │
│ Account Linking     │
│ Information Leaks   │
└─────────────────────┘
      ↓
Potential Privacy Exposure
```

Tracking follows activity across sites and time. Cookies store identifiers that can persist between visits. Fingerprinting distinguishes a device by its configuration. Metadata embeds hidden details inside files. Account linking connects otherwise separate activity through a shared login. Information leaks expose data unintentionally through misconfiguration or user error. Each of these is explored in more depth in later lessons of this chapter.

---

## Privacy vs Anonymity

```text
Privacy
↓
"What information about me is exposed?"

Anonymity
↓
"Can this activity be linked to my identity?"
```

These concepts are related but not identical. See [Privacy vs Anonymity](../01-Introduction/P1-rivacy-vs-Anonymity.md) for a fuller comparison.

---

## Privacy vs Security

| Privacy | Security |
|---|---|
| Controls information exposure | Protects systems and data |
| Focuses on who can learn information | Focuses on unauthorized access or modification |
| Example: reducing tracking | Example: protecting an account |

Privacy and security support each other but solve different problems.

---

## What Tails Can Help With

```text
Tails
  +
Tor
  +
Privacy-aware behavior
  ↓
Reduced unnecessary exposure
```

Tails can provide technical mechanisms that support privacy, including Tor-based network connections, a privacy-focused browsing environment, a live operating-system environment, and reduced persistence by default.

---

## What Tails Cannot Prevent

- Information you voluntarily provide
- Personal account identification
- Unsafe browsing behavior
- Malicious or compromised websites
- Hardware risks
- Poor security practices
- Information contained in files you share
- Mistakes made by the user

> [!WARNING]
> Tails is a privacy tool, not a guarantee of complete anonymity or security.
> Your behavior and threat model still matter.

---

## Privacy Principles

**Minimize** — Share only information that is necessary.

**Separate** — Avoid unnecessarily connecting different identities or activities.

**Understand** — Know what information applications and websites can expose.

**Verify** — Think critically about websites, downloads, and information.

**Update** — Keep Tails and other software current.

---

## Simple Privacy Model

```text
What do I want to protect?
          ↓
Who could access it?
          ↓
How could it be exposed?
          ↓
What can reduce the exposure?
          ↓
What risks remain?
```

This connects privacy directly with the threat-modeling concepts introduced earlier in this repository.

---

## Quick Knowledge Check

1. What is online privacy?
2. What types of information can websites collect?
3. How is privacy different from anonymity?
4. How is privacy different from security?
5. Why does user behavior matter when using Tails?

---

## Navigation

[← Privacy Research](./0-README.md)

[Next → Search Engines](./2-Search-Engines.md)