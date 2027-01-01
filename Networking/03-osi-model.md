# OSI Model Explained
# OSI Model

## Introduction
- OSI means Open Systems Interconnection.
- Started in 1976.
- Created by ISO (International Organization for Standardization).
- Developed in 1986.
- It is a reference model.
- Practically, we have implemented the TCP/IP model.
- OSI model has 7 layers.

## Sender and Receiver
- On the sender side, data starts from Layer 7 (Application Layer) and goes down to Layer 1 (Physical Layer).
- On the receiver side, data starts from Layer 1 (Physical Layer) and goes up to Layer 7 (Application Layer).

## Example to Understand OSI Model
Consider a company having 7 employees.
Each employee has their own work to do.

### 7. Application Layer - Andy (CEO)
- Andy is the CEO. He understands French language.
- This layer provides an interface to the user.
- User will do the task here.
- Example apps: Gmail, where you send mail to others.
- Protocols: HTTP, FTP, Telnet

Andy said to Parvez, "I need to send 400 pages to another company (XYZ). Please send it now. In the evening, confirm with that company if the data is received or not."

Remaining layers are employees.

### 6. Presentation Layer - Parvez
- Parvez saw that all 400 pages are in French, but the other company is Indian.
- So Parvez converted French language to English language for all 400 pages.
- This layer decides how data needs to be presented.
- Example: Prof.txt, Prof.mp4 - using extension, we get to know how to present the file.
- Encryption and Decryption is done here.

Parvez transferred the task to Sameer.

### 5. Session Layer - Sameer
- Sameer called that company to check if the company is open or not, so he can send 400 pages to them.
- He told the person with the same post as him, "Please confirm to us in the evening if the document is received."
- This is an end-to-end layer.
- The process goes on until it reaches the receiver's session layer.
- If anything is lost in between, you will get to know here.

Sameer transferred the task to Tanveer.

### 4. Transport Layer - Tanveer
- As 400 pages are important, Tanveer divided 400 pages into 100 blocks / segments.
- He labelled those segments.
- He created segments because if he sends 400 pages directly and it gets lost, it will be a problem.
- Segmentation is done here.
- This layer provides connection between software layers and hardware layers.
- Port numbers are used here.
- 2 Protocols: TCP and UDP

Tanveer transferred the task to Naveen.

### 3. Network Layer - Naveen
- Naveen added "To" and "From" addresses on the packet.
- He told the driver, "Go in this direction and give those documents to that company."
- Naveen provides the route.
- Routers work here.
- IP address is used here: Source IP, Destination IP.
- Here we use Packet.

Naveen transferred the task to Dinesh.

### 2. Data Link Layer - Dinesh
- Dinesh saw that envelopes are open. As this is confidential, he put Fevicol and sealed it.
- Used for error detection and correction.
- Flow control is done here.
- MAC address is used here.
- Here we use Frames.

Dinesh transferred the task to Pavan.

### 1. Physical Layer - Pavan
- Pavan is a driver.
- He goes to that company and gives the document.
- Data is converted into bits and transmitted using wire medium.

## Receiver Side
In the other company:
1. Receptionist (Physical Layer) receives the data and informs the next department.
2. Data Link Layer checks if the envelope is sealed properly.
3. Network Layer checks if "To" and "From" addresses are correct.
4. Transport Layer counts the envelopes and arranges them in sequence order.
5. Session Layer calls Sameer to confirm.
6. Presentation Layer converts the language back.
7. Finally, the Boss (Application Layer) will read the data.
## 1. What is the OSI Model?

OSI stands for Open Systems Interconnection.

The OSI Model explains how two computers communicate with each other over a network.

It has 7 layers.

Each layer has a different job.

All 7 layers work together to send and receive data.

### Why Do We Need the OSI Model?

Suppose you want to open a website on your laptop.

Your laptop needs to send a request to another computer (server).

The OSI Model helps us understand how this request travels through different layers.

It also helps IT Support Engineers find network problems.

For example:
- Is the network cable connected?
- Is the IP address correct?
- Is the server reachable?
- Is the correct port open?
- Is the application working?

Each question can help us check a different part of network communication.

---

## 2. Seven Layers of the OSI Model

The OSI Model has 7 layers.

1. Physical Layer
2. Data Link Layer
3. Network Layer
4. Transport Layer
5. Session Layer
6. Presentation Layer
7. Application Layer

Let's understand each layer one by one.

---

## Layer 1 - Physical Layer

### What is the Physical Layer?

The Physical Layer is the first layer of the OSI Model.

It deals with physical network connections.

It sends data using electrical signals, light signals or radio signals.

### What does it do?

- Sends signals through network cables.
- Handles physical connections.
- Connects devices using network cables or Wi-Fi.
- Helps move raw bits (0s and 1s).

### Examples:

- Ethernet cable
- Fiber cable
- Network connector
- Hub
- Wi-Fi radio signals

### Simple Example:

Suppose your laptop is connected to a Switch using a network cable.

If the cable is damaged or disconnected, the network connection may stop working.

This is a Physical Layer problem.

### How to Troubleshoot?

- Check the network cable.
- Check the cable connection.
- Check the Switch port light.
- Try another working cable if required.

**Remember:** Physical Layer = Cables, connections and signals.

---

## Layer 2 - Data Link Layer

### What is the Data Link Layer?

The Data Link Layer is the second layer of the OSI Model.

It helps devices communicate with each other on the same local network.

It uses MAC addresses to identify network interfaces.

### What does it do?

- Uses MAC addresses.
- Sends data between devices on the same local network.
- Creates and receives frames.
- Checks for transmission errors using frame checks.

### What is a MAC Address?

A MAC Address is an address assigned to a network interface.

Example:

00:1A:2B:3C:4D:5E

### What is a Frame?

At this layer, data is handled in small units called Frames.

A Frame contains information such as source and destination MAC addresses.

### Example:

Suppose your laptop and printer are connected to the same Switch.

Your laptop wants to send a document to the printer.

The Switch uses MAC addresses to send the data to the correct device.

### How to Troubleshoot?

- Check the network connection.
- Check the MAC address.
- Check the Switch port.
- Check whether the device is connected to the correct network.

**Remember:** Data Link Layer = MAC Address and Frames.

---

## Layer 3 - Network Layer

### What is the Network Layer?

The Network Layer is the third layer of the OSI Model.

It helps data travel from one network to another.

It uses IP addresses to identify the source and destination.

### What does it do?

- Uses IP addresses.
- Finds the path for data.
- Sends data between different networks.
- Works with Routers.

### What is an IP Address?

An IP Address is a number given to a device on a network.

Example:

192.168.1.10

### What is a Packet?

At this layer, data is handled in small units called Packets.

A Packet contains source and destination IP addresses.

### Example:

Suppose your laptop is in your office network and you want to connect to a server in another network.

Your Router checks the destination IP address and sends the data towards the correct network.

### How to Troubleshoot?

- Check the IP address.
- Check the Subnet Mask.
- Check the Default Gateway.
- Use the ping command.
- Check Router connectivity.

**Remember:** Network Layer = IP Address and Routing.

---

## Layer 4 - Transport Layer

### What is the Transport Layer?

The Transport Layer is the fourth layer of the OSI Model.

It helps deliver data between applications running on different computers.

It uses TCP and UDP.

### What does it do?

- Sends data between applications.
- Uses Port Numbers.
- Breaks data into smaller parts when needed.
- Helps with reliable delivery when using TCP.

### What is TCP?

TCP stands for Transmission Control Protocol.

TCP checks whether data is delivered correctly.

If some data is missing, TCP can send it again.

Example:

When downloading a file, we want all the data to arrive correctly.

### What is UDP?

UDP stands for User Datagram Protocol.

UDP sends data without waiting for delivery confirmation.

It is useful for applications that need fast communication.

Example:

Live video calls and online gaming.

### What is a Port?

A Port is a number used to identify a service or application.

Examples:

- Port 22 = SSH
- Port 80 = HTTP
- Port 443 = HTTPS

### How to Troubleshoot?

- Check whether the correct port is open.
- Check whether the required service is running.
- Check Firewall rules.
- Use the ss command to check listening ports.

**Remember:** Transport Layer = TCP, UDP and Port Numbers.

---

## Layer 5 - Session Layer

### What is the Session Layer?

The Session Layer is the fifth layer of the OSI Model.

It helps start, manage and end communication sessions between applications.

### What does it do?

- Starts communication sessions.
- Manages active sessions.
- Helps continue communication.
- Ends sessions when communication is finished.

### Simple Example:

Suppose you log in to an application.

You start a communication session with that application.

The Session Layer represents the functions used to manage that communication.

### How to Understand It?

Think of a phone call.

- First, you start the call.
- Then, you talk.
- Finally, you end the call.

This is a simple way to understand session management.

**Remember:** Session Layer = Starts, manages and ends sessions.

---

## Layer 6 - Presentation Layer

### What is the Presentation Layer?

The Presentation Layer is the sixth layer of the OSI Model.

It prepares data so the receiving computer can understand it.

### What does it do?

- Converts data into the required format.
- Handles data encryption.
- Handles data decryption.
- Handles data compression.

### Simple Example:

Suppose you send a file to another computer.

The data may need to be converted into a format that the receiving application can understand.

Encryption also helps protect data from being read by unauthorized people.

### Examples:

- JPEG
- PNG
- UTF-8
- Data encryption formats

**Remember:** Presentation Layer = Data Format, Encryption and Compression.

---

## Layer 7 - Application Layer

### What is the Application Layer?

The Application Layer is the seventh and last layer of the OSI Model.

It is closest to the user.

It provides network services to applications.

### What does it do?

It helps applications communicate over a network.

### Examples:

- HTTP - Used to open websites.
- HTTPS - Used to open secure websites.
- DNS - Helps find the IP address of a website.
- FTP - Used to transfer files.
- SSH - Used to connect to Linux servers remotely.

### Simple Example:

Suppose you open Google Chrome and visit a website.

Your browser uses HTTP or HTTPS to communicate with the website server.

The Application Layer provides the network services used by the browser.

### How to Troubleshoot?

- Check whether the application is working.
- Check the website address.
- Check DNS.
- Check the required network service.

**Remember:** Application Layer = Network Services Used by Applications.

---

## 3. How Does the OSI Model Work?

Let's understand with a real-life example.

Suppose you open a website on your laptop.

### Step 1: Application Layer

You enter a website address in your browser.

The browser prepares a request to access the website.

### Step 2: Presentation Layer

The data is prepared in the required format.

Encryption may be used to protect the data.

### Step 3: Session Layer

Communication between your laptop and the other computer is managed.

### Step 4: Transport Layer

TCP helps deliver the data correctly.

It also uses port numbers to identify the application.

For HTTPS, the default TCP port is 443.

### Step 5: Network Layer

IP addresses are used to send the data towards the destination.

Routers help send the data between networks.

### Step 6: Data Link Layer

The data is prepared into Frames for the local network.

MAC addresses are used for local delivery.

### Step 7: Physical Layer

The data is sent as signals through a network cable, fiber or Wi-Fi.

The request travels through the network and reaches the destination server.

### What Happens When the Server Sends a Reply?

The server sends a response back to your laptop.

The response is received through the network.

The data is processed through the layers so your browser can understand it.

Finally, the website appears on your laptop screen.

---

## 4. What is Encapsulation?

Encapsulation means adding information to data when it moves from the top layer to the bottom layer.

Each layer adds its own information where required.

Simple flow:

Application Data → Segment → Packet → Frame → Bits

- Application Layer: Creates data.
- Transport Layer: Adds TCP or UDP information.
- Network Layer: Adds IP information.
- Data Link Layer: Adds MAC information.
- Physical Layer: Sends bits as signals.

When data reaches the receiving computer, the extra information is checked and removed layer by layer.

This process is called Decapsulation.

---

## 5. OSI Model and Network Devices

| Layer | Name | Example |
|---|---|---|
| 7 | Application | HTTP, DNS, SSH |
| 6 | Presentation | Encryption, Data Format |
| 5 | Session | Session Management |
| 4 | Transport | TCP, UDP |
| 3 | Network | Router, IP |
| 2 | Data Link | Switch, MAC |
| 1 | Physical | Cables, Hub |

Note: This table shows common examples. Some devices and protocols can work across multiple layers.

---

## 6. How Does the OSI Model Help in IT Support?

The OSI Model helps us find network problems step by step.

For example, if a user cannot access a website:

1. Check the network cable or Wi-Fi.
2. Check the local network connection.
3. Check the IP address and Default Gateway.
4. Check whether the required port is open.
5. Check DNS and application connectivity.

This makes troubleshooting easier.

---

## 7. Common Interview Questions

**Q1. What is the OSI Model?**

The OSI Model explains how two computers communicate over a network. It has 7 layers.

**Q2. How many layers are there in the OSI Model?**

There are 7 layers.

**Q3. Which layer uses MAC addresses?**

Data Link Layer (Layer 2).

**Q4. Which layer uses IP addresses?**

Network Layer (Layer 3).

**Q5. Which layer uses TCP and UDP?**

Transport Layer (Layer 4).

**Q6. Which layer is closest to the user?**

Application Layer (Layer 7).

**Q7. Which layer deals with cables and signals?**

Physical Layer (Layer 1).

**Q8. What is Encapsulation?**

Encapsulation means adding information to data as it moves from the top layer to the bottom layer.

**Q9. What is Decapsulation?**

Decapsulation means checking and removing the added information when data reaches the receiving computer.

**Q10. Why is the OSI Model important?**

It helps us understand network communication and find network problems easily.

---

## 8. Quick Revision

- Layer 1 - Physical - Cables and Signals.
- Layer 2 - Data Link - MAC Address.
- Layer 3 - Network - IP Address.
- Layer 4 - Transport - TCP, UDP and Ports.
- Layer 5 - Session - Manages Sessions.
- Layer 6 - Presentation - Data Format and Encryption.
- Layer 7 - Application - Network Services.
