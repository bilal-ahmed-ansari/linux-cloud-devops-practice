# DNS (Domain Name System)

## 1. What is DNS?

DNS stands for Domain Name System.

DNS is like a phone book of the internet.

It converts a website name into an IP address.

For example:

When I type `facebook.com` in my browser, DNS helps find the IP address of that website.

Computers use IP addresses to communicate with other devices over a network.

**Simple meaning:**

DNS = Website Name to IP Address.

This process is called **DNS Resolution**.

## 2. How Does DNS Work?

Let's understand with an example of YouTube.

### Step 1: Type Website Name

I open my browser and type:

`youtube.com`

### Step 2: Laptop Asks DNS Server

My laptop asks the DNS server:

"What is the IP address of youtube.com?"

### Step 3: DNS Checks the Record

The DNS server checks its available records or cache to find the IP address.

If the answer is not available in its cache, it may contact other DNS servers to find it.

### Step 4: DNS Sends the IP Address

The DNS server returns the IP address to my laptop.

### Step 5: Website Opens

Now my laptop uses that IP address to connect to the YouTube server.

The browser receives the website data, and YouTube opens on my screen.

## 3. Why Do We Need DNS?

Imagine if DNS did not exist.

We would need to remember the IP address of every website.

For example:

- facebook.com → IP address
- youtube.com → IP address
- google.com → IP address

Remembering so many IP addresses would be difficult.

That's why DNS is important.

It makes browsing easy because we can use website names instead of remembering IP addresses.

## 4. What is DNS Resolution?

DNS Resolution is the process of converting a domain name into an IP address.

Example:

`google.com → IP Address`

When we type a website name, DNS helps our computer find the correct IP address.

## 5. Common DNS Record Types

| DNS Record | Simple Meaning |
|---|---|
| A Record | Points a domain name to an IPv4 address. |
| AAAA Record | Points a domain name to an IPv6 address. |
| CNAME | Points one domain name to another domain name. |
| MX | Tells where email should be delivered. |
| NS | Tells which DNS servers manage a domain. |
| PTR | Used for reverse DNS lookup (IP to name). |
| TXT | Stores text information, often used for domain verification and email security. |

## 6. Common DNS Port

- Port 53 UDP: Normally used for DNS queries.
- Port 53 TCP: Used for some DNS operations and larger responses.

## 7. Basic DNS Troubleshooting Commands

### Windows

Check DNS resolution:

`nslookup google.com`

Clear DNS cache:

`ipconfig /flushdns`

Display DNS cache:

`ipconfig /displaydns`

### Linux

Check DNS resolution:

`nslookup google.com`

Another command:

`dig google.com`

Check DNS configuration:

`cat /etc/resolv.conf`

## 8. DNS Interview Question

**Q: What is DNS?**

Answer:

DNS stands for Domain Name System. It works like a phone book of the internet. It converts domain names like google.com into IP addresses so that computers can find and communicate with the correct servers.

## 9. What I Learned

I learned that DNS converts website names into IP addresses. I also understood how DNS resolution works, common DNS records, port 53 and basic DNS troubleshooting commands.
