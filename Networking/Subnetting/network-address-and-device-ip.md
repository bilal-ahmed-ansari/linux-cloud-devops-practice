# Network Address vs Device IP Address

## 1. Can We Use 10.0.1.0 Instead of 10.1.0.0?

Yes! We can use different IP address ranges for our networks.

The network engineer decides which IP addresses to use based on the company network design.

For example:

- HR: 10.0.1.0/24
- IT: 10.0.2.0/24
- Servers: 10.0.3.0/24

These are three different networks.

## 2. What is 10.0.1.0/24?

Let's understand this example.

Network Address: `10.0.1.0/24`

Subnet Mask: `255.255.255.0`

Details:

- Network Address: 10.0.1.0
- First Usable IP: 10.0.1.1
- Last Usable IP: 10.0.1.254
- Broadcast Address: 10.0.1.255

There are 254 usable IP addresses in this network.

## 3. Can We Use 10.0.0.1?

Yes! But remember, 10.0.0.1 is a device IP, not the network address when using /24.

For example:

Network Address: `10.0.0.0/24`

Subnet Mask: `255.255.255.0`

Details:

- Network Address: 10.0.0.0
- First Usable IP: 10.0.0.1
- Last Usable IP: 10.0.0.254
- Broadcast Address: 10.0.0.255

We can assign 10.0.0.1 to a computer, router or another network device.

## 4. Difference Between Network Address and Device IP

| Network Address | Device IP |
|---|---|
| Identifies a network | Identifies a device inside a network |
| Cannot normally be assigned to a device | Can be assigned to a device |
| Example: 10.0.1.0/24 | Example: 10.0.1.10 |

## 5. HR, IT and Server Network Example

Suppose a company wants separate networks for different departments.

| Department | Network Address | Example Device IP |
|---|---|---|
| HR | 10.0.1.0/24 | 10.0.1.10 |
| IT | 10.0.2.0/24 | 10.0.2.10 |
| Servers | 10.0.3.0/24 | 10.0.3.10 |

Each department has its own network.

This makes network management easier.

## 6. Important Points to Remember

- 10.0.1.0/24 is a network address.
- 10.0.1.1 is a usable device IP.
- 10.0.0.0/24 is another network.
- 10.0.0.1 is a usable device IP.
- The subnet mask helps identify the network and device parts.
- Network engineers decide the IP addressing plan.

## 7. Important Note

An IP address alone does not tell us the complete network.

We also need its subnet mask or CIDR prefix.

For example:

- 10.0.1.0/24
- 10.0.1.0/16

Both have the same IP number, but they represent different network sizes.

## 8. Interview Questions

**Q1: Can we use 10.0.1.0 instead of 10.1.0.0?**

Yes. A network engineer can choose different private IP ranges according to the network design.

**Q2: Can we assign 10.0.0.1 to a computer?**

Yes. With a /24 subnet mask, 10.0.0.1 is a usable host IP address.

**Q3: What is the difference between a network address and a device IP?**

A network address identifies the network, while a device IP identifies an individual device inside that network.
