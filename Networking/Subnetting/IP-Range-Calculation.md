# IP Range Calculation

Rule: First IP and Last IP cannot be given to any machine.
- First IP = Network ID (all host bits are 0)
- Last IP = Broadcast ID (all host bits are 255)
- Middle IPs are given to machines.

## 1. Class C
Example Network: 192.168.1.0/24
Only last 1 number changes.

- 192.168.1.0 -> Network ID, do not give to any machine
- 192.168.1.1 -> First machine
- 192.168.1.2 -> Second machine
- 192.168.1.254 -> Last machine
- 192.168.1.255 -> Broadcast ID, do not give to any machine

Total usable IPs = 2^8 - 2 = 254

After this, next network will start:
- 192.168.2.0 -> Network ID
- 192.168.2.1 to 192.168.2.254 -> Machines
- 192.168.2.255 -> Broadcast ID

Then 192.168.3.0, then 192.168.4.0 and so on.

## 2. Class B
Example Network: 172.16.0.0/16
Last 2 numbers change.

- 172.16.0.0 -> Network ID
- 172.16.0.1 -> First machine
- 172.16.0.2 -> Second machine
- 172.16.0.255 -> This IP can be given to a machine
- 172.16.1.0 -> This IP can also be given to a machine
- 172.16.1.1 -> Machine
- 172.16.255.254 -> Last machine
- 172.16.255.255 -> Broadcast ID

Total usable IPs = 2^16 - 2 = 65534

After this, next network will start:
172.17.0.0

## 3. Class A
Example Network: 10.0.0.0/8
Last 3 numbers change.

- 10.0.0.0 -> Network ID
- 10.0.0.1 -> First machine
- 10.0.0.2 -> Second machine
- 10.0.1.0 -> This IP can be given to a machine
- 10.0.1.1 -> Machine
- 10.255.255.254 -> Last machine
- 10.255.255.255 -> Broadcast ID

Total usable IPs = 2^24 - 2 = 16777214

After this, next network will start:
11.0.0.0

## Summary Table

| Class | CIDR | Numbers That Change | Total Usable IPs |
| :--- | :--- | :--- | :--- |
| Class A | /8 | Last 3 numbers | 16777214 |
| Class B | /16 | Last 2 numbers | 65534 |
| Class C | /24 | Last 1 number | 254 |
