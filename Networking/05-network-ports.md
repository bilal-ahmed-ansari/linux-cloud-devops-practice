# Network Ports

## 1. What is a Network Port?

A network port is a number used to identify a specific service or application running on a computer or server.

Let's understand with an example.

Suppose a server is like a building.

- IP Address = Building address.
- Port Number = Room number.
- Service = Work happening inside that room.

When we connect to a server, the IP address helps us reach the correct computer, and the port number helps us reach the correct service.

For example:

`192.168.1.10:22`

- `192.168.1.10` = IP address of the server.
- `22` = Port number used by SSH.

## 2. Why Do We Use Ports?

A server can run many services at the same time.

For example:

- SSH for remote login.
- HTTP for websites.
- HTTPS for secure websites.
- FTP for file transfer.
- DNS for name resolution.

Ports help the computer identify which service should receive the network traffic.

## 3. Common Network Ports

| Port | Protocol / Service | Purpose |
|---|---|---|
| 20, 21 | FTP | File transfer |
| 22 | SSH | Secure remote login |
| 23 | Telnet | Remote login (not secure) |
| 25 | SMTP | Sending emails |
| 53 | DNS | Converts domain names into IP addresses |
| 67, 68 | DHCP | Automatically assigns IP addresses |
| 80 | HTTP | Opens websites |
| 110 | POP3 | Receives emails |
| 123 | NTP | Time synchronization |
| 143 | IMAP | Accesses emails |
| 161 | SNMP | Network monitoring |
| 389 | LDAP | Directory services |
| 443 | HTTPS | Secure websites |
| 445 | SMB | Windows file sharing |
| 3389 | RDP | Remote Desktop connection |

## 4. TCP and UDP Ports

There are two commonly used transport protocols: TCP and UDP.

### TCP (Transmission Control Protocol)

TCP provides reliable communication.

It checks whether data reaches the destination. If some data is missing, TCP can retransmit it.

Example:
- SSH (Port 22)
- HTTP (Port 80)
- HTTPS (Port 443)

### UDP (User Datagram Protocol)

UDP sends data without establishing the same type of reliable connection as TCP.

It does not guarantee delivery or retransmission by itself.

Example:
- DNS (Port 53) commonly uses UDP.
- DHCP (Ports 67 and 68).
- NTP (Port 123).

**Important:** Some services can use both TCP and UDP, depending on the situation.

## 5. Types of Port Numbers

Port numbers are divided into three ranges.

1. Well-known Ports (0–1023): Common services like HTTP, HTTPS and SSH.
2. Registered Ports (1024–49151): Used by registered applications and services.
3. Dynamic or Private Ports (49152–65535): Often used temporarily by client applications.

## 6. How Does a Port Work?

Suppose you want to connect to a Linux server using SSH.

Your computer sends a connection request to:

`192.168.1.10:22`

What happens?

1. Your computer sends a request to the server's IP address.
2. The request is sent to port 22.
3. The server checks whether the SSH service is running and listening on port 22.
4. If the connection is allowed, you can log in to the server.

If the port is blocked by a firewall or the SSH service is not running, the connection may fail.

## 7. How to Check Open Ports in Linux?

### Check listening ports

```bash
sudo ss -tulnp
```

This command shows services listening on TCP and UDP ports.

### Check a specific port

```bash
sudo ss -tulnp | grep :22
```

This checks whether a service is listening on port 22.

### Check whether a port is reachable

```bash
nc -zv 192.168.1.10 22
```

This checks whether port 22 is reachable on the given server.

Replace the IP address with your server's IP address.

## 8. How to Check Ports in Windows?

Open Command Prompt and run:

```cmd
netstat -ano
```

This shows network connections and listening ports.

To check a specific port:

```cmd
netstat -ano | findstr :3389
```

This checks connections or listening entries related to port 3389.

## 9. What is a Firewall?

A firewall controls incoming and outgoing network traffic.

It can allow or block connections based on rules.

For example:

- Port 22 allowed: SSH connections can pass through the firewall.
- Port 3389 blocked: RDP connections may not pass through the firewall.

Even if a service is running, a firewall can block access to its port.

## 10. Common Port Troubleshooting

Suppose you cannot connect to a Linux server using SSH.

Check the following:

1. Is the server reachable?
2. Is the SSH service running?
3. Is SSH listening on port 22?
4. Is the firewall allowing port 22?
5. Is any network firewall blocking the connection?

Useful commands:

```bash
ping 192.168.1.10
```

```bash
sudo systemctl status ssh
```

```bash
sudo ss -tulnp | grep :22
```

```bash
nc -zv 192.168.1.10 22
```

## 11. Common Interview Questions

**Q1. What is a network port?**

A network port is a number used to identify a particular service or application on a computer or server.

**Q2. What is the port number of SSH?**

SSH uses port 22 by default.

**Q3. What is the difference between HTTP and HTTPS?**

HTTP uses port 80 by default, while HTTPS uses port 443 by default. HTTPS protects communication using encryption.

**Q4. What is the difference between TCP and UDP?**

TCP provides reliable and ordered data delivery. UDP does not guarantee delivery or order, but it has less communication overhead.

**Q5. How do you check listening ports in Linux?**

We can use:

```bash
sudo ss -tulnp
```

**Q6. What happens if a required port is blocked?**

The application may not be able to communicate with the server.

**Q7. Can multiple services use the same port?**

Two services generally cannot listen on the same IP address, protocol and port combination at the same time.

## 12. Quick Revision

- IP Address identifies a device on an IP network.
- Port Number identifies a service or application.
- TCP provides reliable communication.
- UDP has lower communication overhead and does not guarantee delivery.
- SSH uses port 22.
- HTTP uses port 80.
- HTTPS uses port 443.
- DNS commonly uses port 53.
- Firewall controls network traffic.
- Linux command to check listening ports: `ss -tulnp`.
