# How Website and VPN Work

## 1. How Does a Website Open? (Facebook Example)

When I type `facebook.com` in my browser, several things happen in the background.

### Step 1: I Type a Website Name

I open my browser and type `facebook.com`.

Computers do not directly understand website names. They need an IP address to find the correct server.

### Step 2: DNS Finds the IP Address

My laptop asks the DNS server:

"What is the IP address of facebook.com?"

The DNS server finds the IP address and sends it back.

DNS works like a phone contact list. It converts a website name into an IP address.

### Step 3: My Laptop Sends Data to the Router

Now my laptop prepares data and adds important information:

- Destination IP address: Where the data needs to go.
- Port number: Which service I want to access.
- Port 443: Used for HTTPS (secure websites).
- Port 80: Used for HTTP websites.

My laptop sends this data to the home router through Wi-Fi or a network cable.

### Step 4: Router Sends Data to the Internet

The router checks where the data needs to go.

If the destination is outside my home network, the router forwards the data to the internet through the ISP (Internet Service Provider).

### Step 5: Data Reaches the Facebook Data Center

The data travels through different routers on the internet and reaches Facebook's infrastructure.

- **Firewall:** Checks network traffic and allows or blocks connections based on security rules.
- **Switch:** Connects devices and servers inside the network.
- **Server:** Processes the request and provides the website content.

### Step 6: Server Sends Data Back

The Facebook server processes my request and sends the required website data back to my laptop.

My browser receives the data and displays the Facebook page on my screen.

**Simple flow:**

`Laptop → Router → Internet → Facebook Infrastructure → Server → Laptop`

---

## 2. How Do I Connect to a Company Machine Using VPN?

Suppose I am working from home and want to connect to a company Linux machine.

### Step 1: Connect to VPN

First, I connect to the company VPN from my laptop.

VPN creates an encrypted tunnel between my laptop and the company network.

This helps protect my data while it travels through the internet.

### Step 2: Enter the Company Machine IP

After connecting to VPN, I enter the company machine's IP address.

Example:

`10.10.5.20`

This is a private IP address used inside a network.

### Step 3: Data Reaches the Company Firewall

My data travels through my home router and internet connection to the company VPN gateway or firewall.

The company firewall checks the VPN connection and applies security rules.

### Step 4: Connect to the Jump Server

After VPN access is established, I connect to the jump server.

A jump server is a machine used as a secure entry point to access other company machines.

### Step 5: Connect to the Linux Server

From the jump server, I connect to the required Linux machine using SSH.

- SSH stands for Secure Shell.
- SSH is used to connect to remote Linux machines.
- Default SSH port is 22.

Now I can perform my Linux administration work.

**Simple flow:**

`Laptop → VPN → Home Router → Internet → Company VPN Gateway → Jump Server → Linux Server`

---

## 3. Difference Between Website Access and VPN Access

| Website Access | VPN Access |
|---|---|
| Used to open websites. | Used to access a private company network. |
| DNS finds the website IP address. | VPN creates an encrypted connection. |
| Uses HTTP or HTTPS. | Can provide access to SSH, RDP and internal services. |
| Example: facebook.com | Example: Company Linux server |

---

## 4. OSI Model - How Data Travels

The OSI model has 7 layers. Here are four important concepts to understand how network communication works.

1. **Application Layer:** This is where applications like browsers and SSH clients work.
2. **Transport Layer:** Uses TCP or UDP and manages port numbers, such as 443 and 22.
3. **Network Layer:** Uses IP addresses to send data to the correct destination.
4. **Physical Layer:** Data travels through Wi-Fi signals, network cables and other physical connections.

Note: The OSI model actually has 7 layers. These are four selected layers to understand the basic flow.

---

## 5. Important Network Terms

- **IP Address:** A unique network address used to identify a device.
- **DNS:** Converts website names into IP addresses.
- **Router:** Connects different networks and forwards data.
- **Switch:** Connects devices within a local network.
- **Firewall:** Protects a network by allowing or blocking traffic.
- **VPN:** Creates an encrypted connection over a network.
- **Jump Server:** A secure entry point used to access other servers.
- **SSH:** A secure protocol used to connect to remote Linux machines.
- **Data Center:** A facility that contains servers, networking devices, storage and other IT infrastructure.

## 6. What I Learned

I learned how a website request travels from my laptop to a data center and how a company employee connects to an internal Linux server using VPN and SSH.

I also understood the basic roles of DNS, routers, switches, firewalls and servers.
