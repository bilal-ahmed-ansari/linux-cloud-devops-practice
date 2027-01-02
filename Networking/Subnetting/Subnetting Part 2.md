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

### Why
