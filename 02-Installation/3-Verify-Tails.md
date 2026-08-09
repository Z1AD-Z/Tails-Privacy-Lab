# Verify Tails

Verification helps confirm that the Tails files you downloaded are authentic and have not been modified.

---

## Why Verification Matters

```text
Download
   ↓
Verify
   ↓
Install
```

A successful download does **not** prove that a file is authentic. Without verification, you have no way to confirm the file wasn't modified, tampered with, or served from a compromised distribution point. This risk applies to any operating-system image, not only Tails, which is why verification is treated as a required step rather than an optional one.

---

## What Verification Checks

| Check | Purpose |
|---|---|
| Authenticity | Helps confirm the file came from Tails |
| Integrity | Helps detect unexpected modification |
| Trusted verification method | Reduces reliance on an untrusted download |

Verification significantly reduces risk, but it does not guarantee protection against every possible form of compromise.

---

## Official Tails Verification Method

Use the current verification procedure provided on the official Tails installation page:

**https://tails.net/install/**

Select your computer's operating system on that page and follow the built-in download-and-verify steps it provides. Verification procedures can change between releases, so always follow the current instructions on the official site rather than an older guide.

---

## Verification Workflow

```text
Tails Download
      ↓
Official Verification Method
      ↓
Verification Successful?
      │
   ┌──┴───┐
   │      │
  YES     NO
   │      │
   ↓      ↓
Install   STOP
to USB    Do not install
```

> If verification fails, do not continue with installation. Re-check the download and follow the current official Tails documentation.

---

## Important Warning

> [!WARNING]
> Do not install Tails if the official verification process reports that
> the download cannot be verified. Obtain a fresh copy and verify it again.

---

## Verification Checklist

```text
[ ] Tails was downloaded from the official source
[ ] The current official verification method was used
[ ] Verification completed successfully
[ ] The downloaded files were not modified manually
[ ] Ready to continue with USB installation
```

---

## Common Mistakes

- Skipping verification
- Using unofficial download sources
- Following outdated verification tutorials
- Ignoring a failed verification result
- Installing before verification

---

## Security Principle

> **Download → Verify → Install**

Verification is part of the installation process itself, not an optional extra step.

---

## Navigation

[← Download Tails](./2-Download-Tails.md)

[Next → Install on USB](./4-Install-on-USB.md)