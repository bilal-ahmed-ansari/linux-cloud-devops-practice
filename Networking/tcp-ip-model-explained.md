# TCP/IP Model

## What is TCP and IP?

### TCP - Transmission Control Protocol
- Supports Transport Layer.
- Provides acknowledgement if data is going properly or not.
- Maintains sequencing of data.

### IP - Internet Protocol
- Supports Network Layer.
- Decides sender IP and destination IP.
- Decides from which path data will be sent.

TCP and IP are 2 different protocols.
But if you combine them and use them, only then devices can communicate on the internet with other systems.
It is a model.

## OSI vs TCP/IP
- OSI and TCP/IP model are different.
- TCP/IP was designed by American Defense. It focuses on output.
- Earlier devices were hardware dependent. Example: Dell laptop could communicate with Dell system only, not able to talk to Lenovo.
- The reason was that Russia should not intercept this communication.
- OSI model focuses on documentation / paper work.

Note: Data is also known as PDU (Protocol Data Unit).

## Features of TCP/IP
a) End Node Verification
Whatever data I send, it will reach the receiver successfully, without knowing how many routers are there in between and from where data will pass. This makes the network decentralized.

b) Dynamic Routing
I have multiple routes for data flow.

## Issues in Networking
a) Addressing: If this is my IP, what is my MAC and vice-versa?
b) Routing: Packet will go where, from which path, on which router?
c) Name Resolution: Example DNS
d) Error and Flow Control: I am sending data at 10 Mbps speed and receiver receives data at 2 Mbps speed, packet will be lost. Example: Sliding Window Protocol
e) Interoperability: Different devices can communicate with each other.

TCP/IP has 4 layers to solve the above problems.

## 4 Layers of TCP/IP Model

### 1. Application Layer
- Connects user directly to application like Gmail, Facebook.
- This layer is connected with the user.
- Protocols: DNS, DHCP, HTTP, HTTPS, SMTP, SNMP
- Example: If you type https://www.gmail.com, then request passes to HTTPS port.

### 2. Transport Layer
Protocols: TCP and UDP
Error control and flow control is done here.

#### TCP
- Connection-oriented protocol.
- Connection needs to be established between sender and receiver.
- If sender sends a packet, receiver sends an acknowledgement saying, "I have received this packet number."
- If packet is corrupted in between, receiver tells sender to resend that packet again. This is called Retransmission.
- Data should be intact.
- Used for long-time data like sending email. Receiver will receive and read afterwards.
- Speed is slow.
- TCP is reliable because it gives information of each packet.

#### UDP
- Used for video calling, watching video on YouTube.
- Used for accessing real-time data (live data).
- No acknowledgement.
- No retransmission.
- Speed is very fast.
- UDP is not reliable.

### 3. Internet Layer
- It gives IP address of sender and receiver.
- It decides which path is better to route.
- Router works here.
- Protocols: IP, ICMP, IGMP, ARP, RARP

Note: IP is a connectionless protocol.

### 4. Network Access Layer
- This is the lowest layer of TCP/IP model.
- It is a combination of OSI's Data Link Layer and Physical Layer.
- Here we use MAC address.
- It converts data into frames and then into bits.
- It sends bits through wire, Wi-Fi, or cable.
- Switch works here.
- It checks if data reached the correct device in the same network using MAC address.
- Example: Ethernet, Wi-Fi

Simple meaning: Internet Layer decides the city (IP address), Network Access Layer decides the exact house in that city (MAC address).
