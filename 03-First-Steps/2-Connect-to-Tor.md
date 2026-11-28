
# Connect to the Tor Network

## 1. Introduction

Tails routes Internet connections through the **Tor network** by default.

Tor (The Onion Router) is a network designed to improve privacy by routing traffic through multiple relays operated by volunteers around the world.

When you start Tails and configure your network connection, Tails attempts to establish a connection to Tor.

Most applications in Tails that access the Internet are configured to use Tor. Connections that would bypass Tor are blocked by default.

## 2. Connect to the Internet

Before connecting to Tor, your computer needs access to the Internet.

You can connect using:

- An Ethernet cable.
- A Wi-Fi network.

### Connect Using Wi-Fi

1. Open the system menu in the top-right corner of the desktop.
2. Select the Wi-Fi option.
3. Choose an available wireless network.
4. Enter the Wi-Fi password if required.
5. Wait until the network connection is established.

If you use a network that requires you to accept terms or sign in through a web page, you may need to use the Unsafe Browser to access its captive portal.

See the troubleshooting section below for more information.

## 3. Connect to Tor

After establishing Internet connectivity, use the **Tor Connection** assistant to connect to Tor.

Depending on your Tails version and configuration, the assistant may offer automatic connection or additional configuration options.

### Automatic Connection

For most users, the recommended approach is to connect automatically.

1. Open the Tor Connection assistant if it is not already displayed.
2. Select the option to connect to Tor automatically.
3. Wait while Tails establishes the connection.
4. Once connected, you can use Tor Browser and other supported applications.

Tails uses the Tor network to route Internet traffic from applications that are configured to use it.

### Configure a Tor Bridge

In some network environments, direct connections to public Tor relays may be blocked or restricted.

A **Tor bridge** is a relay that is not publicly listed in the same way as ordinary Tor relays. Bridges can help users connect to Tor when direct access is restricted.

If automatic connection fails:

1. Open the Tor Connection assistant.
2. Select the option to configure a Tor bridge.
3. Follow the instructions displayed by Tails.
4. If necessary, configure a custom bridge.
5. Retry the connection.

A bridge can help bypass certain network restrictions, but it does not guarantee that Tor will work on every network.

## 4. Understanding the Connection Process

A normal Tor connection uses three relays:

| Relay | Purpose |
|---|---|
| Entry Guard | Receives your connection and knows your IP address, but not the final destination. |
| Middle Relay | Passes encrypted Tor traffic between the entry and exit relays. |
| Exit Relay | Sends traffic from the Tor network to the destination website. |

The relays do not normally know both your original IP address and your final destination.

### Simplified Connection Diagram

```text
Your Computer
      |
      v
Tails Operating System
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
Destination Website
```

This diagram represents the typical Tor circuit. The exact circuit and relay selection can change.

**Important:** Tor does not automatically encrypt traffic between the exit relay and the destination website. Use HTTPS whenever available to protect the contents of your connection.

## 5. Verify Your Tor Connection

After connecting to Tor:

1. Open Tor Browser.
2. Visit the official Tor check page:

   https://check.torproject.org/

3. Wait for the verification result.
4. Confirm that the page indicates that your browser is using Tor.

This check helps verify that Tor Browser is connected through Tor.

It does not prove that every application, device, or activity is anonymous.

## 6. Troubleshooting Connection Problems

If Tails cannot connect to Tor, consider the following possibilities.

### No Internet Connection

Possible causes:

- Wi-Fi is disabled.
- The Wi-Fi password is incorrect.
- The network adapter is not supported.
- The Ethernet cable is disconnected.
- The network requires authentication through a captive portal.

Possible solutions:

- Check your Wi-Fi or Ethernet connection.
- Try another network.
- Verify the Wi-Fi password.
- Use the Unsafe Browser to access a captive portal when necessary.

### Tor Connection Fails

Possible causes:

- The network blocks access to Tor.
- The network connection is unstable.
- A bridge is required.
- The system clock is incorrect.

Possible solutions:

- Check that your computer has Internet access.
- Restart the Tor connection process.
- Try configuring a Tor bridge.
- Check the system clock if Tor reports a clock-related problem.
- Restart Tails and try connecting again.

### Captive Portal Required

Some public Wi-Fi networks require users to sign in or accept terms before accessing the Internet.

In this situation:

1. Open the Unsafe Browser from the Applications menu.
2. Visit the captive portal page or a website that triggers the network's login page.
3. Complete the required authentication.
4. Close the Unsafe Browser.
5. Return to the Tor Connection assistant and retry the connection.

**Security warning:** The Unsafe Browser does not use Tor. Do not use it for ordinary browsing, personal accounts, or sensitive activities. Close it as soon as you finish authenticating to the network.

### Use a Tor Bridge

If your network restricts direct access to Tor, configure a bridge through the Tor Connection assistant.

For additional information, consult the official Tails documentation.

## 7. Security Recommendations

- Use Tor Browser for web browsing in Tails.
- Verify your connection using the official Tor check page.
- Use HTTPS websites whenever possible.
- Do not assume that Tor protects information you voluntarily disclose.
- Avoid opening the Unsafe Browser unless you need it for a captive portal.
- Close the Unsafe Browser immediately after completing network authentication.
- Do not confuse a successful Tor connection with complete anonymity.

## 8. Official Documentation

- [Tails: Connecting to the Tor Network](https://tails.net/doc/anonymous_internet/tor/)
- [Tor Project: How Tor Works](https://www.torproject.org/about/history/)
- [Tor Check](https://check.torproject.org/)

## 9. Navigation

- [← Previous: Welcome Screen](./1-Welcome-Screen.md)
- [Next → Tor Browser](./3-Tor-Browser.md)
- [Back to First Steps](./0-README.md)
- [Back to Main README](../README.md)
