<p align="center">
  <img src="assets/banner.png" alt="Tails Privacy Lab Banner" width="100%">
</p>

# Tails Privacy Lab

A hands-on learning repository focused on understanding, installing, configuring, and using [Tails](https://tails.net/) for privacy-conscious computing.

This project documents practical exercises and research on Tails, the Tor network, online privacy, data handling, and operational security. It is intended as a personal learning resource and a technical reference for students interested in Linux, networking, and cybersecurity.

## Project Overview

[Tails](https://tails.net/) is a portable operating system designed to help protect users against surveillance and censorship. It runs from a USB stick and routes Internet connections through the Tor network.

This repository explores the main concepts behind Tails and documents practical workflows for using it responsibly.

The material is organized into seven sections:

| Section | Description |
|---|---|
| 01 - Introduction | Tails architecture, privacy, anonymity, and threat modeling |
| 02 - Installation | Requirements, downloading, verification, USB installation, and booting |
| 03 - First Steps | Initial configuration, Tor connectivity, Tor Browser, and shutdown |
| 04 - Persistent Storage | Encrypted storage and data persistence |
| 05 - Privacy Research | Search engines, tracking, fingerprinting, cookies, and metadata |
| 06 - Practical Workflows | Hands-on exercises for browsing, research, and file handling |
| 07 - Security Limitations | Threats, common mistakes, and operational security |

## Learning Objectives

Through this project, I aim to develop a practical understanding of:

- Tails architecture and its privacy-focused design.
- The role of the Tor network in protecting network-level privacy.
- The differences between privacy, anonymity, and security.
- Downloading and verifying operating system images.
- Booting and working with a live Linux environment.
- Encrypted Persistent Storage and data retention.
- Browser tracking, cookies, and fingerprinting.
- File metadata and responsible file handling.
- Threat modeling and operational security principles.
- The limitations of privacy-focused tools.

## Repository Structure

```text
Tails-Privacy-Lab/
│
├── README.md
├── LICENSE
│
├── 01-Introduction/
│   ├── 0-README.md
│   ├── 1-What-is-Tails.md
│   ├── 2-How-Tails-works.md
│   ├── 3-Privacy-vs-Anonymity.md
│   └── 4-Threat-Modeling.md
│
├── 02-Installation/
│   ├── 0-README.md
│   ├── 1-Requirements.md
│   ├── 2-Download-Tails.md
│   ├── 3-Verify-Tails.md
│   ├── 4-Install-on-USB.md
│   └── 5-Boot-from-USB.md
│
├── 03-First-Steps/
│   ├── 0-README.md
│   ├── 1-Welcome-Screen.md
│   ├── 2-Connect-to-Tor.md
│   ├── 3-Tor-Browser.md
│   ├── 4-Files-and-Folders.md
│   └── 5-Shutdown.md
│
├── 04-Persistent-Storage/
│   ├── 0-README.md
│   ├── 1-What-is-Persistent-Storage.md
│   ├── 2-Create-Persistent-Storage.md
│   └── 3-Encrypted-Data.md
│
├── 05-Privacy-Research/
│   ├── 0-README.md
│   ├── 1-Privacy-Basics.md
│   ├── 2-Search-Engines.md
│   ├── 3-Website-Tracking.md
│   ├── 4-Browser-Fingerprinting.md
│   ├── 5-Cookies-and-Sessions.md
│   ├── 6-Downloads-and-Metadata.md
│   └── 7-Safe-Research-Practices.md
│
├── 06-Practical-Workflows/
│   ├── 0-README.md
│   ├── Lab-01-Anonymous-Web-Browsing.md
│   ├── Lab-02-Privacy-Research-Session.md
│   ├── Lab-03-Secure-File-Handling.md
│   ├── Lab-04-Temporary-Work-Session.md
│   └── Lab-05-Session-Cleanup.md
│
├── 07-Security-Limitations/
│   ├── 0-README.md
│   ├── 1-What-Tails-does-not-protect.md
│   ├── 2-Common-Mistakes.md
│   └── 3-Operational-Security.md
│
└── assets/
    ├── banner.png
    ├── boot-screen.png
    ├── tails-desktop.png
    └── tor-browser.png
```

## Practical Workflows

The practical section contains five documented workflows:

| Lab | Topic |
|---|---|
| Lab 01 | Privacy-conscious web browsing |
| Lab 02 | Privacy research session |
| Lab 03 | Secure file handling |
| Lab 04 | Temporary work session |
| Lab 05 | Session cleanup |

Each workflow focuses on practical decisions, responsible usage, and understanding the limitations of the tools involved.

## How to Use This Repository

The recommended learning path is:

1. Start with the introduction to understand Tails and its design.
2. Follow the installation section using the official Tails documentation.
3. Explore the desktop environment and establish a Tor connection.
4. Learn how Persistent Storage works and when to use it.
5. Study the privacy research topics.
6. Complete the practical workflows.
7. Review the security limitations and operational security principles.

The repository is designed to be followed progressively, but individual sections can also be used as standalone references.

## Important Security Notes

This repository is an educational resource, not an official Tails project or a guarantee of anonymity.

Keep the following principles in mind:

- Tails does not eliminate every privacy or security risk.
- Tor does not hide information that you voluntarily disclose.
- Logging into personal accounts can associate activity with your identity.
- Downloaded files must be treated as untrusted until appropriately assessed.
- Persistent Storage retains selected information between sessions.
- Deleting files does not guarantee complete forensic erasure.
- Hardware, software vulnerabilities, network conditions, and user behavior can affect security.

Always consult the official Tails documentation before performing installation, configuration, or security-sensitive operations.

## Official Resources

- [Tails Official Website](https://tails.net/)
- [Tails Installation Guide](https://tails.net/install/)
- [Tails Documentation](https://tails.net/doc/)
- [Tails Security Warnings](https://tails.net/doc/about/warnings/)
- [Tails Persistent Storage Documentation](https://tails.net/doc/persistent_storage/)
- [Tor Project](https://www.torproject.org/)
- [Tor Support](https://support.torproject.org/)

## Disclaimer

This repository is maintained for educational and research purposes.

It is an independent learning project and is not affiliated with, endorsed by, or maintained by the Tails project or the Tor Project.

The documentation does not replace official installation instructions, security advisories, or professional security guidance.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
