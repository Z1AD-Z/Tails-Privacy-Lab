# Cookies and Sessions

Websites use cookies and session mechanisms to remember information about visitors, maintain logins, store preferences, and support web applications.

---

## What Is a Cookie?

> A cookie is a small piece of data that a website asks the browser to store and send back with later requests.

Common legitimate uses include:

- Maintaining login sessions
- Remembering preferences
- Shopping carts
- Analytics
- Tracking

---

## What Is a Web Session?

> A web session represents a period of interaction between a browser and a website or web application.

```text
Browser
   ↓
Visit Website
   ↓
Server creates/recognizes session
   ↓
Session identifier
   ↓
Further requests
   ↓
Website recognizes the session
```

Sessions allow websites to remember that multiple requests belong to the same interaction.

---

## Cookies vs Sessions

| Cookies | Sessions |
|---|---|
| Stored or managed by the browser | Represent an ongoing interaction |
| Can persist after closing a browser | Often expire when the session ends |
| Can contain identifiers | Usually associated with server-side state |
| Used for preferences, authentication, tracking, etc. | Used to maintain application state |

The exact implementation depends on the website.

---

## Why Cookies Matter for Privacy

Cookies can be used for:

- Tracking visits
- Remembering users
- Maintaining identifiers
- Personalization
- Advertising
- Account sessions

```text
Browser
   ↓
Cookie / Identifier
   ↓
Website
   ↓
Recognizes returning browser
```

Cookies are only one part of the broader tracking ecosystem.

---

## First-Party vs Third-Party Cookies

**First-Party Cookie** — Created by the website the user is directly visiting.

**Third-Party Cookie** — Associated with a different domain embedded in or interacting with the page.

Modern browsers have increasingly restricted third-party cookie behavior.

---

## Cookies in Tails and Tor Browser

Tor Browser includes privacy protections designed to reduce tracking and limit cross-site correlation.

```text
Tails
  ↓
Tor Browser
  ↓
Website
  ↓
Cookies / Sessions
```

> Privacy protections do not mean that websites cannot use cookies or sessions at all.

Websites still need sessions for legitimate functionality such as authentication.

---

## Personal Accounts

> [!WARNING]
> A cookie or session associated with a personal account can identify the
> account being used, even when the network connection is routed through Tor.

```text
Tor
 ↓
Website
 ↓
Login
 ↓
Personal Account
 ↓
Account identity is known
```

---

## Practical Privacy Habits

```text
[ ] Understand when a website requires cookies
[ ] Avoid unnecessary personal logins
[ ] Do not assume deleting cookies makes you anonymous
[ ] Use the Tor Browser included with Tails
[ ] Avoid unnecessary browser customization
[ ] Keep Tails updated
```

Manually modifying cookie settings can sometimes break websites and should not be treated as a complete privacy solution.

---

## Cookies vs Fingerprinting

| Cookies | Fingerprinting |
|---|---|
| Uses stored browser data | Uses browser characteristics |
| Can contain identifiers | Can distinguish configurations |
| Can be cleared | Can be more difficult to reset |
| Requires browser storage | Can work without traditional cookies |

Websites can potentially use multiple techniques together.

---

## Quick Knowledge Check

1. What is a cookie?
2. What is a web session?
3. What is the difference between first-party and third-party cookies?
4. Why can cookies affect privacy?
5. Can Tor prevent a website from knowing the identity of a personal account you log into?

---

## Navigation

[← Browser Fingerprinting](./4-Browser-Fingerprinting.md)

[Next → Downloads & Metadata](./6-Downloads-and-Metadata.md)