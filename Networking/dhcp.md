# DHCP - Dynamic Host Configuration Protocol

## What is DHCP?
DHCP automatically assigns an IP address to a host / DHCP client.
So the client can communicate with other devices in the network.

- It assigns dynamic IP address
- IP is given for a fixed time. This is called Lease Time.
- If lease time is over, IP will be released.
- It is used in LAN and big networks.
- It can assign private IP and public IP.

DHCP assigns a private IP address to your system. After that, NAT converts your private IP into a public IP, so that you can connect to the internet.

## DHCP Server
- DHCP server will assign the IP address.
- A computer or router can act as a DHCP server.
- It is based on Client-Server model.
    - One server to many clients
    - Multiple DHCP servers to multiple DHCP clients

## Important Points
- DHCP works at Application Layer.
- DHCP uses port 67 and 68 at Transport Layer.
    - Port 67 - DHCP Server
    - Port 68 - DHCP Client

## DHCP Scope
We need to tell the DHCP server, please assign IP from this range.
Example: 172.16.0.0/16

This IP address range is called DHCP Scope.
It will start from 172.16.0.1, 172.16.0.2 and so on.

## DHCP vs BootP
DHCP is an advanced version of BootP.

In BootP, we had to add MAC address manually to assign IP.
This was the drawback of BootP.
DHCP removed this problem and assigns IP automatically.

## What DHCP Server Provides?
a) IP Address
b) Subnet Mask
c) Domain Name (which organization you belong to)
d) Default Gateway
e) DNS Server Address
f) WINS (Windows Internet Naming Service) Address

## DORA Process

### D - Discover
DHCP client does not know where the DHCP server is.
So it broadcasts a Discover message: "Please give me an IP address."

- Source MAC: Client's own MAC address
- Destination MAC: FF:FF:FF:FF:FF:FF
- Source IP: 0.0.0.0 (client has no IP)
- Destination IP: 255.255.255.255
- This request comes from port 68.

### O - Offer
DHCP server offers an IP address to the client.
- Server uses port 67.

### R - Request
Client accepts the IP and broadcasts the Request message.
So other DHCP servers in the network will know that this client has accepted the IP.
- Client uses port 68.
- Destination IP: 255.255.255.255

### A - Acknowledge
Server sends Acknowledge message.
It means server confirms: "You have accepted my IP."
- Server uses port 67.

## Note
While sending the packet in a small network, DHCP sets the Broadcast Flag (BCF) as 1.
So the packet will be broadcast to other clients.
