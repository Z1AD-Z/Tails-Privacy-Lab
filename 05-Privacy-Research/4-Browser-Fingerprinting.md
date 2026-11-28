
# Browser Fingerprinting

## 1. Introduction

Browser fingerprinting is a tracking technique that uses information about a browser and its device to help distinguish one visitor from another.

Unlike traditional cookies, fingerprinting does not necessarily require storing an identifier on the device.

Websites can collect technical characteristics exposed by the browser and combine them to create a browser fingerprint.

Understanding this technique is important when studying online privacy and anonymity.

## 2. How Browser Fingerprinting Works

When a user visits a website, the browser communicates certain technical information to display the requested content correctly.

Depending on the browser and website, this information may include:

- Browser type and version.
- Operating system.
- Screen resolution.
- Language preferences.
- Time zone.
- Installed fonts.
- Graphics capabilities.
- Hardware-related information exposed by the browser.

A website can combine several of these characteristics to create a fingerprint.

### Simplified Process

```text
             User visits a website
                      |
                      v
              Browser information
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Browser     Screen       Language
       details    resolution    settings
          |           |           |
          +-----------+-----------+
                      |
                      v
             Combined characteristics
                      |
                      v
               Browser fingerprint
                      |
                      v
          Possible visitor recognition
```

This is a simplified representation. The actual techniques and collected characteristics vary between websites.

## 3. Why Is Fingerprinting a Privacy Risk?

Browser fingerprinting can help websites distinguish visitors, even when traditional tracking methods are restricted.

For example:

1. A visitor opens a website.
2. The website collects available browser characteristics.
3. These characteristics are combined into a fingerprint.
4. The fingerprint may be compared with previously observed fingerprints.
5. The website may recognize a returning browser or distinguish it from other visitors.

Fingerprinting does not automatically reveal a person's real-world identity.

However, it can contribute to tracking and profiling, especially when combined with account information, cookies, or other identifiers.

## 4. Common Fingerprinting Techniques

### 4.1 User-Agent Information

The User-Agent historically provides information about the browser, its version, and the operating system.

Websites can use this information as one characteristic of a browser fingerprint.

Modern browsers may reduce or standardize some User-Agent information.

### 4.2 Screen Resolution

A website can access information about the browser's screen dimensions.

Unusual combinations of screen dimensions and other characteristics may help distinguish a visitor.

### 4.3 Canvas Fingerprinting

Canvas fingerprinting uses the browser's graphics-rendering capabilities.

A website draws specific content using the HTML Canvas API and analyzes the resulting output.

Differences in operating systems, graphics hardware, drivers, and rendering implementations can produce different results.

### 4.4 WebGL Fingerprinting

WebGL allows websites to access graphics-rendering capabilities through the browser.

Some characteristics of the graphics environment may contribute to identifying a browser configuration.

### 4.5 Font Enumeration

Differences in available fonts can contribute to a browser fingerprint.

The fonts installed on a system may vary depending on its operating system, software, and configuration.

## 5. How Tor Browser Reduces Fingerprinting

Tor Browser includes protections designed to reduce the uniqueness of its users' browser configurations.

Its approach includes:

- Standardizing or limiting certain browser information.
- Reducing access to some potentially identifying characteristics.
- Applying protections to graphics-related APIs.
- Encouraging a more consistent browser configuration across users.

The objective is to make individual users harder to distinguish based on their browser characteristics.

### Important: Avoid Unnecessary Customization

Installing additional extensions, modifying advanced settings, or changing browser characteristics may make your configuration more distinctive.

For privacy-conscious browsing, keep Tor Browser's default configuration unless a specific requirement justifies a change.

## 6. Fingerprinting and Cookies: What Is the Difference?

| Feature | Cookies | Browser Fingerprinting |
|---|---|---|
| Storage | Stored by the browser | Does not necessarily require local storage |
| Identification | Can use stored identifiers | Uses browser and device characteristics |
| User control | Can be managed or deleted | More difficult to manage directly |
| Tracking method | Reads stored data | Collects and combines technical information |

Both techniques can be used together.

Deleting cookies does not necessarily prevent fingerprinting.

## 7. Practical Exercise

### Exercise: Explore Browser Fingerprinting

1. Start Tails.
2. Connect to the Tor network.
3. Open Tor Browser.
4. Visit a browser fingerprint testing website.
5. Review the information the website reports about your browser.
6. Identify which characteristics are visible.
7. Read the website's explanation of its fingerprinting results.

You can use the following resource:

- [Cover Your Tracks – Electronic Frontier Foundation](https://coveryourtracks.eff.org/)

The purpose of this exercise is to understand what browser fingerprinting tests measure.

**Important:** A fingerprinting test is not proof of complete anonymity or a guarantee that a browser cannot be tracked.

Do not change Tor Browser's configuration simply to obtain a different test result.

## 8. Key Takeaways

- Browser fingerprinting combines technical characteristics to distinguish browsers.
- It does not necessarily depend on cookies or local storage.
- Canvas, WebGL, screen information, and fonts can contribute to fingerprinting.
- Fingerprinting can support tracking even when cookies are restricted.
- Tor Browser includes protections designed to reduce browser uniqueness.
- Unnecessary customization may make a browser configuration more distinctive.
- No browser can guarantee complete protection against every tracking technique.

## 9. Navigation

- [← Previous: Website Tracking](./3-Website-Tracking.md)
- [Next → Cookies and Sessions](./5-Cookies-and-Sessions.md)
- [Back to Privacy Research](./0-README.md)
- [Back to Main README](../README.md)
