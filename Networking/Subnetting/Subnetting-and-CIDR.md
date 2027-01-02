# Subnetting and CIDR

## Problem with IPv4
- Generally we use IPv4.
- IPv4 is limited, but devices are many.
- So we need to preserve IP addresses.

## 3 Ways to Preserve IP Address
a) Use Private IP
   Example: 10.0.0.0, 172.16.0.0, 192.168.0.0
   Many devices inside home use private IP, but outside only 1 public IP is used.

b) Use IPv6
   IPv6 has very large number of IP addresses.

c) Use Subnetting
   Use IPv4 in proper way. Do not waste IP addresses.

## What is Subnetting?
- Subnetting means network within a network.
- Or, logical division of IP addresses.
- Divide one big network into small networks.

## What Happens Without Subnetting?
Example: A small shop has only 10 computers.
We give Class C network: 192.168.1.0/24

Calculation:
Total usable IPs = 2^8 - 2 = 254

Shop uses only 10 IPs.
244 IPs are wasted.
We cannot give those wasted IPs to another shop.

This is the problem without subnetting.

## Why Router Needs Different Network ID?
- Every router interface should have a different Network ID.
- Router is an internetworking device.
- It helps 2 different networks to communicate with each other.
- Example: Left side 192.168.1.0, Right side 192.168.2.0
- If both sides have same Network ID, router will get confused.

## CIDR
CIDR = Classless Inter-Domain Routing
It is a short way to write subnet mask.

- Class A: 10.0.0.0/8
  First 8 bits are network, 24 bits are host.
  Total hosts = 2^24 - 2 = 16777214
  Subnet Mask: 255.0.0.0

- Class B: 130.0.0.0/16
  First 16 bits are network, 16 bits are host.
  Total hosts = 2^16 - 2 = 65534
  Subnet Mask: 255.255.0.0

- Class C: 200.10.10.0/24
  First 24 bits are network, 8 bits are host.
  Total hosts = 2^8 - 2 = 254
  Subnet Mask: 255.255.255.0

Note: Except /8, /16 and /24, if you get /9, /10, /25 etc., that means subnetting has been done.
