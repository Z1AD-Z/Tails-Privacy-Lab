<p align="center">
  <img src="../assets/banner.png" alt="Tails Privacy Lab Banner">
</p>

# 01 — Introduction

### Understanding Tails, Privacy, Anonymity & Threat Modeling

</div>

> Before installing Tails, it is important to understand what it is designed to do, how it works, and what its limitations are.

This chapter builds the conceptual foundation for the rest of **Tails-Privacy-Lab**. It does not cover installation — that begins in [`02-Installation/`](../02-Installation/0-README.md). Instead, it establishes the ideas that make the installation and daily use of Tails meaningful rather than mechanical: what Tails actually is, why it exists, and what it can and cannot protect you from.

---

##  Chapter Objective

This chapter provides the conceptual foundation for the rest of the repository. By the end of it, you should be able to answer each of the following questions in order:

```text
What is Tails?
       ↓
Why does it exist?
       ↓
How does it work?
       ↓
What does privacy mean?
       ↓
What does anonymity mean?
       ↓
What is my threat model?
       ↓
What are Tails' limitations?
```

Each question depends on the one before it. Skipping ahead to installation without this foundation tends to produce users who can run commands but cannot reason about what those commands actually protect against.

---

##  Learning Outcomes

By the end of this chapter, you should be able to:

- Define Tails OS in your own words
- Explain the concept of a Live OS
- Explain why Tails can run from removable media without installing to a computer's internal storage
- Describe, at a high level, the role Tor plays in Tails
- Explain the difference between privacy and anonymity
- Explain basic security concepts relevant to Tails
- Describe what a digital footprint is
- Create a simple threat model for your own use case
- Identify common misconceptions about what Tails does
- Explain why user behavior and OPSEC matter as much as the software itself
- Identify situations where Tails may not provide sufficient protection

---

##  Prerequisites

This chapter is written for beginners. Advanced Linux knowledge or prior cybersecurity experience is **not** required.

Helpful background includes:

- Basic computer knowledge
- Basic understanding of how operating systems work
- Basic understanding of files and folders
- Basic understanding of web browsers
- Basic networking knowledge (helpful, but not required)

If you are comfortable using a computer and a web browser, you are ready to continue.

---

## Chapter Roadmap

```text
┌─────────────────────────┐
│  What is Tails?         │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│  How Tails Works        │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│ Privacy vs Anonymity    │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│ Threat Modeling         │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│ Ready for Installation  │
└─────────────────────────┘
```

---

## Chapter Modules

| Module | Topic | What you will learn |
|---|---|---|
| 01 | What is Tails? | Purpose, architecture, and the Live OS concept |
| 02 | How Tails Works | Tails' applications, Tor, and network flow |
| 03 | Privacy vs Anonymity | Privacy, anonymity, security, and OPSEC |
| 04 | Threat Modeling | Assets, threats, adversaries, risks, and controls |

- [Start Module → What is Tails?](./1-What-is-Tails.md)
- [Continue → How Tails Works](./2-How-Tails-Works.md)
- [Continue → Privacy vs Anonymity](./3-Privacy-vs-Anonymity.md)
- [Continue → Threat Modeling](./4-Threat-Modeling.md)

---

## What is a Live Operating System?

> A Live Operating System is an operating system that can run directly from removable media, such as a USB drive, without requiring a traditional installation on the computer's internal storage.

```text
USB Drive
    │
    ▼
Boot Computer
    │
    ▼
Live Operating System
    │
    ▼
Temporary Session
```

This concept underlies most of what makes Tails useful for privacy-sensitive work: the computer's internal storage is not used as the primary operating environment, and by default the session does not persist once the computer is shut down. The technical details of how Tails implements this are covered in [`What-is-Tails.md`](./1-What-is-Tails.md) and [`How-Tails-Works.md`](./2-How-Tails-Works.md).

---

## Tails at a High Level

At a conceptual level, Tails is:

- A Linux-based operating system, based on Debian
- Designed around privacy and anonymity as primary goals, not add-on features
- Intended to be run as a Live OS rather than installed conventionally
- Distributed and run from removable media such as a USB drive
- Bundled with a curated set of privacy-oriented applications
- Designed to route supported network traffic through the Tor network

This is intentionally a summary, not a complete technical description. It is also important to be precise about what this does *not* mean: routing "supported network traffic" through Tor does not mean every possible form of traffic, every application, or every configuration is automatically anonymous. Application-level behavior, network conditions, and user actions all affect the actual protection achieved in practice. This distinction is developed further in [`How-Tails-Works.md`](./2-How-Tails-Works.md).

---

##  Privacy Fundamentals

Four related but distinct concepts recur throughout this repository. Confusing them is one of the most common sources of misplaced confidence in privacy tools.

### Privacy
Control over your personal information and what is exposed to others.

### Anonymity
Reducing the ability for an observer to associate a specific activity with a specific identity.

### Security
Protecting systems, information, and users from unauthorized access or compromise.

### OPSEC
Operational Security — managing your behavior and the information you reveal so that unnecessary exposure is minimized, regardless of what tools you are using.

| Concept | Core question |
|---|---|
| Privacy | Who can see my information? |
| Anonymity | Can this activity be linked to me? |
| Security | Can someone compromise or access it? |
| OPSEC | What am I revealing through my behavior? |

A tool can strengthen one of these while leaving the others unaddressed. Tails is designed to support all four, but none of them is guaranteed by the software alone. [`Privacy-vs-Anonymity.md`](./3-Privacy-vs-Anonymity.md) covers this distinction in depth.

---

## Threat Modeling: A First Look

No privacy tool is meaningful without understanding what you are actually trying to protect, and from whom. Threat modeling is the process of answering that question systematically.

```text
What am I protecting?
        ↓
Who might target it?
        ↓
What could go wrong?
        ↓
How could exposure happen?
        ↓
What controls can reduce the risk?
        ↓
What risks remain?
```

Some safe, illustrative examples of threat modeling in everyday use:

- Reducing tracking while using a shared or public computer
- Protecting sensitive personal research from casual observation
- Reducing unnecessary network exposure while communicating online
- Learning how privacy-preserving technologies work, for study or professional development

> This repository does not provide instructions for evading law enforcement, concealing criminal activity, or conducting unauthorized operations. Threat modeling here is taught as a defensive, analytical skill applicable to legitimate privacy and security needs.

A complete introduction to building your own threat model is provided in [`Threat-Modeling.md`](./4-Threat-Modeling.md).

---

## Important Misconception

> [!WARNING]
> Tails does not automatically make a person anonymous, invisible, or completely secure.
> Privacy depends on the technology, configuration, applications, accounts,
> personal behavior, hardware, and threat model.

This is one of the most important messages in this chapter. Tails provides strong defaults and a carefully designed environment, but the outcome for any individual user still depends on how the software is configured, which applications are used and how, what accounts or identities are linked to a session, the security of the underlying hardware, and the user's own behavior. No operating system removes the need to understand these factors.

---

##  What Tails Is Not

To use Tails responsibly, it is equally important to understand what it does not provide:

- A guarantee of anonymity
- A replacement for good security practices
- A replacement for strong authentication
- Protection against every form of malware
- Protection against social engineering
- A solution to every privacy problem
- A guarantee that a user cannot be identified under any circumstances

Understanding these limits now, before installation, is what allows the rest of this repository to be taught accurately rather than promotionally.

---

##  Continue Learning

Once you understand the concepts in this chapter, continue to `02-Installation/` to learn how to safely obtain, verify, install, and boot Tails from a USB drive.

[Next Chapter → Installation](../02-Installation/README.md)

[← Back to Tails Privacy Lab](../0-README.md)

---

##  Official Documentation

The official Tails website is the primary and authoritative reference for this repository:

**https://tails.net/**

> Tails is actively maintained, so readers should always consult the current official documentation for installation requirements and technical procedures. Details such as system requirements, supported versions, and step-by-step instructions can change between releases.

---

##  Responsible Use

This repository is intended for:

- Education
- Privacy research
- Cybersecurity learning
- Legitimate research
- Defensive security
- Academic projects
- Personal privacy

Users are responsible for complying with all applicable laws and policies in their jurisdiction. This repository does not endorse or support any illegal use of the tools and concepts it describes.

---

## Visual Assets

This chapter is structured to support future diagrams, stored under:

```text
assets/
└── diagrams/
```

Planned diagrams include:

- Live OS concept
- Tails architecture
- Tails → Tor → Internet
- Privacy vs anonymity
- Threat-model flow

<!-- TODO: Add Tails architecture diagram -->
<!-- TODO: Add Tails → Tor → Internet flow diagram -->
<!-- TODO: Add threat-model flow diagram -->

---

[← Back to Tails Privacy Lab](../README.md) · [Start Module → What is Tails?](./1-What-is-Tails.md)