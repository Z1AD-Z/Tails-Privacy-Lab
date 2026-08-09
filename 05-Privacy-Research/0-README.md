# Prompt — `05-Privacy-Research/README.md`

Create a **short, professional, beginner-friendly Markdown chapter README** for:

```text
05-Privacy-Research/README.md
```

This is **Chapter 05 — Privacy Research** of the `Tails-Privacy-Lab` GitHub repository.

The learner has already completed:

* Introduction to Tails
* Installation
* First Steps
* Tor Browser
* Persistent Storage fundamentals

The purpose of this chapter is to teach the learner **how to conduct privacy-conscious research and browsing while using Tails**.

The chapter should focus on understanding privacy risks such as tracking, cookies, browser fingerprinting, metadata, and information leakage.

Do not present Tails or Tor as guaranteeing complete anonymity.

---

## 1. Title

```markdown
# 05 — Privacy Research
```

Subtitle:

> Learn how to research and browse the web while understanding common privacy risks and information leaks.

---

## 2. Chapter Objective

Explain that privacy-focused research is not only about using Tails or Tor.

Use:

```text
Privacy Tool
     +
Browser
     +
Network
     +
User Behavior
     +
Information Handling
     ↓
Overall Privacy
```

Explain that privacy depends on the complete workflow, not a single tool.

---

## 3. Chapter Modules

Create a table:

| Module | Topic                   | Purpose                                     |
| ------ | ----------------------- | ------------------------------------------- |
| 01     | Privacy Basics          | Understand common online privacy risks      |
| 02     | Search Engines          | Research without unnecessary exposure       |
| 03     | Website Tracking        | Understand how websites track visitors      |
| 04     | Browser Fingerprinting  | Understand browser/device identification    |
| 05     | Cookies & Sessions      | Understand cookies and login sessions       |
| 06     | Downloads & Metadata    | Understand information contained in files   |
| 07     | Safe Research Practices | Build a privacy-conscious research workflow |

Use relative links:

```markdown
[Privacy Basics →](./Privacy-Basics.md)

[Search Engines →](./Search-Engines.md)

[Website Tracking →](./Website-Tracking.md)

[Browser Fingerprinting →](./Browser-Fingerprinting.md)

[Cookies & Sessions →](./Cookies-and-Sessions.md)

[Downloads & Metadata →](./Downloads-and-Metadata.md)

[Safe Research Practices →](./Safe-Research-Practices.md)
```

---

## 4. Privacy Research Workflow

Create a simple diagram:

```text
┌──────────────────────┐
│ Define Research Goal│
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Start Tails          │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Connect to Tor       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Research with Care   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Evaluate Information │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Handle Data Carefully│
└──────────────────────┘
```

---

## 5. What You Will Learn

Create a concise list:

By the end of this chapter, the learner should understand:

* How websites can track visitors
* What cookies and sessions are
* What browser fingerprinting means
* Why search behavior can reveal information
* How downloaded files can contain metadata
* How personal information can unintentionally identify a user
* How to reduce unnecessary information exposure

---

## 6. Privacy vs Anonymity Reminder

Add:

```markdown
> [!WARNING]
> Privacy and anonymity are not the same thing. Tails and Tor can provide
> important privacy protections, but they cannot prevent you from identifying
> yourself through accounts, information you voluntarily reveal, or unsafe
> behavior.
```

Link back to:

```markdown
[Privacy vs Anonymity](../01-Introduction/3-Privacy-vs-Anonymity.md)
```

---

## 7. Research Principles

Add a short list:

### Minimize

Share as little unnecessary information as possible.

### Separate

Avoid unnecessarily connecting different identities, accounts, or activities.

### Verify

Evaluate information before trusting or sharing it.

### Understand

Know what information websites, files, and applications can expose.

### Think Before You Click

Treat links, downloads, and websites as potentially untrusted.

---

## 8. Legal & Ethical Use

Add a concise statement:

> Privacy-focused research should be used for legitimate purposes such as education, journalism, academic research, security research, and protecting personal privacy.

Do not include offensive-security or illegal-use examples.

---

## 9. Chapter Checklist

Create:

```text
[ ] Understand basic web tracking
[ ] Understand cookies and sessions
[ ] Understand browser fingerprinting
[ ] Understand search privacy
[ ] Understand file metadata
[ ] Understand information leakage
[ ] Apply safer research practices
```

---

## 10. Official Documentation

Add:

```markdown
##  Official Documentation
```

Link to:

https://tails.net/

Explain that Tails documentation should be used as the source of truth for Tails-specific privacy and browser behavior.

---

## 11. Navigation

Finish with:

```markdown
[← Persistent Storage](../04-Persistent-Storage/0-README.md)

[Next → Privacy Basics](./1-Privacy-Basics.md)
```

## Style Requirements

* 300–450 words maximum
* Professional GitHub documentation
* Beginner-friendly
* Practical
* Concise
* Use tables and diagrams
* Focus on defensive/privacy education
* No advanced OSINT techniques
* No offensive-security instructions
* No illegal-use scenarios
* No exaggerated anonymity claims
* Clearly distinguish privacy from anonymity
* Do not claim that Tails prevents all tracking
* Use current official Tails documentation as the source of truth

Return only the final Markdown content, ready to save as:

```text
05-Privacy-Research/0-README.md
```
