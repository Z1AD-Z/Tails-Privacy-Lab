# Safe Research Practices

Privacy tools are only one part of a safe research workflow. Good practices also depend on what information the researcher searches for, opens, downloads, stores, and shares.

---

## Before You Start

```text
[ ] Define the research objective
[ ] Decide what information is actually needed
[ ] Consider the privacy risks
[ ] Start Tails from the trusted USB
[ ] Establish the Tor connection
[ ] Use the included Tor Browser
```

Planning reduces unnecessary exposure.

---

## Minimize Information

> Collect and reveal only the information necessary for the research task.

- Avoid unnecessary personal information in search queries.
- Do not provide personal details to websites without a reason.
- Avoid unnecessary account logins.
- Download only files that are actually needed.

```text
Need information?
      ↓
What is necessary?
      ↓
Search only what is needed
      ↓
Minimize additional exposure
```

---

## Separate Identities

> Different identities or purposes should not be unnecessarily connected through accounts, usernames, personal information, or shared data.

```text
Personal Identity
       │
       ├── Personal Account
       │
       └── Personal Information


Research Activity
       │
       ├── Research Account (if legitimately required)
       │
       └── Research Information
```

The exact separation strategy depends on your threat model.

---

## Browse Carefully

```text
[ ] Use Tor Browser
[ ] Check website addresses
[ ] Prefer HTTPS
[ ] Avoid suspicious links
[ ] Avoid unnecessary browser customization
[ ] Do not install unnecessary extensions
[ ] Do not enter unnecessary personal information
```

HTTPS protects the connection between the browser and website but does not make the user anonymous.

---

## Treat Downloads as Untrusted

> Files obtained during research should be treated as potentially untrusted until their source and purpose are understood.

```text
Find File
   ↓
Verify Source
   ↓
Download Only If Necessary
   ↓
Treat as Untrusted
   ↓
Handle Carefully
```

Files can contain metadata or potentially harmful content, as covered in [Downloads & Metadata](./6-Downloads-and-Metadata.md).

---

## Evaluate Information

Privacy research also requires information verification.

**Source → Date → Context → Evidence**

- Check the original source.
- Check publication dates.
- Compare multiple sources.
- Distinguish fact from opinion.
- Avoid assuming search rankings indicate truth.

---

## Do Not Rely on One Privacy Tool

> [!WARNING]
> Tails and Tor provide important privacy protections, but no single tool
> can protect against every privacy, security, or operational mistake.

```text
Tool
 +
Configuration
 +
Browser
 +
Network
 +
User Behavior
 +
Threat Model
 ↓
Overall Privacy
```

---

## After Research

```text
Finish Research
      ↓
Save only necessary data
      ↓
Review downloaded files
      ↓
Close applications
      ↓
Safely eject external storage
      ↓
Shutdown Tails
```

Unnecessary persistent data should not be retained without a reason.

---

## Research Checklist

```text
### Before
[ ] Define objective
[ ] Consider threat model
[ ] Minimize information

### During
[ ] Use Tails + Tor Browser
[ ] Avoid unnecessary accounts
[ ] Verify sources
[ ] Treat downloads carefully
[ ] Avoid unnecessary information disclosure

### After
[ ] Review collected files
[ ] Remove unnecessary data
[ ] Safely eject external storage
[ ] Shutdown Tails
```

---

## Quick Knowledge Check

1. Why should research objectives be defined before browsing?
2. What does information minimization mean?
3. Why should downloaded files be treated as untrusted?
4. Why should sources be independently verified?
5. Why is user behavior important even when using Tails and Tor?

---

##  Chapter Complete

You should now understand:

- Basic privacy principles
- Search-engine privacy
- Website tracking
- Browser fingerprinting
- Cookies and sessions
- File metadata
- Safe privacy-conscious research practices

The next chapter will move from privacy concepts into practical Tails usage and workflows.

---

## Navigation

[← Downloads & Metadata](./6-Downloads-and-Metadata.md)

[← Privacy Research](./0-README.md)

[Next Chapter → Practical Workflows](../06-Practical-Workflows/0-README.md)