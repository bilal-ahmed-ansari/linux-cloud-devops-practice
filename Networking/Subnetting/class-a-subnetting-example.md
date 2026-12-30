# Class A Subnetting Example

## 1. What is Class A Subnetting?

Suppose a company has a large network:

`10.0.0.0/8`

The default subnet mask is:

`255.0.0.0`

This network is very large and can support approximately 16.7 million IP addresses.

Now, the company wants to create separate networks for different departments, such as:

- HR Department
- IT Department
- Server Department

To do this, we can divide the large `/8` network into smaller `/16` networks.

## 2. Why Do We Change /8 to /16?

The original network is:

`10.0.0.0/8`

Its subnet mask is:

`255.0.0.0`

We change `/8` to `/16` because we want to create smaller and separate networks for different departments.

Remember:

- `/8` means the first 8 bits are used for the network.
- `/16` means the first 16 bits are used for the network.

By changing `/8` to `/16`, we use more bits for the network portion and fewer bits for host addresses.

## 3. Example: Dividing the Network

We can create the following networks:

| Department | Network Address | Subnet Mask |
|---|---|---|
| HR | 10.1.0.0/16 | 255.255.0.0 |
| IT | 10.2.0.0/16 | 255.255.0.0 |
| Server | 10.3.0.0/16 | 255.255.0.0 |

Now, each department has its own separate network.

## 4. IP Address Calculation for 10.1.0.0/16

Let's calculate the IP addresses for the HR department.

- Network Address: `10.1.0.0`
- First Usable IP: `10.1.0.1`
- Last Usable IP: `10.1.255.254`
- Broadcast Address: `10.1.255.255`

### Usable IP Calculation

Total IP addresses:

`256 x 256 = 65,536`

Usable IP addresses:

`65,536 - 2 = 65,534`

We subtract 2 because:

- One IP is used for the Network Address.
- One IP is used for the Broadcast Address.

So, each `/16` network has **65,534 usable IP addresses**.

## 5. Important Points to Remember

- `/8` is the original large network.
- `/16` divides the large network into smaller networks.
- Each department can have its own network.
- Subnetting helps organize and manage networks.
- Subnetting also helps separate departments and control network traffic.

**Simple Example:**

Think of `/8` as one big building.

We divide that building into separate departments like HR, IT, and Servers.

This is how subnetting works!

## 6. Interview Question

**Q: Why do we change /8 to /16 in subnetting?**

Answer:

We change `/8` to `/16` to divide a large network into smaller networks. This helps us create separate networks for different departments and makes network management easier.
