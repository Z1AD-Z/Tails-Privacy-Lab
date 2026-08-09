# Threat Modeling

Threat modeling helps you determine what needs protection, from whom, and what risks realistically remain.

---

## What is Threat Modeling?

> Threat modeling is the process of identifying what you want to protect, who or what could threaten it, how it could be exposed, and what protections can reduce the risk.

```text
What am I protecting?
          ↓
Who could threaten it?
          ↓
How could it be exposed?
          ↓
What can reduce the risk?
          ↓
What risks remain?
```

---

## The Four Basic Questions

| Question | Example |
|---|---|
| What am I protecting? | Personal documents |
| Who am I protecting it from? | Unauthorized users |
| How could it be exposed? | Malware, tracking, lost device |
| What can I do about it? | Encryption, privacy tools, safe practices |

---

## Assets

An **asset** is anything you consider worth protecting. Common examples include:

- Personal information
- Documents
- Accounts
- Location information
- Research activity
- Communications

---

## Threats and Adversaries

**Threat:** Something that could cause harm or expose information.

**Adversary:** A person or organization that may attempt to access or identify you.

For example, an unsecured network connection is a threat; an entity monitoring that network is a potential adversary. Identifying both helps clarify what protections are actually relevant to your situation.

---

## Risk

```text
Risk ≈ Likelihood × Impact
```

A risk becomes more important to address when the event is both reasonably likely to occur and would cause meaningful harm if it did.

---

## Tails and Threat Modeling

Tails is a tool within a larger security strategy, not a complete strategy on its own.

```text
Threat Model
     ↓
Security Requirements
     ↓
Tools & Configuration
     ↓
User Behavior
     ↓
Remaining Risk
```

Choosing to use Tails should follow from your actual privacy and security requirements, rather than assuming it is the right fit for every situation.

---

## Simple Example

**Scenario:**
A student wants to reduce tracking while conducting privacy-related research on a shared computer.

```text
Asset:
Research activity

Concern:
Unnecessary tracking or local data exposure

Possible controls:
Tails + Tor + careful browsing practices

Remaining risk:
User mistakes, account identification, malicious websites, hardware risks
```

---

## Important Reminder

> [!WARNING]
> No tool eliminates every risk. Tails can provide useful privacy and security
> mechanisms, but the result still depends on the threat model, configuration,
> applications, hardware, and user behavior.

---

## Quick Knowledge Check

1. What is threat modeling?
2. What is an asset?
3. What is a threat?
4. Who is an adversary?
5. Why should you define your threat model before choosing a privacy tool?

---

##  Introduction Complete

You should now understand:

- What Tails is
- How Tails works at a high level
- Privacy vs anonymity
- Basic security concepts
- The importance of threat modeling

The next step is learning how to safely obtain, verify, install, and boot Tails.

---

## Navigation

[← Privacy vs Anonymity](./3-Privacy-vs-Anonymity.md)

[← Introduction](./0-README.md)

[Next Chapter → Installation](../02-Installation/0-README.md)