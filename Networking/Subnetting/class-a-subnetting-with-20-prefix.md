# Subnetting with /20 Prefix

## 1. What is /20?

Before understanding /20, let's understand a basic concept.

An IPv4 address contains 32 bits.

Example:

`10.0.0.0`

A CIDR prefix tells us how many bits are used for the network part.

For example:

- /8 means 8 bits are used for the network.
- /16 means 16 bits are used for the network.
- /20 means 20 bits are used for the network.
- /24 means 24 bits are used for the network.

In this example, we will learn how to calculate a /20 network.

## 2. What is the Subnet Mask of /20?

The subnet mask for /20 is:

`255.255.240.0`

Why?

An IPv4 address contains 32 bits.

For /20:

- First 8 bits = 255
- Next 8 bits = 255
- Next 4 bits = 240
- Remaining 12 bits = Host part

So:

`255.255.240.0`

This means:

- 20 bits are used for the network.
- 12 bits are available for hosts.

## 3. How Many IP Addresses Are Available in /20?

Let's calculate the number of IP addresses.

Formula:

`Total IP Addresses = 2^Host Bits`

For /20:

Host bits = 32 - 20

Host bits = 12

Now calculate:

`2^12 = 4096`

So, a /20 network has 4096 total IP addresses.

But two addresses are normally reserved:

1. Network Address
2. Broadcast Address

Usable IP calculation:

`4096 - 2 = 4094`

So, a /20 network has 4094 usable IPv4 addresses.

## 4. How to Calculate Block Size?

This is an important part of subnetting.

Example:

Subnet Mask:

`255.255.240.0`

Look at the third octet.

The value is 240.

Formula:

`Block Size = 256 - Subnet Mask Value`

Calculation:

`256 - 240 = 16`

So, the block size is 16.

This means the third octet increases by 16 for each new /20 network.

## 5. How to Find the Network Addresses?

Let's take this network:

`10.0.0.0/20`

The block size is 16.

So, the networks will start at:

- 10.0.0.0/20
- 10.0.16.0/20
- 10.0.32.0/20
- 10.0.48.0/20
- 10.0.64.0/20
- 10.0.80.0/20
## Note:- You can use more than 80 (see in third octet)

The third octet increases by 16 each time.

These are separate networks.

## 6. Complete Calculation of 10.0.0.0/20

Let's calculate the complete IP range.

Network Address:

`10.0.0.0`

Subnet Mask:

`255.255.240.0`

First Usable IP:

`10.0.0.1`

Last Usable IP:

`10.0.15.254`

Broadcast Address:

`10.0.15.255`

Total IP Addresses:

4096

Usable IP Addresses:

4094

Why does the range end at 10.0.15.255?

Because the block size is 16.

The third octet starts at 0 and covers values from 0 to 15.

The next network starts at 16.

## 7. Another Example: 192.168.0.0/20

Let's take another example.

Network:

`192.168.0.0/20`

Subnet Mask:

`255.255.240.0`

Block Size:

`256 - 240 = 16`

Network Address:

`192.168.0.0`

First Usable IP:

`192.168.0.1`

Last Usable IP:

`192.168.15.254`

Broadcast Address:

`192.168.15.255`

Next Network:

`192.168.16.0/20`

This is how we find the next network using block size.

## 8. Difference Between /20 and /24

| Details | /20 | /24 |
|---|---:|---:|
| Subnet Mask | 255.255.240.0 | 255.255.255.0 |
| Network Bits | 20 | 24 |
| Host Bits | 12 | 8 |
| Total IP Addresses | 4096 | 256 |
| Usable IP Addresses | 4094 | 254 |

A /20 network is larger than a /24 network.

A /20 network can provide more usable IP addresses.

## 9. Real-Life Company Example

Suppose a company needs a network for its employees and devices.

The network engineer selects:

`10.0.0.0/20`

This network provides 4094 usable IP addresses.

The company can use this network for computers, laptops, printers and other devices.

If the company wants to separate departments, it can divide this network into smaller subnets.

For example, it can create /24 networks:

- HR: 10.0.0.0/24
- IT: 10.0.1.0/24
- Finance: 10.0.2.0/24
- Servers: 10.0.3.0/24

Each /24 network has 254 usable IP addresses.

These smaller networks belong to the original 10.0.0.0/20 network.

## 10. Important Formulas to Remember

**Formula 1: Host Bits**

`32 - CIDR Prefix = Host Bits`

Example:

`32 - 20 = 12`

**Formula 2: Total IP Addresses**

`2^Host Bits`

Example:

`2^12 = 4096`

**Formula 3: Usable IP Addresses**

`Total IP Addresses - 2`

Example:

`4096 - 2 = 4094`

**Formula 4: Block Size**

`256 - Subnet Mask Value`

Example:

`256 - 240 = 16`

## 11. Important Points

- IPv4 contains 32 bits.
- /20 means 20 network bits.
- /20 has 12 host bits.
- The subnet mask of /20 is 255.255.240.0.
- Total IP addresses are 4096.
- Usable IP addresses are 4094.
- Block size is 16.
- The third octet increases by 16 for each new /20 network.

## 12. Interview Questions

**Q1: What is the subnet mask of /20?**

Answer: 255.255.240.0.

**Q2: How many usable IP addresses are available in /20?**

Answer: 4094 usable IP addresses.

**Q3: How do you calculate the block size of /20?**

Answer: 256 - 240 = 16.

**Q4: What is the next network after 10.0.0.0/20?**

Answer: 10.0.16.0/20.

**Q5: What is the difference between /20 and /24?**

Answer: /20 provides 4094 usable IP addresses, while /24 provides 254 usable IP addresses.

**Q6: What is the broadcast address of 10.0.0.0/20?**

Answer: 10.0.15.255.
