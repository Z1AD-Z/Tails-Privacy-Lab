# Anonymous Web Browsing

> A privacy-conscious web browsing workflow using Tails and Tor Browser.

---

## Objective

This workflow practices:

- Starting a Tails session
- Connecting to Tor
- Opening Tor Browser
- Browsing without unnecessary personal information
- Safely ending the session

---

## Before You Start

```text
[ ] Tails USB is ready
[ ] Tails boots successfully
[ ] You understand the difference between privacy and anonymity
[ ] No unnecessary personal accounts are required
[ ] You know what information you intend to research
```

---

## Workflow

```text
Boot Tails
    ↓
Connect to Tor
    ↓
Open Tor Browser
    ↓
Visit Website
    ↓
Research
    ↓
Avoid Unnecessary Information
    ↓
Close Browser
    ↓
Shutdown Tails
```

---

## Step 1 — Start Tails

Boot the computer from the Tails USB and wait for the Tails desktop to load.

[← Install and Boot Tails](../02-Installation/5-Boot-from-USB.md)

---

## Step 2 — Connect to Tor

Tails normally routes network traffic through Tor. Use the Tails connection interface and wait until the Tor connection is established.

[Connect to Tor](../03-First-Steps/2-Connect-to-Tor.md)

---

## Step 3 — Open Tor Browser

Tails includes Tor Browser for web browsing. Open Tor Browser and wait for it to become ready.

[Tor Browser](../03-First-Steps/3-Tor-Browser.md)

---

## Step 4 — Browse

```text
Research Question
       ↓
Search
       ↓
Open Relevant Sources
       ↓
Compare Information
       ↓
Avoid Unnecessary Personal Information
```

Recommended practices:

- Do not log into unnecessary personal accounts.
- Do not enter unnecessary identifying information.
- Verify important information using multiple sources.
- Be cautious with unfamiliar websites.
- Avoid unnecessary downloads.

---

## Step 5 — Understand the Privacy Model

```text
You
 ↓
Tails
 ↓
Tor Browser
 ↓
Tor Network
 ↓
Website
```

> The website generally sees a Tor connection rather than your direct network IP address. However, websites can still receive information that you voluntarily provide.

Logging into a personal account can associate the activity with that account.

---

## Step 6 — Finish the Session

```text
Research Complete
      ↓
Close Browser
      ↓
Review Any Downloaded Files
      ↓
Close Applications
      ↓
Shutdown Tails
```

[Shutdown](../03-First-Steps/Shutdown.md)

---

## Session Checklist

```text
[ ] Tails started successfully
[ ] Tor connection established
[ ] Tor Browser used
[ ] Personal information minimized
[ ] Sources verified
[ ] Unnecessary downloads avoided
[ ] Browser closed
[ ] Tails shutdown
```

---

## Important Reminder

> [!WARNING]
> Tails and Tor can provide important privacy protections, but this workflow
> does not guarantee complete anonymity. Your accounts, information you reveal,
> websites you visit, downloaded files, and behavior can still affect privacy.

---

## Quick Knowledge Check

1. Why does Tails use Tor for network connections?
2. What does a website generally see instead of your direct IP address?
3. Why can logging into a personal account affect anonymity?
4. Why should unnecessary downloads be avoided?
5. What should you do when the research session is finished?

---

## Navigation

[← Practical Workflows](./0-README.md)

[Next → Privacy Research Session](./Lab-01-Privacy-Research-Session.md)