
# Privacy Basics

## 1. Introduction

Online privacy is the ability to control how personal information is collected, used, stored, and shared while using the Internet.

Every time you browse a website, use an application, or connect to an online service, information about your activity may be exposed.

Understanding these risks is an important first step toward protecting your digital privacy.

This chapter covers the fundamental concepts and practical habits that help reduce unnecessary exposure.

## 2. What Is Digital Privacy?

Digital privacy concerns the protection and control of information generated or shared through digital devices and online services.

Examples of personal information include:

- Full name.
- Email address.
- IP address.
- Location information.
- Browsing history.
- Search history.
- Online account activity.
- Device and browser information.

Not all information is equally sensitive. However, combining several pieces of seemingly harmless information can sometimes reveal details about an individual.

## 3. Privacy vs Anonymity

Privacy and anonymity are related, but they are not the same.

| Concept | Meaning |
|---|---|
| Privacy | Controlling who can access your information and activities. |
| Anonymity | Preventing activities from being linked to your real identity. |

For example:

- Using HTTPS helps protect the contents of communication from network observers.
- Using Tor can make it harder for websites to identify your original IP address.
- Logging into a personal account can still associate your activity with your identity.

Neither privacy nor anonymity is guaranteed by a single tool.

For a more detailed explanation, see:

[Privacy vs Anonymity](../01-Introduction/3-Privacy-vs-Anonymity.md)

## 4. Common Online Privacy Risks

### 4.1 IP Address Tracking

An IP address is a network identifier used to communicate over the Internet.

Websites and online services can usually observe the public IP address from which a connection reaches them.

An IP address may reveal approximate geographic information and can sometimes be associated with a particular Internet connection.

**Protection:** Tor routes supported traffic through its network, so the destination website normally sees the Tor exit relay's IP address instead of your original public IP address.

### 4.2 Cookies

Cookies are small pieces of data stored by a browser on behalf of websites.

They can be used for:

- Maintaining login sessions.
- Remembering preferences.
- Shopping cart functionality.
- Analytics.
- Advertising and tracking.

Some cookies are necessary for websites to function, while others can be used to track browsing activity.

### 4.3 Browser Fingerprinting

Browser fingerprinting uses technical characteristics of a browser and device to help distinguish one browser from another.

Possible characteristics include:

- Browser version.
- Operating system information.
- Screen dimensions.
- Available fonts.
- Language settings.
- Graphics capabilities.

Tor Browser includes protections designed to reduce browser fingerprinting by making users' configurations more similar.

### 4.4 Online Tracking

Websites and third-party services may use different technologies to monitor browsing behavior.

Examples include:

- Advertising trackers.
- Analytics scripts.
- Tracking pixels.
- Third-party cookies.
- Browser fingerprinting.

These techniques can sometimes be combined to build profiles of browsing activity.

### 4.5 Metadata Exposure

Metadata is information that describes a file or communication rather than its main content.

For example, an image may contain:

- Date and time information.
- Camera model.
- GPS coordinates.
- Software information.

Sharing a file without reviewing its metadata can unintentionally expose information.

## 5. How Tails Helps Protect Privacy

Tails combines several privacy-related technologies and security measures.

| Feature | Privacy Benefit |
|---|---|
| Tor Network | Makes it harder for destination websites to identify your original IP address. |
| Tor Browser | Includes anti-tracking and fingerprinting protections. |
| Amnesic Design | Reduces the information retained by the operating system after shutdown. |
| MAC Address Anonymization | Helps prevent local networks from identifying your device through its original MAC address. |
| Persistent Storage Encryption | Protects selected stored data while the storage is locked. |

These features address different types of risks.

They do not eliminate every privacy threat, especially those caused by user behavior, compromised hardware, or information voluntarily shared online.

## 6. Practical Privacy Habits

Technical tools are only part of online privacy.

Your behavior also matters.

Follow these recommendations:

### Protect Personal Information

- Avoid publishing unnecessary personal details.
- Think before sharing photos or documents.
- Review information before submitting online forms.
- Avoid linking anonymous activities to personal accounts.

### Use Secure Connections

- Prefer HTTPS websites.
- Avoid ignoring certificate warnings.
- Be careful when using public Wi-Fi networks.
- Do not enter sensitive information on suspicious websites.

### Reduce Tracking

- Avoid unnecessary browser extensions.
- Review cookie and privacy settings.
- Be careful with third-party websites.
- Avoid changing Tor Browser settings without understanding their effects.

### Handle Files Carefully

- Review file metadata before sharing documents.
- Be cautious when opening downloaded files.
- Avoid uploading sensitive documents to untrusted services.
- Use encrypted storage for sensitive information.

## 7. Practical Exercise

### Exercise: Identify Privacy Exposure

1. Start Tails.
2. Connect to the Tor network.
3. Open Tor Browser.
4. Visit a website that displays your public IP address.
5. Observe the IP address displayed.
6. Compare it with the public IP address normally shown when browsing without Tor.
7. Visit the official Tor check page:

   https://check.torproject.org/

8. Review whether the browser is connected through Tor.

The purpose of this exercise is to understand how Tor changes the network address visible to destination websites.

Do not treat this test as proof of complete anonymity.

## 8. Key Takeaways

- Digital privacy concerns the protection and control of personal information.
- IP addresses, cookies, browser fingerprints, and metadata can expose information.
- Tor helps reduce the exposure of your original IP address to destination websites.
- Tor Browser includes protections against tracking and fingerprinting.
- Tails reduces locally retained session data through its amnesic design.
- Good privacy practices depend on both technical tools and responsible behavior.

## 9. Navigation

- [← Previous: Persistent Storage](../04-Persistent-Storage/3-Encrypted-Data.md)
- [Next → Search Engines](./2-Search-Engines.md)
- [Back to Privacy Research](./0-README.md)
- [Back to Main README](../README.md)
