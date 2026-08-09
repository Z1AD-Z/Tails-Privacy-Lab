# Operational Security

> Understanding how behavior, procedures, and consistency affect privacy.

> Operational Security (OPSEC) is the practice of identifying sensitive information, understanding how it could be exposed, and reducing unnecessary risks through consistent procedures.

OPSEC is not a tool. It is a way of thinking and working.

---

## OPSEC Is More Than Technology

```text
Technology
     +
Configuration
     +
User Behavior
     +
Procedures
     +
Threat Model
     ↓
Security Outcome
```

Tails can provide privacy protections, but those protections are only one part of the overall security model.

---

## Know What You Are Protecting

```text
What am I protecting?
        ↓
Who could access it?
        ↓
What happens if it is exposed?
```

This might include identity, personal information, research data, documents, credentials, or communication metadata.

---

## Consistency Matters

> A privacy practice is more useful when it is applied consistently.

```text
Normal Behavior
      +
Privacy Workflow
      +
Consistent Procedures
      ↓
Reduced Risk
```

- Use the same careful approach to file handling.
- Review information before sharing it.
- Avoid unnecessary personal accounts.
- Follow the same shutdown and cleanup procedure.
- Regularly review what is stored.

---

## Separate Identities and Contexts

> Different activities can reveal different types of information. Mixing identities, accounts, or contexts can make privacy harder to maintain.

```text
Context A
   ↓
Different information
   ↓
Context B
```

---

## Minimize Information

> If information is not necessary for the task, consider not collecting, storing, or sharing it.

```text
Need it?
  ↓
 ┌───┴───┐
Yes      No
 ↓        ↓
Use      Avoid
```

- Do not provide unnecessary personal details.
- Do not download unnecessary files.
- Do not store unnecessary research data.
- Do not keep unnecessary accounts logged in.

---

## Think Before You Act

```text
LOGIN
DOWNLOAD
UPLOAD
SHARE
SAVE
     ↓
STOP
     ↓
THINK
     ↓
ACT
```

```text
What information am I revealing?
Who receives it?
Do I actually need to do this?
What could happen if it becomes public?
```

---

## OPSEC and Threat Modeling

```text
Threat Model
     ↓
Identify Sensitive Information
     ↓
Identify Possible Exposure
     ↓
Choose Appropriate Controls
     ↓
Review Remaining Risk
```

[Threat Modeling](../01-Introduction/Threat-Modeling.md)

---

## Common OPSEC Failures

| Mistake | Risk |
|---|---|
| Mixing personal and privacy-sensitive activities | Contexts may become associated |
| Revealing unnecessary information | Identity or activity may become easier to associate |
| Keeping unnecessary files | More information remains available |
| Changing procedures constantly | Mistakes become easier |
| Ignoring the threat model | Wrong protections may be chosen |
| Assuming Tails solves everything | Important risks may be overlooked |

---

## OPSEC Checklist

```text
### Before

[ ] What am I protecting?
[ ] Who could access it?
[ ] What information is necessary?

### During

[ ] Am I revealing unnecessary information?
[ ] Am I mixing identities or contexts?
[ ] Am I downloading or storing unnecessary data?

### After

[ ] Did I keep only necessary information?
[ ] Did I follow the cleanup procedure?
[ ] Did anything unexpected happen?
[ ] Should I change my workflow next time?
```

---

## Important Reminder

> [!WARNING]
> OPSEC is not a guarantee of anonymity or security. Poor decisions,
> compromised systems, vulnerable applications, physical access, and
> information voluntarily disclosed can still create risks.

---

##  The OPSEC Mindset

Don't ask:

> "What tool makes me anonymous?"

Ask:

> "What information could be exposed, and what can I reasonably do to reduce that risk?"

```text
Understand
    ↓
Minimize
    ↓
Separate
    ↓
Verify
    ↓
Review
```

---

## Quick Knowledge Check

1. What does OPSEC mean?
2. Why is user behavior part of OPSEC?
3. Why is information minimization important?
4. How does threat modeling influence OPSEC decisions?
5. Why does using Tails alone not guarantee anonymity?

---

## Navigation

[← Common Mistakes](./2-Common-Mistakes.md)

[← Security Limitations](./1-What-Tails-does-not-protect.md)

[Next → Threat Scenarios](./0-README.md)