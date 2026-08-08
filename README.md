<div align="center">

<!-- TODO: Add project banner to assets/banner.png -->
<!-- <img src="assets/banner.png" alt="Tails Privacy Lab banner" width="100%"> -->

# Tails Privacy Lab

**A practical, security-focused learning path for understanding, installing, and using Tails OS from a USB for privacy-oriented computing and research.**

[![License](https://img.shields.io/github/license/USERNAME/Tails-Privacy-Lab)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/USERNAME/Tails-Privacy-Lab)](https://github.com/USERNAME/Tails-Privacy-Lab/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/USERNAME/Tails-Privacy-Lab)](https://github.com/USERNAME/Tails-Privacy-Lab/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/USERNAME/Tails-Privacy-Lab)](https://github.com/USERNAME/Tails-Privacy-Lab/commits/main)
[![Educational Project](https://img.shields.io/badge/purpose-educational-blue)](#responsible-use)
[![Privacy](https://img.shields.io/badge/focus-privacy-informational)](#privacy-model)
[![Linux](https://img.shields.io/badge/platform-linux-lightgrey)](#what-is-tails)
[![Tor](https://img.shields.io/badge/network-tor-7d4698)](#tor--network-privacy)

[Official Tails Website](https://tails.net/) • [Official Installation Docs](https://tails.net/install/) • [Tor Project](https://www.torproject.org/)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [What is Tails?](#what-is-tails)
- [How Tails Works](#how-tails-works)
- [Learning Path](#learning-path)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Practical Labs](#practical-labs)
- [Privacy Concepts](#privacy-concepts)
- [Persistent Storage](#persistent-storage)
- [Tor & Network Privacy](#tor--network-privacy)
- [Security & Operational Security](#security--operational-security)
- [Limitations](#limitations)
- [Safety & Responsible Use](#safety--responsible-use)
- [Requirements](#requirements)
- [Official Resources](#official-resources)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**Tails Privacy Lab** is an educational, open-source repository for learning how to install, boot, understand, and use **Tails OS** — a live operating system built around privacy-preserving workflows — from a USB drive.

The project is aimed at beginners and intermediate IT/cybersecurity students who want a structured, honest, and technically grounded introduction to privacy-focused computing. It favors clear explanations over shortcuts, and accuracy over marketing claims.

```text
Computer
   │
   ├── USB
   │
   ▼
Tails OS
   │
   ├── Privacy tools
   ├── Tor
   ├── Secure applications
   └── Optional Persistent Storage
```

Tails is designed to run from removable media rather than being installed on a computer's internal storage, and its default workflows are built around Tor for network privacy. This repository does not replace or override the [official Tails website](https://tails.net/), which remains the primary and authoritative source for installation and usage instructions.

---

## Learning Objectives

By working through this repository, a learner should be able to:

- Explain what Tails OS is and how it differs from a traditional installed OS
- Explain the concept of a live operating system
- Understand the process of booting a computer from USB
- Understand the relationship between Tails and Tor
- Install Tails onto a USB drive
- Verify the authenticity of a Tails download
- Boot a computer using a Tails USB
- Navigate the Tails desktop environment
- Use Tor Browser appropriately and understand its defaults
- Understand what Persistent Storage is and how it works
- Understand the basics of threat modeling
- Understand browser tracking and fingerprinting concepts
- Understand metadata and digital footprints
- Perform privacy-oriented research in a structured way
- Recognize the practical limitations of Tails
- Apply basic operational security (OPSEC) principles
- Shut down a Tails session correctly

---

## Learning Path

The repository follows a progressive, level-based structure:

```text
LEVEL 01 — FOUNDATION
        ↓
LEVEL 02 — INSTALLATION
        ↓
LEVEL 03 — DAILY USE
        ↓
LEVEL 04 — PRIVACY
        ↓
LEVEL 05 — PRACTICAL LABS
        ↓
LEVEL 06 — OPSEC & LIMITATIONS
```

| Level | Focus |
|---|---|
| 01 — Foundation | Core concepts: live OS, USB boot, privacy vs. anonymity vs. security |
| 02 — Installation | Downloading, verifying, and installing Tails to USB |
| 03 — Daily Use | Booting, the desktop environment, network setup, shutdown |
| 04 — Privacy | Tor, tracking, fingerprinting, metadata, digital footprints |
| 05 — Practical Labs | Hands-on exercises reinforcing each concept |
| 06 — OPSEC & Limitations | Operational security habits and honest limitations of the tool |

---

## What is Tails?

**Tails** ("The Amnesic Incognito Live System") is a Linux-based, live operating system designed around privacy-preserving computing. Key characteristics include:

- **Linux foundation** — built on Debian, using free and open-source software
- **Live operating system** — runs directly from removable media (typically a USB drive) without a traditional installation on the computer's internal storage
- **USB-based operation** — the host computer boots from the USB instead of its normal internal OS
- **Privacy-oriented design** — applications and defaults are chosen to reduce tracking and data leakage
- **Tor integration** — internet connections are, by default, routed through the Tor network
- **Ephemeral sessions** — unless Persistent Storage is configured, a session's data is generally not written back to the host or the Tails USB after shutdown
- **Persistent Storage** — an optional, encrypted feature that allows selected data and settings to be retained across sessions

For authoritative and current details, always refer to the [official Tails documentation](https://tails.net/).

---

## How Tails Works

```text
                    ┌──────────────────┐
                    │     Computer     │
                    └────────┬─────────┘
                             │
                             │ USB Boot
                             ▼
                    ┌──────────────────┐
                    │     Tails OS     │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
          Tor Browser   Privacy Tools   Secure Apps
              │
              ▼
             Tor
              │
              ▼
          Internet
```

> This is a conceptual representation for learning purposes, not a complete network or system architecture diagram.

---

## Privacy Concepts

### Privacy ≠ Anonymity ≠ Security

| Concept | Meaning |
|---|---|
| **Privacy** | Control over personal information and who can access it |
| **Anonymity** | Reducing the ability to associate an activity with a specific identity |
| **Security** | Protection against unauthorized access, tampering, or attacks |
| **OPSEC** | Managing information and behavior over time to reduce exposure |

Understanding these distinctions matters because a tool that supports one of these properties does not automatically guarantee the others. Tails is designed to support privacy and anonymity-oriented workflows, but it does not make these outcomes automatic.

### Threat Modeling

> Before using a privacy tool, understand what you are trying to protect, from whom, and what could expose you.

```text
Asset
  ↓
Threat
  ↓
Adversary
  ↓
Attack Surface
  ↓
Controls
  ↓
Residual Risk
```

Safe, legitimate examples of applying this thinking include:

- Protecting personal browsing privacy on a shared or public computer
- Reducing exposure to third-party tracking
- Conducting privacy-conscious academic or journalistic research
- Protecting sensitive personal documents from casual access

This repository does not provide guidance for evading law enforcement or conducting illegal activity, and threat modeling here is framed strictly around lawful, defensive use cases.

---

## Installation

Tails installation procedures can change between releases, so this repository provides a high-level roadmap rather than exact commands. Always follow the **current official instructions**.

```text
1. Prepare USB
2. Download Tails
3. Verify the download
4. Install Tails
5. Configure BIOS/UEFI if necessary
6. Boot from USB
7. Start Tails
8. Connect to Tor
9. Verify basic functionality
```

Official installation documentation: **https://tails.net/install/**

### Supported Host Platforms

| Host | Purpose |
|---|---|
| Windows | Prepare a Tails USB |
| Linux | Prepare a Tails USB |
| macOS | Preparation supported depending on current Tails documentation |

> Refer to the current official Tails documentation, since supported platforms and procedures may change between releases.

### Verification

Verifying a downloaded OS image before use is a core security practice, not an optional step.

```text
Download
   ↓
Verify authenticity/integrity
   ↓
Install
   ↓
Boot
```

Official verification documentation: **https://tails.net/install/download/**

### First Boot

After a successful boot, a learner should become familiar with:

- The Welcome Screen
- Network configuration options
- Connecting to Tor
- The desktop environment and pre-installed applications
- The correct shutdown process
- Persistent Storage options, if configured

---

## Practical Labs

| Lab | Topic | Difficulty |
|---|---|---|
| 01 | Install Tails on USB | ⭐ |
| 02 | Boot Tails from USB | ⭐ |
| 03 | Explore the Tails desktop | ⭐ |
| 04 | Connect to Tor | ⭐⭐ |
| 05 | Use Tor Browser | ⭐⭐ |
| 06 | Create Persistent Storage | ⭐⭐ |
| 07 | Investigate browser tracking | ⭐⭐⭐ |
| 08 | Study metadata | ⭐⭐⭐ |
| 09 | Build a basic privacy threat model | ⭐⭐⭐ |
| 10 | Privacy-focused research workflow | ⭐⭐⭐ |
| 11 | OPSEC fundamentals | ⭐⭐⭐⭐ |
| 12 | Analyze Tails limitations | ⭐⭐⭐⭐ |

Each lab is designed to become a standalone Markdown document under `06-Labs/`.

---

## Persistent Storage

### Without Persistent Storage

```text
Start Tails
    ↓
Use session
    ↓
Shutdown
    ↓
Session data is generally not retained
```

### With Persistent Storage

```text
Start Tails
    ↓
Unlock encrypted storage
    ↓
Access selected persistent data
    ↓
Work
    ↓
Shutdown
```

Persistent Storage is encrypted and allows selected data and configuration to survive across sessions. It is not an all-or-nothing feature — what is persisted depends on what the user explicitly configures, and it introduces its own security considerations that should be understood before use.

---

## Tor & Network Privacy

```text
Application
     ↓
Tails
     ↓
Tor Network
     ↓
Internet
```

Tor routes network traffic through multiple relays, which is designed to reduce direct exposure of a user's network location to any single point in the connection path. However:

> Tor does not, by itself, make a user completely anonymous. Anonymity depends on correct configuration, application behavior, personal actions, and the specific threat model involved.

Topics covered in this section of the learning path:

- Tor basics and relay routing
- Tor Browser defaults and behavior
- Onion services
- Browser fingerprinting
- Tracking and cookies
- JavaScript considerations
- Network metadata

All examples in this repository are legal, defensive, and educational in nature.

---

## Security & Operational Security

> [!WARNING]
> Tails does not make a user automatically anonymous or secure.
> Your behavior, applications, accounts, files, hardware, and threat model
> still matter.

Factors that can undermine privacy and anonymity even when using Tails:

- User behavior that reveals identity (e.g., personal writing style, routines)
- Logging into personal accounts, which can associate a session with an identity
- Phishing
- Malware
- Social engineering
- Hardware compromise (outside Tails' normal protection model)
- Poor OPSEC habits
- Applications with different privacy characteristics from one another
- Metadata embedded in files
- Over-reliance on Tor as a complete security solution
- Security considerations introduced by using Persistent Storage

### Common Mistakes

```text
❌ Assuming Tails = complete anonymity
❌ Logging into personal accounts while expecting anonymity
❌ Ignoring download verification
❌ Installing unknown software
❌ Opening suspicious files
❌ Ignoring browser fingerprinting
❌ Sharing identifying information
❌ Ignoring the threat model
❌ Treating Tor as a complete security solution
```

---

## Limitations

Tails is a privacy tool, not a guarantee. It reduces certain categories of exposure but does not eliminate all risk, and it cannot compensate for weak OPSEC, compromised hardware, or careless use of accounts and applications. Learners are encouraged to treat every claim about privacy tools — including the claims in this repository — with a critical, evidence-based mindset, and to verify current behavior against [official Tails documentation](https://tails.net/).

---

## Learn, Don't Just Follow Commands

The goal of this repository is not to have learners blindly copy commands. Each topic is meant to be understood through a consistent cycle:

```text
WHAT
 ↓
WHY
 ↓
HOW
 ↓
LIMITATIONS
 ↓
PRACTICE
 ↓
VERIFY
```

---

## Safety & Responsible Use

This repository is intended for:

- Education
- Privacy research
- Cybersecurity learning
- Legitimate security testing
- Defensive research
- Personal privacy
- Academic work

It explicitly discourages and is **not** intended for:

- Unauthorized access to systems or accounts
- Credential theft
- Malware deployment
- Fraud
- Harassment
- Illegal surveillance
- Attacks against systems without authorization

---

## Requirements

### Hardware

- A USB flash drive with sufficient capacity according to the **current official Tails requirements**
- A computer capable of booting from USB
- An internet connection

### Recommended Knowledge

- Basic Linux knowledge
- Basic networking knowledge
- General understanding of how browsers work
- Basic cybersecurity concepts

> USB capacity and hardware requirements are intentionally not hardcoded here, since they can change between Tails releases. Always check the current official requirements.

---

## Repository Structure

```text
Tails-Privacy-Lab/
│
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
│
├── assets/
│   ├── banner.png
│   ├── screenshots/
│   └── diagrams/
│
├── 01-Introduction/
│   ├── README.md
│   ├── What-is-Tails.md
│   ├── How-Tails-Works.md
│   └── Privacy-vs-Anonymity.md
│
├── 02-Installation/
│   ├── README.md
│   ├── Requirements.md
│   ├── Download.md
│   ├── Verify.md
│   └── Install-to-USB.md
│
├── 03-First-Steps/
│   ├── README.md
│   ├── First-Boot.md
│   ├── Tor-Connection.md
│   └── Shutdown.md
│
├── 04-Persistent-Storage/
│   ├── README.md
│   ├── Concepts.md
│   └── Configuration.md
│
├── 05-Privacy-Research/
│   ├── README.md
│   ├── Tracking.md
│   ├── Fingerprinting.md
│   ├── Metadata.md
│   └── Digital-Footprints.md
│
├── 06-Labs/
│   ├── Lab-01-Install.md
│   ├── Lab-02-Boot.md
│   ├── Lab-03-Tor.md
│   ├── Lab-04-Persistent-Storage.md
│   ├── Lab-05-Privacy-Check.md
│   └── Lab-06-Safe-Research.md
│
└── 07-Security-Limitations/
    ├── README.md
    ├── Threat-Modeling.md
    ├── OPSEC.md
    ├── Common-Mistakes.md
    └── Limitations.md
```

Recommended assets layout:

```text
assets/
├── banner.png
├── tails-desktop.png
├── boot-screen.png
├── tor-browser.png
└── diagrams/
```

---

## Official Resources

Always prefer official, current sources over third-party blogs, especially for installation and security-relevant instructions.

- **Tails official website:** https://tails.net/
- **Tails documentation:** https://tails.net/doc/
- **Tails installation documentation:** https://tails.net/install/
- **Tails download verification:** https://tails.net/install/download/
- **Tor Project:** https://www.torproject.org/

---

## Contributing

Contributions are welcome.

You can contribute by:

- Fixing documentation errors
- Improving explanations
- Adding diagrams
- Creating educational labs
- Improving accessibility
- Updating outdated instructions
- Reporting incorrect information

Contributors are encouraged to verify any technical claim against the current [official Tails documentation](https://tails.net/) before submitting changes. See `CONTRIBUTING.md` for details.

---

## License

## License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

> This repository is an independent educational project and is not an official Tails project. Tails itself has its own licensing, which is not affected by this repository's license.

---

> [!NOTE]
> Tails Privacy Lab is an independent educational project.
> It is not affiliated with or endorsed by the Tails project.