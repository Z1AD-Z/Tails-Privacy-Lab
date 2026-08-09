# 07 — Security Limitations

> Understanding what Tails can protect against — and what it cannot.

---

## Chapter Objective

Security depends on more than the operating system.

```text
Tails
 +
Tor
 +
Browser
 +
Hardware
 +
Network
 +
Applications
 +
User Behavior
 +
Threat Model
        ↓
Overall Security & Privacy
```

A weakness in any one component can affect the overall result.

---

## What Tails Does Well

- Privacy-oriented operating environment
- Tor-based network connectivity
- Reduced persistence by default
- Privacy-focused applications
- Protection against some local traces
- Safer separation from the normal operating system

Tails does not completely prevent tracking or identification in every case.

---

## What Tails Cannot Guarantee

```text
Tails cannot guarantee:

✗ Complete anonymity
✗ Complete protection from malware
✗ Protection from every hardware attack
✗ Protection from compromised websites
✗ Protection from information voluntarily disclosed
✗ Protection from compromised accounts
✗ Protection from every network-level threat
✗ Complete removal of all possible traces
```

Each of these depends on factors outside Tails itself: the websites visited, the accounts used, the hardware running Tails, and the choices made during a session.

---

## The User Is Part of the Security Model

```text
Technology
     +
User Decisions
     ↓
Security Outcome
```

Actions such as logging into personal accounts, revealing identifying information, opening suspicious files, using unsafe external devices, ignoring security warnings, or saving unnecessary information can reduce privacy regardless of using Tails.

---

## Threat Model

> A threat model defines what you are trying to protect, from whom, and under what circumstances.

```text
What am I protecting?
        ↓
Who could access it?
        ↓
What capabilities do they have?
        ↓
What consequences could occur?
        ↓
What protections are appropriate?
```

Tails may be appropriate for some threats but insufficient for others.

[Threat Modeling](../01-Introduction/4-Threat-Modeling.md)

---

## Network Limitations

```text
User
 ↓
Local Network
 ↓
Tor
 ↓
Internet
 ↓
Website
```

Tor changes the network path, but different parties may still observe different parts of the connection.

---

## Application Limitations

Applications running inside Tails can still have vulnerabilities: browser vulnerabilities, document vulnerabilities, malicious websites, malicious files, and outdated software all remain possible.

> Tails reduces some risks but does not make applications automatically secure.

---

## Hardware Limitations

Compromised computers, malicious peripherals, firmware risks, physical access, and hardware-level attacks are outside what software privacy protections can solve.

---

## Human Error

```text
Strong Tool
     ↓
Poor Decision
     ↓
Privacy Failure
```

```text
Tails + personal login
Tails + identifying information
Tails + suspicious download
Tails + unsafe external device
```

Privacy tools cannot prevent information that the user intentionally reveals.

---

## Security vs Privacy vs Anonymity

| Concept | Meaning |
|---|---|
| Privacy | Controlling who can access information about you |
| Security | Protecting systems and information from unauthorized access |
| Anonymity | Reducing the ability to associate activity with a specific identity |

These concepts overlap but are not identical.

---

## Practical Security Mindset

```text
Don't ask:
"Is Tails secure?"

Ask:
"Secure against what?"
```

```text
Threat
  ↓
Risk
  ↓
Protection
  ↓
Residual Risk
```

Professional security is based on understanding and managing risk rather than assuming perfect protection.

---

## Chapter Checklist

```text
[ ] Understand Tails' main protections
[ ] Understand Tails' limitations
[ ] Understand the role of user behavior
[ ] Understand threat modeling
[ ] Understand network limitations
[ ] Understand application limitations
[ ] Understand hardware limitations
[ ] Distinguish privacy, security, and anonymity
```

---

##  Chapter Goal

By the end of this chapter, you should understand that Tails is a privacy
tool, not a guarantee of perfect anonymity or security.

You should be able to identify situations where Tails helps, situations where
additional protections may be required, and situations where user behavior
remains the primary risk.

---

## Navigation

[← Practical Workflows](../06-Practical-Workflows/0-README.md)

[Next → Threats & Limitations](./1-What-Tails-does-not-protect.md)