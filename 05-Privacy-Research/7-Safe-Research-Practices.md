
# Safe Research Practices

## 1. Introduction

Privacy-conscious research requires more than using a privacy-focused operating system or browser.

Users must also understand how their actions, downloaded files, online accounts, and browsing habits can expose information.

Tails and Tor Browser provide useful privacy protections, but they cannot eliminate every risk.

This chapter presents practical recommendations for conducting safer online research.

## 2. Define Your Research Objective

Before starting a research session, identify what you need to investigate.

For example:

- Researching a technical topic.
- Reading public documentation.
- Comparing information from different sources.
- Downloading publicly available documents.
- Studying online privacy and security.

Having a clear objective helps avoid unnecessary browsing and reduces exposure to unrelated websites.

## 3. Use Trusted Sources

Not every website or download source is trustworthy.

Prefer:

- Official documentation.
- Recognized educational institutions.
- Reputable security organizations.
- Established technical communities.
- Official software repositories.

Be cautious with:

- Unknown download websites.
- Suspicious shortened links.
- Unexpected file attachments.
- Websites requesting unnecessary personal information.
- Pages displaying misleading download buttons.

When possible, verify downloaded files using trusted checksums or digital signatures.

## 4. Protect Your Identity

Your online behavior can reveal information about your identity, even when using privacy tools.

For privacy-conscious research:

- Avoid signing into personal accounts.
- Do not reuse personal usernames.
- Avoid sharing personal information.
- Do not disclose your location unnecessarily.
- Avoid linking research activity to personal social media accounts.
- Be careful when interacting with websites that request registration.

Remember that Tor can hide your original IP address from destination websites, but it does not make information you voluntarily provide anonymous.

## 5. Use Tor Browser Carefully

Tor Browser is an important component of Tails.

Follow these recommendations:

- Keep Tor Browser updated through Tails updates.
- Keep its default privacy configuration.
- Avoid installing unnecessary extensions.
- Do not download or open unexpected files.
- Avoid changing advanced settings without understanding the consequences.
- Use HTTPS whenever possible.
- Close Tor Browser when your research session is complete.

Do not assume that every website behaves identically when accessed through Tor.

Some websites may block Tor connections or request additional verification.

## 6. Handle Downloads Carefully

Downloaded files can contain sensitive metadata or malicious content.

Before opening a file:

1. Consider whether the source is trustworthy.
2. Check the file type.
3. Verify its integrity when possible.
4. Avoid opening suspicious documents.
5. Use appropriate applications.
6. Review metadata before sharing the file.

For additional information, see:

- [Downloads and Metadata](./6-Downloads-and-Metadata.md)

## 7. Manage Your Data

Tails is designed to provide an amnesic environment by default.

However, users must understand where their information is stored.

Good practices include:

- Save only necessary files.
- Use Persistent Storage when long-term retention is required.
- Keep sensitive information in appropriate encrypted storage.
- Avoid storing unnecessary personal documents.
- Remove temporary downloads when they are no longer needed.
- Shut down Tails when the session is complete.

Remember that files saved outside Tails, such as on an external storage device, are not automatically erased when Tails shuts down.

For more information:

- [Persistent Storage](../04-Persistent-Storage/0-README.md)
- [Encrypted Data](../04-Persistent-Storage/3-Encrypted-Data.md)

## 8. Understand Your Threat Model

Before choosing privacy measures, consider:

- What information are you trying to protect?
- Who might be interested in obtaining it?
- What resources or capabilities might they have?
- What could happen if the information is exposed?
- Which protections are appropriate for your situation?

For example, protecting browsing activity from a local network observer is different from protecting personal identity when voluntarily logging into an account.

There is no universal privacy configuration that protects against every threat.

For a deeper explanation:

- [Threat Modeling](../01-Introduction/4-Threat-Modeling.md)

## 9. Practical Research Checklist

Use this checklist before, during, and after a research session.

### Before Research

- [ ] Start Tails from the USB drive.
- [ ] Connect to the Tor network.
- [ ] Define the research objective.
- [ ] Identify trusted sources.
- [ ] Decide whether files need to be retained.

### During Research

- [ ] Use Tor Browser.
- [ ] Avoid personal accounts.
- [ ] Avoid sharing identifying information.
- [ ] Verify download sources.
- [ ] Handle files carefully.
- [ ] Keep the default browser privacy settings.

### After Research

- [ ] Close unnecessary browser tabs.
- [ ] Remove temporary downloads that are no longer needed.
- [ ] Store required files appropriately.
- [ ] Close applications.
- [ ] Shut down Tails properly.

## 10. Important Limitations

Even when following these practices:

- Tor does not guarantee complete anonymity.
- Websites can still identify users through information they voluntarily provide.
- Malicious files may still exploit software vulnerabilities.
- Network traffic can still reveal that Tor is being used.
- Persistent Storage retains information intentionally saved by the user.
- Actions performed outside Tails are not protected by Tails.

Privacy is a combination of technical protections and responsible user behavior.

## 11. Key Takeaways

- Define your research objective before browsing.
- Prefer trusted websites and official download sources.
- Avoid linking research activity to personal accounts.
- Keep Tor Browser's default privacy configuration.
- Inspect downloaded files and their metadata.
- Understand how Persistent Storage works.
- Shut down Tails when your session is complete.
- Choose privacy measures based on a realistic threat model.

## 12. Navigation

- [← Previous: Downloads and Metadata](./6-Downloads-and-Metadata.md)
- [Back to Privacy Research](./0-README.md)
- [Next Section → Practical Workflows](../06-Practical-Workflows/0-README.md)
- [Back to Main README](../README.md)
