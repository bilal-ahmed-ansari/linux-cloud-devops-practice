# IPv4 Address Classes

## 1. What are IP Address Classes?

IPv4 addresses were traditionally divided into five classes.

These classes are:

- Class A
- Class B
- Class C
- Class D
- Class E

Each class has a different purpose.

## 2. Class A

Range: `1.0.0.0` to `126.255.255.255`

Default Subnet Mask: `255.0.0.0`

CIDR: `/8`

Class A was designed for very large networks.

Example:

`10.0.0.1`

Private Class A range:

`10.0.0.0 – 10.255.255.255`

## 3. Class B

Range: `128.0.0.0` to `191.255.255.255`

Default Subnet Mask: `255.255.0.0`

CIDR: `/16`

Class B was designed for medium to large networks like in a school or medium size company.

Example:

`172.16.0.1`

Private Class B range:

`172.16.0.0` to `172.31.255.255`

## 4. Class C

Range: `192.0.0.0` to `223.255.255.255`

Default Subnet Mask: `255.255.255.0`

CIDR: `/24`

Class C was designed for smaller networks like your home network.

Example:

`192.168.1.10`

Private Class C range:

`192.168.0.0 – 192.168.255.255`

Class C networks are commonly seen in home and office networks.

## 5. Class D

Range: `224.0.0.0` to `239.255.255.255`

Purpose: Multicast

Multicast means sending data to a selected group of devices from one device.

Example:

Consider a company having 50 computers. You need to send video to selected 10 computers

Class D addresses are not normally assigned to individual computers.

## 6. Class E

Range: `240.0.0.0` to `255.255.255.255`

Purpose: Reserved for experimental and special use.

These addresses are not used for normal host addressing.

## 7. IP Classes Summary

| Class | First Octet Range | Purpose |
|---|---|---|
| A | 1–126 | Very large networks |
| B | 128–191 | Medium and large networks |
| C | 192–223 | Smaller networks |
| D | 224–239 | Multicast |
| E | 240–255 | Reserved / Experimental |

Note: 127.0.0.0/8 is reserved for loopback testing. It is not a normal Class A network.

## 8. Important Private IP Ranges

There are three private IPv4 ranges:

| Classful Group | Private IP Range |
|---|---|
| A | 10.0.0.0 – 10.255.255.255 |
| B | 172.16.0.0 – 172.31.255.255 |
| C | 192.168.0.0 – 192.168.255.255 |

These IP addresses are used inside private networks.

## 9. Important Note

Today, modern networks mainly use CIDR instead of traditional IP classes.

IP classes are still important for understanding networking basics and interviews.

## 10. Interview Questions

**Q1: How many IPv4 classes are there?**

There are five traditional IPv4 classes: A, B, C, D and E.

**Q2: Which class is used for multicast?**

Class D is used for multicast.

**Q3: Which class is reserved for experimental purposes?**

Class E is reserved for experimental and special use.

**Q4: Which IP class is commonly seen in home networks?**

Class C private addresses, such as 192.168.1.10, are commonly seen in home networks.
