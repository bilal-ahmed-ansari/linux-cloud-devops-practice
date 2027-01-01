# IPv4 Header

## Introduction
- IPv4 header has 12 fields.
- Minimum / Fixed size = 20 bytes
- Maximum size = 60 bytes
- If we use Options field (0 to 40 bytes), then 20 + 40 = 60 bytes.

Example: You see an Amazon box. On top of the box, there is a sticker which contains your name and address. That sticker is called Header.

Header tells:
- Which packet is this?
- What information is inside the packet?
- Where will this packet go?

Header + Data = Datagram
Maximum size of datagram = 65535 bytes

## 12 Fields of IPv4 Header

### 1. Version - 4 bits
- Version number of Internet Protocol.
- For IPv4, value is 0100 (4 in binary).
- Router will know how to work with this packet.

### 2. IHL (Internet Header Length) - 4 bits
- Tells the length of header. 20 / 40 / 60 bytes.
- While receiving data, receiver knows how much header part to remove.
- Value of IHL must be multiplied by 4 to get header length in bytes.
- You always see 5, meaning header length is 20 bytes (5 x 4 = 20).
- 1111 x 4 = 15 x 4 = 60 bytes (maximum)
- 1010 x 4 = 10 x 4 = 40 bytes
- This concept is called Scaling.

### 3. TOS (Type of Service) - 8 bits
- How should I treat the data?
- What priority shall I give?
- Does it need high throughput or low latency?

### 4. Total Length - 16 bits
- IP Header + IP Payload (Data) = Size of Datagram
- Maximum value = 65535 bytes

### 5. Identifier - 16 bits
- Consider I have a large packet. Some routers have limitation, so we need to divide the packet into small packets.
- Those small packets will have the same identification number.
- It means they all belong to the same group.

### 6. Flags - 3 bits
- Tells if packet needs to be fragmented or not.
- First bit is of no use (reserved).
- DF (Don't Fragment) bit: If it is 1, do not break my packet. It contains important and sensitive data.
- MF (More Fragments) bit: If it is 1, more fragments are coming. If it is 0, this is the last fragment.
- If router wants to break the packet but DF bit is 1, then router sends ICMP message to sender: "Packet is dropping at my end, please reduce the size of packet."

### 7. Fragment Offset - 13 bits
- If I fragment / divide the packet, I need to know which is 1st packet, which is 2nd packet.
- This field tells the position of the fragment.
- Identifier, Flags and Fragment Offset are all interconnected.

### 8. TTL (Time To Live) - 8 bits
- How much time packet will be alive in network.
- It is not time in minutes, it is number of routers (hops).
- Example: Set count 4 in packet header. If packet does not reach destination even after passing 4 routers, discard the packet.
- Value decreases by 1 at every router.
- If sender does not know how many routers are in between, it uses default value.

Why we use TTL?
If Router 1 sends packet to Router 2, and Router 2 does not know where to send, it will send packet back to Router 1. This will create loop and network congestion. Hence we use TTL to discard packet.

### 9. Protocol - 8 bits
- Packet is using which protocol? TCP, UDP, ICMP, or IGMP?
- We can see this from header, no need to open the packet.
- TCP = 6, UDP = 17, ICMP = 1

### 10. Header Checksum - 16 bits
- Checks error only in header, does not check data.
- Example: Flag bit becomes 0 to 1 or 1 to 0.
- If destination finds error in checksum, it will drop the packet.

### 11. Source Address - 32 bits
- IP address of sender.

### 12. Destination Address - 32 bits
- IP address of receiver.

### 13. Options - 0 to 40 bytes (Optional)
- This field is not fixed.
- Used only when extra information is needed.
