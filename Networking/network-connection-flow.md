# How Does a Network Connection Work?

Let's understand how our laptop connects to a company server.

Suppose I am sitting at my desk and I want to connect to a Linux server.

My Laptop → Lease Line → Router → Firewall → Switch → Server

## 1. My Laptop

My laptop is the device from which I want to connect to a company server.

For example, I want to access a Linux server using SSH.

I send a request from my laptop to connect to that server.

## 2. Lease Line

A Lease Line is a dedicated network connection provided by an Internet Service Provider (ISP).

It helps the company connect its office network or Data Center to other networks.

For example, when I work from outside the office, my connection needs a network path to reach the company network.

Think of a Lease Line like a road that connects two places.

## 3. Router

A Router connects different networks.

When data comes to the Router, it checks where the data needs to go.

Then, it sends the data in the correct direction.

For example, if I want to access a server in another network, the Router helps send my request towards that network.

Think of a Router like a person who shows you the correct road to reach your destination.

## 4. Firewall

A Firewall protects the company network from unwanted connections.

It checks incoming and outgoing network traffic.

It follows security rules to decide which connections are allowed and which connections are blocked.

For example:

- Port 22 is used for SSH.
- Port 443 is used for HTTPS websites.

If Port 22 is allowed, I can try to connect to the Linux server using SSH.

If Port 22 is blocked, my SSH connection will not work.

Think of a Firewall like a security guard who checks everyone before allowing them inside a building.

## 5. Switch

A Switch connects many devices in the same network.

For example, a company may have many servers:

- Linux Server 1
- Linux Server 2
- Windows Server 1
- File Server

All these servers can connect to one Switch.

The Switch helps these devices communicate with each other.

Think of a Switch like a power board at home. One power board has many sockets, and we can connect many devices to it.

## 6. Server

A Server is a computer that provides services to users.

It can store files, run applications, host websites and store databases.

For example:

- Linux Server runs Linux applications.
- Windows Server provides Windows services.
- File Server stores and shares files.
- Web Server runs websites.

When my request reaches the correct server, the server receives the request and provides the required service.

## Complete Network Flow

Let's understand with one example.

Suppose I want to connect to a Linux server using SSH.

1. I open my laptop and send an SSH connection request.
2. My request travels through the network connection.
3. The Router sends the request towards the correct network.
4. The Firewall checks whether the SSH connection is allowed.
5. The Switch connects the request to the correct server.
6. The Linux server receives my request.
7. If everything is working properly, I can log in to the server.

## Remember These Simple Points

- Lease Line = Provides network connectivity.
- Router = Sends data in the correct direction.
- Firewall = Allows or blocks network connections.
- Switch = Connects many devices.
- Server = Provides services to users.
