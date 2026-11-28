
# Lab 01 — Privacy-Conscious Web Browsing

## 1. Lab Overview

This practical lab introduces privacy-conscious web browsing using Tails and Tor Browser.

You will start a Tails session, connect to the Tor network, visit websites, and observe how Tor changes the network information visible to destination websites.

### Objectives

By completing this lab, you should be able to:

- Start Tails from a USB drive.
- Connect to the Tor network.
- Use Tor Browser for web research.
- Understand the difference between a direct connection and a Tor connection.
- Identify basic privacy limitations.
- Shut down Tails properly.

### Requirements

- A USB drive containing Tails.
- A computer capable of booting from USB.
- An available Internet connection.
- Access to the official Tails documentation.

## 2. Start Tails

1. Insert the Tails USB drive.
2. Restart the computer.
3. Open the boot menu.
4. Select the USB drive.
5. Wait for Tails to start.
6. Complete the Welcome Screen configuration.

For detailed instructions:

- [Boot from USB](../02-Installation/5-Boot-from-USB.md)
- [Welcome Screen](../03-First-Steps/1-Welcome-Screen.md)

## 3. Connect to the Tor Network

After Tails starts:

1. Follow the connection instructions displayed by Tails.
2. Connect to the Tor network.
3. Wait for the connection to be established.
4. Open Tor Browser.

For additional information:

- [Connect to Tor](../03-First-Steps/2-Connect-to-Tor.md)

## 4. Open Tor Browser

Launch Tor Browser from the Tails desktop.

Use it to access websites for research.

Avoid:

- Logging into personal accounts.
- Sharing personal information.
- Installing unnecessary extensions.
- Changing advanced privacy settings without understanding their consequences.

For more information:

- [Tor Browser](../03-First-Steps/3-Tor-Browser.md)

## 5. Visit a Website

Open a website using Tor Browser.

For example, visit:

- [EFF](https://www.eff.org/)
- [Tails Official Website](https://tails.net/)

Observe the website's behavior.

Consider the following questions:

1. Does the website load correctly?
2. Does it request additional verification?
3. Does it display any restrictions related to your connection?
4. Does it use HTTPS?

Not every website accepts connections through Tor.

## 6. Observe the Connection

To understand the difference between a direct connection and a Tor connection, consider the following diagrams.

### Direct Connection

```text
Your Computer
      |
      v
Internet Service Provider
      |
      v
Destination Website
```

In a direct connection, the destination website normally receives your public IP address.

### Connection Through Tor

```text
Your Computer
      |
      v
Entry Relay
      |
      v
Middle Relay
      |
      v
Exit Relay
      |
      v
Destination Website
```

When using Tor, the destination website normally sees the IP address of the Tor exit relay instead of your original public IP address.

This does not mean that all information about your identity is hidden.

For example, logging into a personal account can still identify you.

## 7. Verify Your Tor Connection

Use the official Tor Project connection checker:

[https://check.torproject.org/](https://check.torproject.org/)

Open the page in Tor Browser and review the result.

The page can help confirm whether the browser is using Tor.

Remember that this check does not prove complete anonymity or guarantee protection against every tracking technique.

## 8. Lab Observations

Record your observations:

| Observation | Result |
|---|---|
| Did Tails start successfully? | |
| Was the Tor connection established? | |
| Did Tor Browser open correctly? | |
| Did the test website confirm Tor usage? | |
| Did the websites load successfully? | |
| Did you encounter any connection restrictions? | |

## 9. Security Considerations

During this lab:

- Do not enter personal credentials.
- Do not download suspicious files.
- Do not disable Tor Browser's privacy protections.
- Do not assume that Tor hides information you voluntarily provide.
- Use HTTPS whenever possible.
- Remember that Tor does not protect activity performed outside its supported routing.

## 10. Lab Conclusion

In this lab, you used Tails and Tor Browser to conduct privacy-conscious web browsing.

You learned how to establish a Tor connection, access websites, and understand the difference between direct Internet access and browsing through Tor.

You also observed that privacy tools reduce certain risks but cannot guarantee complete anonymity.

## 11. References

- [Tails Official Website](https://tails.net/)
- [Tor Project](https://www.torproject.org/)
- [Tor Connection Checker](https://check.torproject.org/)
- [Electronic Frontier Foundation](https://www.eff.org/)

## 12. Navigation

- [Back to Practical Workflows](./0-README.md)
- [Next → Lab 02: Privacy Research Session](./Lab-02-Privacy-Research-Session.md)
- [Back to Main README](../README.md)
