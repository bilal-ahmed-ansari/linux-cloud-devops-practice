# Subnetting

## 1. What is Subnetting?

Subnetting means dividing one big network into smaller networks.

Think about a big building.

Suppose 500 people are living in one building.

We can divide the building into different floors:

- First floor: HR Team
- Second floor: IT Team
- Third floor: Server Room

Now everyone has a separate area.

Subnetting works in a similar way.

It divides one large network into smaller networks.

## 2. Why Do We Need Subnetting?

Subnetting is useful for:

1. Better network management.
2. Separating different departments.
3. Improving network security.
4. Reducing unnecessary broadcast traffic.
5. Using IP addresses efficiently.

## 3. Simple Subnetting Example

Suppose a company has a big private network:

`10.0.0.0/8`

The company wants separate networks for different departments.

The network engineer can create smaller networks like:

| Department | Network |
|---|---|
| HR | 10.0.1.0/24 |
| IT | 10.0.2.0/24 |
| Servers | 10.0.3.0/24 |

Each department gets its own network.

For example:

HR usable IPs:

`10.0.1.1` to `10.0.1.254`

IT usable IPs:

`10.0.2.1` to `10.0.2.254`

Server usable IPs:

`10.0.3.1` to `10.0.3.254`

## 4. Who Decides These IP Addresses?

The network engineer or network administrator plans the IP address structure.

They decide which subnet will be used for:

- HR Department
- IT Department
- Finance Department
- Servers
- Printers
- Other devices

For example:

- HR: 10.0.10.0/24
- IT: 10.0.20.0/24
- Servers: 10.0.30.0/24

These are also valid choices if the network design allows them.

## 5. Does Subnetting Improve Security?

Yes, subnetting helps separate different departments and devices.

For example:

- HR computers use one subnet.
- IT computers use another subnet.
- Servers use a separate subnet.

A firewall or router can control communication between these networks.

Important: Subnetting alone does not block access. Firewall rules and network access controls provide that protection.

## 6. Real-Life Example

In an office:

- HR employees work on the HR network.
- IT employees work on the IT network.
- Company servers work on the Server network.

If an HR computer has a network problem, it is easier to identify which network needs troubleshooting.

## 7. Interview Question

**Q: What is subnetting?**

Answer:

Subnetting is the process of dividing one large network into smaller networks. It helps improve network management, security and IP address utilization.
