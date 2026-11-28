
# Cookies and Sessions

## 1. Introduction

Cookies and sessions are commonly used technologies that allow websites to maintain information about visitors between requests.

They are essential for many website features, including authentication, shopping carts, and user preferences.

However, they can also be used for tracking and profiling.

Understanding how they work helps users manage browser privacy more effectively.

## 2. What Are Cookies?

A cookie is a small piece of data that a website asks the browser to store.

When the browser makes another request to the same website, it may send the applicable cookie back to the server.

Cookies can be used to:

- Maintain login sessions.
- Remember user preferences.
- Store shopping cart information.
- Support analytics.
- Identify returning visitors.

### Example

```text
User visits a website
        |
        v
Website sends a cookie
        |
        v
Browser stores the cookie
        |
        v
User visits the website again
        |
        v
Browser sends the applicable cookie
        |
        v
Website reads the cookie
```

## 3. Types of Cookies

### 3.1 Session Cookies

Session cookies generally do not have a persistent expiration date.

They are commonly removed when the browser session ends, depending on browser behavior and configuration.

They are often used for temporary website functionality.

### 3.2 Persistent Cookies

Persistent cookies have an expiration date or maximum lifetime.

They can remain stored after the browser is closed and reopened.

They are commonly used to remember preferences or recognize returning visitors.

### 3.3 First-Party Cookies

First-party cookies are associated with the website being visited.

For example, a website may use them to remember language preferences or maintain a login session.

### 3.4 Third-Party Cookies

Third-party cookies are associated with a domain different from the website currently being visited.

They have historically been used for cross-site advertising and tracking.

Modern browsers increasingly restrict third-party cookies, and their availability depends on browser policies and configuration.

## 4. What Is a Website Session?

A session represents a period of interaction between a user and a website.

For example, when a user logs into a website, the service may create a session to recognize authenticated requests.

Sessions can be implemented in different ways.

A common implementation works as follows:

1. The user submits login credentials.
2. The server verifies the credentials.
3. The server creates a session.
4. The browser receives a session identifier, often through a cookie.
5. The browser sends that identifier with applicable requests.
6. The server uses it to associate requests with the authenticated session.

### Simplified Session Diagram

```text
             User logs in
                  |
                  v
          Server verifies login
                  |
                  v
           Session is created
                  |
                  v
       Session identifier issued
                  |
                  v
          Browser stores it
                  |
                  v
        Subsequent requests
                  |
                  v
        Server identifies session
```

The session data itself is often stored on the server, while the browser holds an identifier that refers to it.

However, session implementations vary between websites.

## 5. Cookies vs Sessions

| Feature | Cookies | Sessions |
|---|---|---|
| Purpose | Store data in the browser | Maintain interaction state |
| Storage | Usually stored by the browser | Often managed on the server |
| Lifetime | Session-based or persistent | Controlled by application and server policies |
| Identification | May contain identifiers | May use a session identifier |
| Privacy risk | Can support tracking | Can associate activity with an account or session |

Cookies and sessions are related, but they are not the same thing.

A website can use cookies to maintain a session.

## 6. Privacy Risks

Cookies and sessions can create privacy and security risks when they are not managed properly.

### 6.1 Tracking

Tracking cookies can help services recognize returning browsers and associate browsing activity with identifiers.

### 6.2 Session Hijacking

If an attacker obtains a valid session identifier, they may be able to impersonate the user, depending on the application's security controls.

### 6.3 Shared Devices

Leaving an authenticated session active on a shared computer may allow another person to access the account.

### 6.4 Persistent Identifiers

Persistent cookies may remain available for longer periods and can be used to recognize returning visitors.

## 7. Managing Cookies and Sessions in Tor Browser

Tor Browser includes privacy protections that help limit cross-site tracking.

For better privacy:

- Avoid logging into personal accounts during anonymous research.
- Do not share browser profiles with other people.
- Close the browser when finishing a temporary session.
- Review cookie and site-data settings when necessary.
- Avoid installing unnecessary extensions.
- Keep Tor Browser's default privacy configuration.

Closing Tor Browser in Tails also helps end the temporary browsing environment.

However, do not assume that closing a browser always invalidates every server-side session. Some websites maintain sessions until they expire or are explicitly revoked.

## 8. Practical Exercise

### Exercise: Observe Cookie and Session Behavior

1. Start Tails.
2. Connect to the Tor network.
3. Open Tor Browser.
4. Visit a website that uses cookies.
5. Open the browser's privacy or site-data settings.
6. Review the information stored for that website.
7. If appropriate, remove the website's stored data.
8. Reload the website and observe the changes.

Do not use a personal account or enter sensitive information during this exercise.

The objective is to understand how browser storage affects website behavior.

## 9. Key Takeaways

- Cookies store information in the browser.
- Sessions maintain interaction state between a user and a website.
- Session cookies and persistent cookies have different lifetimes.
- First-party and third-party cookies have different relationships with the visited website.
- Cookies can be used for both legitimate functionality and tracking.
- Session identifiers must be protected against theft.
- Closing Tor Browser helps end the local browsing session, but does not guarantee that every server-side session is invalidated.

## 10. Navigation

- [← Previous: Browser Fingerprinting](./4-Browser-Fingerprinting.md)
- [Next → Downloads and Metadata](./6-Downloads-and-Metadata.md)
- [Back to Privacy Research](./0-README.md)
- [Back to Main README](../README.md)
