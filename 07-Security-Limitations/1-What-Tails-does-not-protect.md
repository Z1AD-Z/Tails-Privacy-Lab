# What Tails Does Not Protect

> Tails provides important privacy protections, but it cannot protect against every threat. Understanding its limitations is essential for using it correctly.

---

## Tails Is Not a Magic Shield

```text
Tails
  ↓
Provides specific protections
  ↓
Does NOT eliminate every risk
```

Tails is designed to address specific privacy and security risks, not every possible attack or mistake.

---

## Personal Information You Reveal

Tails cannot prevent a website from receiving information that the user voluntarily provides, such as a real name, email address, phone number, home address, personal account, or identifying documents.

```text
Tails + Tor
      ↓
Website
      ↓
User provides real identity
      ↓
Identity becomes known
```

---

## Personal Accounts

> Tor can protect the network path, but logging into an account can associate activity with that account.

This applies to email accounts, social media accounts, cloud services, and personal websites.

> [!WARNING]
> Using a personal account can directly identify the account holder,
> regardless of the network path used to access the service.

---

## Malicious or Compromised Websites

Tails does not make every website trustworthy. A website can still contain malicious content, attempt browser exploitation, request sensitive information, trick users into downloading files, or use tracking technologies.

---

## Malicious Files

> Tails does not make downloaded files automatically safe.

```text
Website
   ↓
Downloaded File
   ↓
Potentially Untrusted
   ↓
Tails does NOT guarantee safety
```

This includes malicious documents, suspicious archives, untrusted applications, and files containing sensitive metadata.

[Secure File Handling](../06-Practical-Workflows/Secure-File-Handling.md)

---

## Compromised Hardware

Tails cannot completely protect against a computer that is already compromised at a deeper level — malicious firmware, compromised hardware, hardware tampering, unsafe peripherals, and physical attacks are all outside its scope.

---

## Network and Traffic Analysis

```text
User
 ↓
Local Network
 ↓
Tor Network
 ↓
Website
```

Tails and Tor change how network traffic is routed, but they do not mean that no network-level observation is possible.

---

## User Behavior

```text
Strong Privacy Tool
        +
Poor User Decision
        ↓
Privacy Risk
```

```text
Tails + personal login
Tails + real identity
Tails + suspicious download
Tails + unnecessary information
```

User behavior remains a major part of the security model.

---

## Physical Access

Tails cannot protect against every situation where someone has physical access to the computer, the USB drive, hardware peripherals, saved information, or Persistent Storage.

---

## Availability and Reliability

Tails cannot guarantee internet availability, Tor availability, website availability, hardware compatibility, or application availability. Privacy tools still depend on the surrounding technical environment.

---

## Quick Comparison

| Threat / Situation | Does Tails Fully Protect You? |
|---|---|
| Direct IP exposure to websites | No direct guarantee, but Tor helps |
| Personal information voluntarily provided | ❌ No |
| Personal account login | ❌ No |
| Malicious website | ❌ No |
| Malicious downloaded file | ❌ No |
| Compromised hardware | ❌ No |
| Physical access | ❌ No |
| Every form of tracking | ❌ No |
| Every network-level threat | ❌ No |

---

##  Ask the Right Question

Don't ask:

> "Does Tails protect me?"

Ask:

> "What threat am I trying to protect against, and does Tails address it?"

```text
Threat
  ↓
Risk
  ↓
Tails Protection
  ↓
Remaining Risk
```

This is the foundation of threat modeling.

---

## Quick Checklist

```text
[ ] I know what Tails protects against
[ ] I know what Tails does not protect against
[ ] I understand that Tor does not hide information I voluntarily provide
[ ] I understand that downloaded files can be dangerous
[ ] I understand that hardware can introduce risks
[ ] I understand that user behavior affects privacy
[ ] I understand the importance of threat modeling
```

---

## Quick Knowledge Check

1. Can Tails prevent you from revealing your real name?
2. Does Tor make a personal account anonymous?
3. Does Tails automatically make downloaded files safe?
4. Can Tails protect against every hardware-level threat?
5. Why is user behavior part of the security model?

---

## Navigation

[← Security Limitations](./0-README.md)

[Next → Common Mistakes](./2-Common-Mistakes.md)