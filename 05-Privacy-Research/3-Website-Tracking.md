
# Website Tracking

## 1. Introduction

Website tracking refers to the techniques used by websites and third-party services to collect information about visitors and their online activities.

Tracking can be used for legitimate purposes, such as maintaining login sessions, improving website performance, and measuring traffic.

However, some tracking techniques can also be used to build user profiles, follow browsing behavior, and support targeted advertising.

Understanding these techniques helps users make better privacy decisions.

## 2. Why Do Websites Track Users?

Websites and online services may collect information for several reasons:

- Maintaining login sessions.
- Remembering user preferences.
- Measuring website traffic.
- Improving website functionality.
- Personalizing content.
- Displaying targeted advertisements.
- Detecting suspicious activity.

Not all tracking is malicious, but users should understand what information is collected and how it is used.

## 3. Common Website Tracking Techniques

### 3.1 Cookies

Cookies are small pieces of data stored by the browser for a website.

They can be used to:

- Maintain authentication sessions.
- Remember preferences.
- Store shopping cart information.
- Measure website activity.
- Support advertising and tracking.

Cookies can be classified into different categories.

| Cookie Type | Description |
|---|---|
| First-party cookies | Created by the website being visited. |
| Third-party cookies | Associated with another domain embedded in the visited website. |
| Session cookies | Usually expire when the browser session ends. |
| Persistent cookies | Remain stored until their expiration date or until they are deleted. |

The actual behavior of cookies depends on their configuration and browser policies.

### 3.2 Tracking Pixels

A tracking pixel is a small resource, often an image or script, embedded in a webpage or email.

When loaded, it can send information to the service hosting that resource.

Depending on the implementation, this may reveal:

- That a page or email was accessed.
- The time of access.
- Certain browser information.
- An associated identifier.

### 3.3 Browser Fingerprinting

Browser fingerprinting collects technical characteristics of a browser and device to help distinguish visitors.

Possible characteristics include:

- Browser version.
- Operating system.
- Screen resolution.
- Language settings.
- Installed fonts.
- Graphics capabilities.

Unlike traditional cookies, fingerprinting does not necessarily require storing an identifier on the user's device.

Tor Browser includes protections designed to reduce the uniqueness of its users' browser configurations.

### 3.4 IP Address Tracking

Websites can generally observe the public IP address from which a connection reaches their servers.

IP addresses may provide approximate geographic information and can sometimes be associated with a particular network or Internet connection.

When using Tor Browser, the destination website normally sees the IP address of the Tor exit relay rather than your original public IP address.

### 3.5 Third-Party Scripts

Websites often load resources from external services.

Examples include:

- Advertising networks.
- Analytics providers.
- Social media integrations.
- Embedded videos.
- External fonts and scripts.

These third-party services may receive information when their resources are loaded.

## 4. How Tracking Can Be Combined

A website may use several tracking techniques at the same time.

For example:

1. A visitor opens a webpage.
2. The website receives the connection's IP address.
3. The browser sends applicable cookies.
4. Third-party scripts load.
5. Tracking services collect additional browser information.
6. The collected information may be used for analytics or profiling.

### Simplified Tracking Diagram

```text
              Visitor
                 |
                 v
              Website
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Cookies   Analytics   Scripts
       |         |         |
       +---------+---------+
                 |
                 v
       Collected Information
                 |
                 v
       Analytics or User Profile
```

This is a simplified example. Actual tracking systems vary between websites and services.

## 5. How Tor Browser Helps

Tor Browser includes several privacy protections that can reduce certain forms of website tracking.

### 5.1 IP Address Protection

Tor routes supported browser traffic through multiple relays.

The destination website normally sees the Tor exit relay's IP address rather than your original public IP address.

### 5.2 Fingerprinting Resistance

Tor Browser attempts to make its users' browser configurations more similar.

This reduces the amount of distinguishing information that websites can collect through browser fingerprinting.

### 5.3 Cookie and Site Data Isolation

Tor Browser uses privacy protections designed to limit the ability of websites to correlate activity across different browsing contexts.

These protections help reduce cross-site tracking.

### 5.4 Built-in Privacy Protections

Tor Browser includes protections against several common tracking techniques.

However, these protections do not eliminate every form of tracking.

For example, logging into the same personal account can still identify you across websites.

## 6. Practical Ways to Reduce Tracking

Follow these recommendations:

- Use Tor Browser for privacy-conscious browsing.
- Avoid logging into personal accounts during anonymous research.
- Do not install unnecessary browser extensions.
- Avoid changing Tor Browser's default privacy configuration without understanding the consequences.
- Be careful with third-party websites and embedded content.
- Review cookie and site-permission settings when necessary.
- Avoid sharing personal information unnecessarily.
- Use HTTPS whenever possible.

## 7. Practical Exercise

### Exercise: Observe Website Tracking

1. Start Tails.
2. Connect to the Tor network.
3. Open Tor Browser.
4. Visit a website that uses cookies.
5. Open the browser's privacy or site-data settings.
6. Review the stored site information.
7. Visit another website that embeds third-party resources.
8. Observe whether the browser displays any tracking or security protections.

The objective is to understand how websites use browser storage and external resources.

Do not enter personal information or sign into personal accounts during this exercise.

## 8. Key Takeaways

- Websites use different technologies to track visitors.
- Cookies can maintain sessions, preferences, and identifiers.
- Tracking pixels and third-party scripts can collect browsing information.
- Browser fingerprinting uses technical characteristics to distinguish visitors.
- Tor helps hide your original IP address from destination websites.
- Tor Browser includes protections against several tracking techniques.
- User behavior can still reveal identity even when using privacy tools.

## 9. Navigation

- [← Previous: Search Engines](./2-Search-Engines.md)
- [Next → Browser Fingerprinting](./4-Browser-Fingerprinting.md)
- [Back to Privacy Research](./0-README.md)
- [Back to Main README](../README.md)
