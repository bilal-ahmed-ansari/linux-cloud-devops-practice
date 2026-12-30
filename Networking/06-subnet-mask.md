# Subnet Mask

## 1. What is a Subnet Mask?

A Subnet Mask tells us which part of an IP address belongs to the network and which part belongs to the device.

Think of it like an area and house number.

For example:

- Area name = Network
- House number = Device

A subnet mask helps us identify the network of a device.

## 2. Example

IP Address: `192.168.1.10`

Subnet Mask: `255.255.255.0`

Here:

- `192.168.1` = Network part
- `10` = Device part

This means the device belongs to the `192.168.1.0` network.

## 3. What does 255 and 0 mean?

For a simple understanding:

- 255 means the corresponding octet belongs to the network part.
- 0 means the corresponding octet belongs to the host part.

Example 1:

`255.255.255.0`

Network part: First 3 octets.

Host part: Last octet.

Example 2:

`255.255.0.0`

Network part: First 2 octets.

Host part: Last 2 octets.

## 4. How Many Devices Can Connect?

Let's understand with simple calculations.

Every IPv4 octet has 256 possible values.

That means:

0 to 255 = 256 values.

### Example 1: 255.255.255.0

Only the last octet is available for devices.

Calculation:

256 - 2 = 254 usable IP addresses.

Why minus 2?

- First address is the Network Address.
- Last address is the Broadcast Address.

Usable IP range:

`192.168.1.1` to `192.168.1.254`

Total usable IP addresses: 254.

### Example 2: 255.255.0.0

The last two octets are available for devices.

Calculation:

256 x 256 = 65,536

65,536 - 2 = 65,534 usable IP addresses.

## 5. Common Subnet Masks

| Subnet Mask | CIDR | Usable IPs |
|---|---|---:|
| 255.0.0.0 | /8 | 16,777,214 |
| 255.255.0.0 | /16 | 65,534 |
| 255.255.255.0 | /24 | 254 |
| 255.255.255.128 | /25 | 126 |
| 255.255.255.192 | /26 | 62 |

## 6. What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

It is a short way to write a subnet mask.

Example:

`255.255.255.0` = `/24`

`255.255.0.0` = `/16`

The number after / tells us how many bits are used for the network part.

## 7. Interview Question

**Q: What is a subnet mask?**

Answer:

A subnet mask identifies the network part and host part of an IP address. It helps devices understand which network they belong to.
