# Privacy vs Anonymity

Privacy and anonymity are related concepts, but they answer different questions and require different protections.

---

## The Four Concepts

| Concept | Meaning | Example |
|---|---|---|
| Privacy | Controlling who can access or collect your information | Reducing website tracking |
| Anonymity | Making activity harder to associate with your identity | Browsing without directly revealing your identity |
| Security | Protecting systems and information from unauthorized access | Using strong authentication |
| OPSEC | Managing behavior and information to reduce exposure | Avoiding unnecessary personal details |

---

## Privacy vs Anonymity

```text
Privacy
↓
"What information about me is exposed?"

Anonymity
↓
"Can this activity be linked back to me?"
```

A person can have privacy without being anonymous — for example, keeping the contents of a message confidential while still sending it under their real name. Anonymity does not automatically mean everything is secure either; an anonymous account can still be compromised if it is poorly protected.

---

## Where Tails Fits

```text
                 Tails
                   │
       ┌───────────┼───────────┐
       ↓           ↓           ↓
    Privacy     Anonymity    Security
       │           │           │
       └───────────┼───────────┘
                   ↓
                OPSEC
```

Tails provides technical tools that can support privacy, anonymity, and security. It does not manage OPSEC for you — the user's own behavior and threat model remain essential regardless of the tools in use.

---

## Simple Examples

**Privacy:**
A website should not unnecessarily track your browsing activity.

**Anonymity:**
A website should have difficulty connecting an activity to your real identity.

**Security:**
Your files should be protected from unauthorized access.

**OPSEC:**
You avoid revealing information that could connect separate activities to you.

---

## Important Reminder

> [!WARNING]
> Tails does not automatically provide complete privacy, anonymity, or security.
> Your accounts, behavior, applications, and threat model still matter.

---

## Quick Knowledge Check

1. What is privacy?
2. What is anonymity?
3. How is security different from anonymity?
4. Why does OPSEC matter when using Tails?

---

## Navigation

[← How Tails Works](./2-How-Tails-Works.md)
[Next → Threat Modeling](./4-Threat-Modeling.md)