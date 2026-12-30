# DHCP (Dynamic Host Configuration Protocol)

## 1. What is DHCP?

DHCP stands for **Dynamic Host Configuration Protocol**.

DHCP automatically gives IP addresses and other network settings to devices connected to a network.

In simple words, DHCP is like a service that distributes IP addresses to computers, laptops, and other devices.

## 2. How Does DHCP Work?

Let's understand with an example.

Suppose you come to the office and connect your laptop to the office Wi-Fi.

You do not need to enter an IP address manually.

The DHCP server automatically gives your laptop an IP address.

For example:

`192.168.1.15`

Now your laptop can communicate with other devices on the network.

## 3. What Information Does DHCP Provide?

When a device connects to a network, DHCP provides the following information:

1. **IP Address:** A unique address given to the device on the network.

   Example: `192.168.1.15`

2. **Subnet Mask:** Helps identify the network part and device part of an IP address.

   Example: `255.255.255.0`

3. **Default Gateway:** The address of the router that helps the device communicate with other networks and the internet.

   Example: `192.168.1.1`

4. **DNS Server:** Helps convert website names into IP addresses.

   Example: `8.8.8.8`

## 4. What Happens If DHCP Is Not Working?

If the DHCP server is not working:

- New devices may not get an IP address automatically.
- Users may face network connectivity problems.
- We may need to configure IP addresses manually.
- Incorrect manual IP settings can cause IP conflicts.

## 5. What is an IP Conflict?

An IP conflict happens when two devices use the same IP address on the same network.

For example:

- Laptop 1: `192.168.1.15`
- Laptop 2: `192.168.1.15`

Both devices are using the same IP address, which can cause network communication problems.

DHCP helps prevent this by managing and distributing IP addresses.

## 6. DNS vs DHCP

| DNS | DHCP |
|---|---|
| DNS stands for Domain Name System. | DHCP stands for Dynamic Host Configuration Protocol. |
| Converts domain names into IP addresses. | Automatically provides IP addresses to devices. |
| Example: google.com to an IP address. | Example: Gives 192.168.1.15 to a laptop. |

**Remember:**

- DNS helps find the IP address of a website.
- DHCP automatically gives an IP address to your device.

## 7. Interview Question

**Q: What is DHCP?**

Answer:

DHCP stands for Dynamic Host Configuration Protocol. It automatically assigns IP addresses to devices connected to a network. It also provides Subnet Mask, Default Gateway, and DNS Server details. This saves time because we do not need to configure IP addresses manually on every device.

## 8. Useful DHCP Troubleshooting Commands

**Windows:**

Check IP configuration:

`ipconfig /all`

Release current IP address:

`ipconfig /release`

Get a new IP address:

`ipconfig /renew`

**Linux:**

Check IP address:

`ip addr`

Check network routes:

`ip route`

Check DNS configuration:

`resolvectl status`

Note: DHCP client commands can vary depending on the Linux distribution and network manager.
