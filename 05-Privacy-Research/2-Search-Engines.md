
# Search Engines and Online Privacy

## 1. Introduction

Search engines help users find information on the Internet by indexing websites and returning relevant results.

However, search activity can also reveal personal interests, concerns, habits, and browsing patterns.

Search queries may contain sensitive information, even when users do not realize it.

Understanding how search engines work and what information they collect is an important part of online privacy.

## 2. How Search Engines Work

Most search engines use three main processes:

### 2.1 Crawling

Automated programs, commonly called crawlers or bots, visit websites and discover their content.

They follow links between pages to find additional information.

### 2.2 Indexing

The search engine analyzes discovered pages and stores information about their content in an index.

This index helps the search engine retrieve relevant pages quickly.

### 2.3 Ranking

When a user enters a search query, the search engine evaluates its index and orders results according to relevance and other ranking factors.

### Simplified Search Process

```text
User Enters a Search Query
          |
          v
Search Engine Processes Query
          |
          v
Searches Its Index
          |
          v
Ranks Relevant Pages
          |
          v
Displays Search Results
```

## 3. What Information Can Search Engines Collect?

Depending on the service, its configuration, and the user's interactions, a search engine may collect or process information such as:

- Search queries.
- IP addresses.
- Browser and device information.
- Language preferences.
- Approximate location information.
- Cookies and other identifiers.
- Interaction with search results.
- Account information, if signed in.

The exact information collected and how long it is retained depend on the search provider's privacy policy and technical practices.

## 4. Privacy Risks of Search Engines

### 4.1 Search History

Search queries can reveal personal interests, health concerns, financial questions, professional activities, and other sensitive subjects.

When searches are associated with an identifiable account or other identifiers, they may contribute to a detailed profile.

### 4.2 IP Address Collection

When connecting directly to a search engine, the service can generally observe the public IP address from which the request reaches it.

This address may provide approximate geographic information.

When using Tor Browser, the search engine normally sees the IP address of the Tor exit relay rather than your original public IP address.

### 4.3 Cookies and Identifiers

Search engines may use cookies or other technologies to maintain preferences, manage sessions, measure usage, or personalize services.

These technologies can contribute to tracking when combined with other information.

### 4.4 Personalized Search Results

Some search services personalize results based on factors such as:

- Previous searches.
- Location information.
- Language preferences.
- Account activity.
- Other available signals.

Personalization can be useful, but it may also create a different search experience for each user.

## 5. Search Engines and Tor

Using Tor Browser changes how your connection reaches a search engine.

### Direct Connection

```text
Your Computer
      |
      v
Your Internet Connection
      |
      v
Search Engine
```

In a direct connection, the search engine can generally observe your public IP address.

### Connection Through Tor

```text
Your Computer
      |
      v
Tor Browser
      |
      v
Tor Entry Guard
      |
      v
Tor Middle Relay
      |
      v
Tor Exit Relay
      |
      v
Search Engine
```

When using Tor, the search engine normally sees the Tor exit relay's IP address instead of your original public IP address.

However, Tor does not prevent the search engine from receiving the search query itself.

If you sign into a personal account, your activity may still be associated with your identity.

## 6. Choosing a Search Engine

Different search engines have different approaches to privacy, data collection, and personalization.

Before choosing a search engine, consider:

- Whether it requires an account.
- What information it collects.
- Whether it stores search history.
- Whether it uses search personalization.
- Whether its privacy policy explains data retention.
- Whether it supports HTTPS.

Do not assume that a search engine is completely private simply because it advertises privacy-focused features.

Review its current privacy policy and settings.

## 7. Practical Search Recommendations

When researching information through Tor Browser:

1. Avoid signing into personal accounts when you want to keep research separate from your identity.
2. Avoid including personal information in search queries.
3. Use HTTPS websites whenever possible.
4. Be careful with suspicious search results.
5. Avoid downloading unknown files.
6. Do not assume that private browsing mode makes searches anonymous.
7. Review the privacy practices of the search engine you use.

### Example

Instead of searching:

```text
My full name + my home address + private question
```

Use a general query that does not include identifying information:

```text
General information about the topic
```

The goal is to obtain the information you need without unnecessarily revealing personal details.

## 8. Practical Exercise

### Exercise: Compare Direct and Tor-Based Searches

1. Open a browser outside Tails.
2. Visit a search engine.
3. Perform a general search without signing into an account.
4. Record the search engine's displayed results and any personalization you notice.
5. Start Tails and connect to Tor.
6. Open Tor Browser.
7. Visit the same search engine.
8. Repeat the same search.
9. Compare the results and observe any differences.

Consider the following questions:

- Were the results identical?
- Did the search engine request a CAPTCHA?
- Did the search engine display a different location or language?
- Did the experience change when using Tor?

Search results can vary for many reasons, including location, language, time, and ranking changes. Differences do not necessarily prove that one search was tracked or personalized.

## 9. Key Takeaways

- Search engines crawl, index, and rank web content.
- Search queries can reveal sensitive information.
- Search providers may process IP addresses, cookies, device information, and search activity.
- Tor helps hide your original IP address from destination search engines.
- Tor does not hide the search queries you submit from the search engine.
- Logging into personal accounts can link activity to your identity.
- Privacy depends on both the tools you use and the information you share.

## 10. Navigation

- [← Previous: Privacy Basics](./1-Privacy-Basics.md)
- [Next → Website Tracking](./3-Website-Tracking.md)
- [Back to Privacy Research](./0-README.md)
- [Back to Main README](../README.md)
