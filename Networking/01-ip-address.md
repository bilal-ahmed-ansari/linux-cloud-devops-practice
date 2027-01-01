# Addressing and IP Address

## Types of Addressing

### a) Physical Addressing
- Example: Need to meet Bhupinder Rajput (person name)
- 48-bit address
- Example: MAC Address

### b) Logical Addressing
- Example: 10, Janpath, New Delhi, India. You tell, I want to go to this place.
- Example: IP Address

## IP Address Versions
a) IPv4
b) IPv6

## Types of IP
a) Private IP
b) Public IP

Using IP, you can send message from one place to another.

## IPv4 Address
- 32-bit logical address
- 4 octets
- Each octet value ranges from 0 to 255
- Each octet contains 8 bits. 8 x 4 = 32 bits
- IP address is made up of Network ID and Host ID
- Example: 192.168.39.240 (decimal value)

Example:
- Class A: 20.100.200.15
- Class B: 145.160.20.10
- Wrong IP: 145.160.20.256 (because value cannot be more than 255)

## Classes of IP Address
- Class A: 1.0.0.0 to 126.255.255.255 - Large network
- Class B: 128.0.0.0 to 191.255.255.255 - Medium network
- Class C: 192.0.0.0 to 223.255.255.255 - Small network
- Class D: 224.0.0.0 to 239.255.255.255 - Used for Multicast, special work
- Class E: 240.0.0.0 to 255.255.255.255 - Used for Research

Note: 127.0.0.0 is used for special purpose called Loopback Address.
- If NIC is having issue, then internet will not work.
- Check: ping 127.0.0.1
- If there is reply, then NIC is correct, only network is having problem.

## How to Identify IP Class?
See the 1st octet and check which class it is.
- 137.20.20.10 -> Class B
- 201.100.10.0 -> Class C
- 15.200.200.200 -> Class A

## Network ID and Host ID
N = Network, H = Host
- Class A: N.H.H.H - 1st octet reserved for network, other octets reserved for host
- Class B: N.N.H.H - Starting 2 octets reserved for network, other 2 reserved for host
- Class C: N.N.N.H

Network bit is represented as 1, host bit is represented as 0.

Examples:
- 115.10.0.15 -> Class A, Network ID: 115.0.0.0
- 192.10.10.10 -> Class C, Network ID: 192.10.10.0
- 150.10.10.100 -> Class B, Network ID: 150.10.0.0

To find Network ID, put 0 in all host parts.

## Subnet Mask
- Class A: 255.0.0.0
  Example: 115.10.10.20
  Binary: 11111111.00000000.00000000.00000000
- Class B: 255.255.0.0
  Example: 160.10.20.10
- Class C: 255.255.255.0

## How IP is Written in Binary (32-bit)
Example: 192.168.37.200

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | = 192
| 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | = 168
| 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 | = 37
| 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | = 200

## Private IP Address
- No need to purchase IP from IANA.
- Within LAN, you can use this IP to communicate between machines.
- Class A: 10.0.0.0 to 10.255.255.255
- Class B: 172.16.0.0 to 172.31.255.255
- Class C: 192.168.0.0 to 192.168.255.255

Examples: 192.168.170.10, 10.10.20.200, 172.16.10.10

## Public IP Address
- You need to purchase public IP from ISP / IANA.
- Used on internet.

## Network ID, Broadcast ID and Usable IPs

Example: 150.10.20.30 -> Class B
- Network ID: 150.10.0.0 (reserved for entire network)
- Broadcast ID: 150.10.255.255 (give max value to host part)
  Example: If tomorrow is holiday, I need to inform all. Send to all devices.
- Network ID and Broadcast ID cannot be assigned to any host.
- Number of usable IP addresses = 2^16 - 2 = 65534
  Here 16 = number of host bits

Example: 11.200.200.200 -> Class A
- Network ID: 11.0.0.0
- Broadcast ID: 11.255.255.255
- Number of usable IPs = 2^24 - 2 = 16777214

Note: 0.0.0.0 represents your own network.
