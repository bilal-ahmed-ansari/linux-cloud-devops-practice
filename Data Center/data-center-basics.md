# Data Center Basics

## 1. What is a Data Center?

A Data Center is a big room.

Many servers are kept in this room.

These servers store data and run applications.

Servers usually work 24 hours a day.

If a server stops working, users may face problems.

## 2. What is a Rack?

A Rack is a big metal cupboard.

We keep servers inside the Rack.

It keeps servers in one place and makes them easy to manage.

## 3. What is Mounting and Unmounting?

**Mounting:**

Mounting means putting a server inside the Rack and fixing it properly.

**Unmounting:**

Unmounting means taking a server out of the Rack.

Before removing a server:
- Shut down the server.
- Remove all connected cables.
- Put labels on cables.
- Carefully take the server out.

Cable labels help us remember where each cable was connected.

## 4. What is a PDU?

PDU stands for Power Distribution Unit.

A PDU gives electricity to servers inside a Rack.

It works like a home power board.

We connect server power cables to the PDU.

## 5. What is a UPS?

UPS stands for Uninterruptible Power Supply.

A UPS gives backup power when electricity goes off.

It helps servers keep running for some time.

It works like an inverter at home.

## 6. What is a Lease Line?

A Lease Line is a special internet connection used by companies.

It helps the company connect to the internet and other networks.

It provides a stable network connection.

## 7. What is a Router?

A Router connects different networks.

It sends data from one network to another.

For example, it helps a company network connect to the internet.

A Router works like a person who shows the correct way.

## 8. What is a Firewall?

A Firewall protects a network.

It checks incoming and outgoing network traffic.

If a connection is allowed, it lets it pass.

If a connection is not allowed, it blocks it.

Example:

- Port 22 is used for SSH.
- Port 443 is used for HTTPS websites.

If SSH is not working, we should check whether Port 22 is allowed.

## 9. What is a Switch?

A Switch connects many devices.

For example, we can connect multiple servers to one Switch.

A Switch usually has 24 or 48 ports.

Each server gets a network connection from the Switch.

Common light indications:

- Green light: Connection is usually working.
- Blinking light: Data is moving.
- No light: Check the cable and connection.

## 10. What is a VPN?

VPN stands for Virtual Private Network.

VPN helps us connect to the company network from home.

For example, we can access company servers while working from home.

It provides a secure connection.

## 11. What is a Jump Server?

A Jump Server is a middle server.

First, we connect to the Jump Server.

Then, we connect to another server from there.

It works like a main gate to enter other servers.

## 12. What is SSH?

SSH stands for Secure Shell.

SSH helps us connect to a Linux server from another computer.

We can run Linux commands using SSH.

Default SSH port is 22.

## 13. What are FTP, SFTP and NFS?

**FTP:**

FTP is used to send files from one computer to another.

Default port is 21.

Normal FTP is not secure.

**SFTP:**

SFTP is also used to send files.

But it sends files securely.

It works using SSH.

Default port is 22.

**NFS:**

NFS is used to share folders between Linux servers.

Many servers can use the same shared folder.

## 14. What are Server LED Lights?

Servers have small lights on them.

These lights help us check server status.

- Green: Usually means normal working.
- Orange: May show a warning or problem.
- No light: Check power and cables.
- Blinking: May show activity.

The meaning can change depending on the server model.

## 15. What is RAM Reseating?

RAM is a part inside a computer or server.

It helps the server run programs.

Sometimes RAM may not be connected properly.

Reseating means taking RAM out and putting it back properly.

This is called RAM reseating.

We should follow the correct server safety procedure before doing this.

## 16. What are iLO and iDRAC?

iLO is used in HPE servers.

iDRAC is used in Dell servers.

Both help us manage servers remotely.

Using iLO or iDRAC, we can:

- Turn the server ON or OFF.
- Check server hardware.
- See hardware problems.
- Open the server screen remotely.

We can use them even when the main operating system is not working.

## 17. What is KVM Console?

KVM stands for Keyboard, Video and Mouse.

KVM Console helps us see the server screen remotely.

For example, if SSH is not working, we can open KVM Console and check the server screen.

We can also troubleshoot boot problems.

## 18. What is Monitoring?

Monitoring means checking server health regularly.

We check:

- CPU usage
- RAM usage
- Disk space
- Network connection
- Server status

Monitoring helps us find problems early.

## 19. What is Ticketing?

Ticketing means creating a record of a problem.

For example, a user creates a ticket in Jira when something is not working.

The support team checks the problem and fixes it.

After fixing the problem, we update and close the ticket.

We should complete the work within the SLA time.

## 20. How Does a Data Center Network Work?

Let's understand a simple network connection:

My Laptop → Lease Line → Router → Firewall → Switch → Server

- Lease Line: Gives network connection.
- Router: Sends data in the correct direction.
- Firewall: Checks and blocks unwanted connections.
- Switch: Connects many devices.
- Server: Does the actual work.

## 21. Interview Question: What Will You Do If a Server Is Down?

**Answer:**

First, I will check the server using the ping command.

Then, I will try to connect using SSH.

If ping is working but SSH is not working, I will check the SSH service, network port and firewall.

If ping is also not working, I will check the network connection.

I will ask the onsite team to check the server power, cables and LED lights.

I can also use iLO or iDRAC to check the server.

After fixing the problem, I will check the server again.

Finally, I will update the Jira ticket with the solution and close it after confirmation.
