
# Operational Security (OPSEC)

## 1. Introduction

Operational Security (OPSEC) is the practice of identifying, protecting, and managing information that could expose sensitive details about an individual, organization, or activity.

Using privacy tools such as Tails and Tor is only one part of maintaining good operational security.

User behavior, account usage, file handling, physical security, and information sharing also play important roles.

This chapter explains fundamental OPSEC principles and how they apply to privacy-conscious computing.

## 2. What Is OPSEC?

OPSEC is a systematic approach to protecting sensitive information.

It involves identifying what needs protection, understanding potential threats, and applying appropriate safeguards.

For example, a person conducting online research may want to protect:

- Their real identity.
- Their original IP address.
- Their browsing activity.
- Their personal documents.
- Their online accounts.
- Their location information.

OPSEC helps users understand how these elements could be exposed.

## 3. The Five Fundamental OPSEC Steps

### Step 1 — Identify Critical Information

Determine which information must be protected.

Examples:

- Personal identity.
- Login credentials.
- Private documents.
- Research activities.
- Location information.

Not all information has the same level of sensitivity.

### Step 2 — Identify Potential Threats

Consider who might want to obtain the information.

Potential threats include:

- Cybercriminals.
- Malicious websites.
- Advertisers and tracking services.
- Unauthorized individuals.
- Network observers.

The relevant threats depend on the user's situation and objectives.

### Step 3 — Identify Vulnerabilities

A vulnerability is a weakness that could allow information to be exposed.

Examples include:

- Reusing personal accounts.
- Downloading untrusted files.
- Weak passwords.
- Leaving a computer unattended.
- Saving sensitive information in inappropriate locations.
- Using outdated software.

### Step 4 — Assess Risks

Consider the likelihood and potential consequences of information exposure.

For example:

| Risk | Potential Consequence |
|---|---|
| Personal account usage | Research activity becomes identifiable |
| Untrusted downloads | Malware infection |
| Exposed document metadata | Disclosure of personal information |
| Unlocked Persistent Storage | Unauthorized access to retained files |
| Physical observation | Exposure of on-screen activity |

Risk assessment helps determine which protections should receive priority.

### Step 5 — Apply Countermeasures

Choose appropriate measures to reduce identified risks.

Examples:

- Use Tails and Tor Browser when appropriate.
- Avoid unnecessary personal account usage.
- Keep software updated.
- Verify downloaded files.
- Protect encryption passphrases.
- Secure physical access to the computer.
- Shut down Tails properly.

Countermeasures should be selected according to the threat model rather than applied blindly.

## 4. OPSEC and Tails

Tails provides several useful protections that support an OPSEC strategy.

| Tails Feature | OPSEC Benefit |
|---|---|
| Amnesic environment | Reduces locally retained temporary data |
| Tor network | Helps conceal the original IP address from destination websites |
| Tor Browser | Provides protections against several tracking techniques |
| Persistent Storage encryption | Protects retained data while locked |
| Secure default configuration | Reduces the need for manual security configuration |

These features support operational security but do not replace responsible user behavior.

## 5. Common OPSEC Mistakes

### 5.1 Reusing Personal Accounts

Using the same personal account during a privacy-sensitive session can reveal identity.

**Recommended practice:** Avoid linking research activity to personal accounts when identity protection is important.

### 5.2 Sharing Sensitive Information

Publishing personal information, screenshots, or documents can expose details that were not intended to be public.

**Recommended practice:** Review information before sharing it.

### 5.3 Ignoring Metadata

Documents and images may contain information that is not visible in their main content.

**Recommended practice:** Inspect metadata before distributing sensitive files.

### 5.4 Trusting Every Download

A file downloaded through Tor is not automatically safe.

**Recommended practice:** Verify the source and inspect files before opening them.

### 5.5 Leaving an Active Session Unattended

Someone with physical access may observe or interact with an unlocked session.

**Recommended practice:** Maintain physical control of the computer and shut down Tails when finished.

## 6. Building an OPSEC Routine

A simple routine can help reduce common mistakes.

### Before Starting

- Define the purpose of the session.
- Identify the information that needs protection.
- Consider potential threats.
- Start Tails from the USB drive.
- Connect to the Tor network.

### During the Session

- Use Tor Browser for ordinary web browsing.
- Avoid personal accounts when necessary.
- Do not share unnecessary personal information.
- Verify download sources.
- Handle sensitive files carefully.
- Protect physical access to the computer.

### After the Session

- Review downloaded files.
- Remove unnecessary temporary information.
- Check Persistent Storage.
- Close applications.
- Shut down Tails properly.

## 7. Practical OPSEC Exercise

### Scenario

You need to research a cybersecurity topic without unnecessarily associating your research activity with your personal identity.

### Task

1. Identify the information you want to protect.
2. List potential threats.
3. Identify possible vulnerabilities.
4. Select appropriate countermeasures.
5. Start Tails.
6. Connect to Tor.
7. Conduct research using public sources.
8. Avoid personal accounts and unnecessary information disclosure.
9. Review downloaded files.
10. Shut down Tails properly.

### Example Risk Assessment

| Asset | Threat | Vulnerability | Countermeasure |
|---|---|---|---|
| Original IP address | Destination website | Direct Internet connection | Use Tor |
| Personal identity | Website | Personal account usage | Avoid personal accounts |
| Private documents | Unauthorized access | Inappropriate storage | Use encrypted storage |
| Temporary activity | Local access | Unlocked active session | Shut down Tails |
| Downloaded files | Malware | Untrusted source | Verify and inspect files |

## 8. Key Takeaways

- OPSEC focuses on protecting sensitive information.
- Identify critical information before choosing security measures.
- Understand threats and vulnerabilities.
- Assess risks according to their potential impact.
- Apply countermeasures that match your threat model.
- Tails and Tor support OPSEC but cannot guarantee complete anonymity.
- Consistent user behavior is essential to maintaining privacy.

## 9. Conclusion

Operational Security is not a single tool or configuration.

It is an ongoing process that combines threat identification, risk assessment, technical protections, and responsible user behavior.

Tails provides a useful environment for privacy-conscious computing, but effective OPSEC requires users to understand its limitations and apply appropriate security practices.

## 10. Navigation

- [← Previous: Common Mistakes](./2-Common-Mistakes.md)
- [Back to Security Limitations](./0-README.md)
- [Back to Introduction: Threat Modeling](../01-Introduction/4-Threat-Modeling.md)
- [Back to Main README](../README.md)
