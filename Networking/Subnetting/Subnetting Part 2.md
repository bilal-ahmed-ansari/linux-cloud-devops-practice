## Subnetting Example - From Diagram

### Given in Question
Network: 197.10.10.0/24
This is a Class C network.

### Diagram Explained
In this diagram, there are 2 Routers.

- Left Router: On its left side, one LAN is connected. In that LAN, 30 hosts are there.
- Right Router: On its right side, one LAN is connected. In that LAN, 40 hosts are there.
- Middle Wire: Between the 2 routers, there is one more network. In the diagram, 20 is written there.

So total networks needed = 3
1. Left LAN Network
2. Right LAN Network
3. Middle Network between 2 Routers

### Why Does Router to Router Need a Network ID?
Every router interface must have a different Network ID.
Left side of Router 1 is one network, right side of Router 1 is another network.
If both sides have the same Network ID, the router will get confused. It will not know where to send the packet.

That is why the wire between 2 routers also needs its own separate subnet.
In this wire, only 2 IPs are needed, one for Router 1 and one for Router 2.
But we still give it a full subnet, because every link needs a Network ID.

### Why Did We Take Maximum Host = 40?
We have 3 requirements: 30, 20, 40.
We always take the Maximum Host for calculation.

Why maximum?
If we make a subnet for 40, then 30 and 20 will easily fit inside it.
But if we make a subnet for 20, then 40 hosts will not fit inside it.

So all calculation is done for 40 hosts.

### Why Do We Borrow Network Bits?
We have one big network with 254 IPs.
We need to divide it into small separate networks.
For this, we borrow bits from Host part and give them to Network part.
This is called Borrowing.

Before Borrowing: /24 = 24 bits Network + 8 bits Host
After Borrowing: /26 = 26 bits Network + 6 bits Host

### Step 1: Find Host Bits
Formula: 2^n - 2 >= Maximum Host

Maximum Host = 40
- 2^5 - 2 = 32 - 2 = 30. 30 is less than 40. Not enough.
- 2^6 - 2 = 64 - 2 = 62. 62 is more than 40. Enough.

So, n = 6. We need 6 bits for Host.

Why -2?
- 1 IP is used for Network ID.
- 1 IP is used for Broadcast ID.
So we subtract 2.

### Step 2: Find Borrowed Bits
Total Host bits in Class C = 8
Host bits needed = 6
Borrowed bits = 8 - 6 = 2

Number of Subnets = 2^2 = 4 Subnets
Hosts per Subnet = 2^6 - 2 = 62 Hosts

We need only 3 subnets, but we got 4 subnets. 1 subnet will be saved for future.

New CIDR = /24 + 2 = /26
New Subnet Mask = 255.255.255.192

Why 192?
In binary, 2 bits are Network (1,1) and 6 bits are Host (0,0,0,0,0,0).
11000000 = 128 + 64 = 192

### Step 3: Subnet ID and Broadcast ID

Broadcast ID is the last IP of a subnet. We cannot give it to any machine.
It is used to send a message to all machines in that subnet.

| Subnet | Network ID | Usable IPs for Machines | Broadcast ID |
| :--- | :--- | :--- | :--- |
| Subnet 1 - Left LAN | 197.10.10.0/26 | 197.10.10.1 to 197.10.10.62 | 197.10.10.63 |
| Subnet 2 - Middle Link | 197.10.10.64/26 | 197.10.10.65 to 197.10.10.126 | 197.10.10.127 |
| Subnet 3 - Right LAN | 197.10.10.128/26 | 197.10.10.129 to 197.10.10.190 | 197.10.10.191 |
| Subnet 4 - Future Use | 197.10.10.192/26 | 197.10.10.193 to 197.10.10.254 | 197.10.10.255 |

### Example From Board: 197.10.10.186/26

Find Subnet ID and Broadcast ID.

- 186 comes between 128 and 191.
- So it is in Subnet 3.
- Subnet ID = 197.10.10.128
- Broadcast ID = 197.10.10.191
