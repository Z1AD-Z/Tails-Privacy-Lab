# Search Engines

Search engines are useful research tools, but search queries and interactions with search services can reveal information about users and their interests.

---

## What Does a Search Engine See?

A search service may receive information associated with a search request, depending on the service, browser, network, and configuration.

```text
You
 ↓
Tor Browser
 ↓
Tor Network
 ↓
Search Engine
 ↓
Search Results
```

Tor can hide your direct network IP address from the destination, but it does not make the search request itself invisible to the search service.

---

## Search Queries Can Reveal Information

Searches can unintentionally reveal:

- Interests
- Locations
- Technical problems
- Personal circumstances
- Research topics
- Names or organizations

A collection of searches over time can potentially reveal more than any single query.

---

## Search Engine Privacy

| Approach | Main Privacy Consideration |
|---|---|
| Search engine with an account | Searches may be associated with the account |
| Search engine without an account | Fewer direct account associations, but other data may still be processed |
| Search through Tor Browser | Destination generally sees a Tor exit connection rather than the user's direct IP |
| Any search engine | Search queries themselves may contain identifying information |

No search engine can be assumed to provide perfect anonymity.

---

## Search Through Tor

```text
Normal Browsing

User
 ↓
ISP / Network
 ↓
Search Engine


Using Tor

User
 ↓
Tor Network
 ↓
Search Engine
```

Tor changes the network path and can reduce exposure of your direct IP address to the destination. It does not hide everything from every party involved.

---

## Personal Accounts

> [!WARNING]
> Logging into a personal account while researching can directly associate
> activity with that account, regardless of whether Tor is being used.

Anonymity and account identity are separate concepts; using Tor does not undo the association created by logging in.

---

## Search Privacy Practices

- Avoid unnecessary personal information in search queries.
- Do not log into personal accounts when anonymity is important.
- Review search results carefully before opening links.
- Be cautious with shortened or suspicious URLs.
- Avoid downloading unnecessary files.
- Use specific search terms rather than repeatedly searching for personal details.
- Remember that search results themselves can contain misleading or malicious content.

---

## Search Results Are Not Automatically Trustworthy

> Search engines organize and rank information; they do not guarantee that every result is accurate, safe, or trustworthy.

- Check multiple sources.
- Look at the original source.
- Check publication dates.
- Distinguish facts from opinions.
- Avoid suspicious downloads.

---

## Privacy Mental Model

```text
Search Query
     ↓
Search Service
     ↓
Processing / Ranking
     ↓
Search Results
     ↓
User Opens Website
     ↓
Additional Privacy Risks
```

Privacy considerations continue after the search result is displayed.

---

## Quick Checklist

```text
[ ] Understand what search engines can receive
[ ] Avoid unnecessary personal information
[ ] Understand the effect of Tor
[ ] Avoid personal accounts when appropriate
[ ] Evaluate search results critically
[ ] Treat downloads and links carefully
```

---

## Quick Knowledge Check

1. What information can a search query reveal?
2. What does Tor change when accessing a search engine?
3. Why can logging into an account affect anonymity?
4. Why should search results be independently evaluated?

---

## Navigation

[← Privacy Basics](./1-Privacy-Basics.md)

[Next → Website Tracking](./3-Website-Tracking.md)