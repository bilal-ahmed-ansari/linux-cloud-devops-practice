# MAC Address (Media Access Control Address)

## 1. What is a MAC Address?

MAC stands for **Media Access Control**.

A MAC address is a unique address assigned to a Network Interface Card (NIC). It is used to identify a device on a local network (LAN).

We can also call a MAC address:

- Physical Address
- Hardware Address
- BIA (Burned-In Address)

You can see the MAC address on your laptop, mobile phone, network card, switch, and router interfaces.

## 2. What is a Network Interface Card (NIC)?

NIC stands for **Network Interface Card**.

It is the hardware that allows a device to connect to a network.

There are different ways to connect a laptop to a network:

1. **Ethernet:** Using an Ethernet port (RJ45 connector) and network cable.
2. **Wi-Fi:** Using a wireless network connection.
3. **Bluetooth:** Bluetooth can also provide network connectivity through supported features like tethering.

Each network interface has its own MAC address.

For example:

- Ethernet adapter has one MAC address.
- Wi-Fi adapter has another MAC address.
- Bluetooth adapter can also have its own MAC address.

If we replace a physical network card, its hardware MAC address will normally be different.

## 3. MAC Address Size

A MAC address contains **48 bits (6 bytes)**.

Calculation:

- 1 byte = 8 bits
- 48 bits / 8 = 6 bytes

A MAC address is written using 12 hexadecimal characters.

For example:

`34:AB:CD:EF:69:49`

Here:

- 1 hexadecimal character = 4 bits
- 12 hexadecimal characters × 4 = 48 bits

## 4. MAC Address Structure

A MAC address is divided into two parts:

1. OUI (Organizationally Unique Identifier) – First 24 bits.
2. Device Identifier – Last 24 bits.

Example:

`34:AB:CD:EF:69:49`

| Part | Value | Meaning |
|---|---|---|
| OUI | 34:AB:CD | Identifies the registered manufacturer |
| Device Identifier | EF:69:49 | Identifies the network interface within the manufacturer's allocation |

The first 24 bits identify the manufacturer or organization that owns the registered OUI.

The remaining 24 bits are used to identify the network interface within that allocation.

**Note:** The manufacturer-specific part is not necessarily the same for every device. It is used to provide different addresses.

## 5. What is OUI?

OUI stands for **Organizationally Unique Identifier**.

It is the first 24 bits of a MAC address.

OUI helps identify the manufacturer of a network interface.

For example, the OUI can identify manufacturers such as:

- Cisco
- Intel
- Dell

The IEEE (Institute of Electrical and Electronics Engineers) manages MAC address allocations and assigns OUIs to organizations.

## 6. MAC Address Formats

A MAC address can be displayed in different formats.

For example:

**Format 1 – Colon-separated:**

`34:AB:CD:EF:69:49`

**Format 2 – Hyphen-separated:**

`34-AB-CD-EF-69-49`

**Format 3 – Cisco format:**

`34AB.CDEF.6949`

All three formats represent the same MAC address. Only the way of writing it is different.

## 7. MAC Address in Switches and Routers

**Switch:**

A network switch has its own MAC address for management, and its physical Ethernet interfaces also have MAC addresses.

A switch uses MAC addresses to forward Ethernet frames to the correct devices.

**Router:**

A router has different network interfaces, and each Ethernet interface generally has its own MAC address.

For example:

- GigabitEthernet 0/0
- GigabitEthernet 0/1

Each interface can have a different MAC address.

A router uses MAC addresses to communicate with devices on the local network.

## 8. How to Find a MAC Address in Windows

Follow these steps:

**Step 1:** Open Command Prompt (CMD).

**Step 2:** Run CMD as Administrator.

**Step 3:** Type the following command:

```bash
ipconfig /all
```

**Step 4:** Press Enter.

You will see network adapter details.

Look for:

`Physical Address`

Example:

```text
Ethernet adapter:

Description . . . . . : Intel Ethernet Connection
Physical Address . . . : 34-AB-CD-EF-69-49
IPv4 Address . . . . . : 192.168.1.10
```

The Physical Address shown here is the MAC address of that network adapter.

## 9. MAC Address vs IP Address

| MAC Address | IP Address |
|---|---|
| Used to identify a network interface on a local network | Used to identify a device or interface at the IP network layer |
| Works at Layer 2 (Data Link Layer) | Works at Layer 3 (Network Layer) |
| Usually assigned by the manufacturer or administrator | Assigned manually or through DHCP |
| 48 bits for a standard MAC-48 address | IPv4 is 32 bits and IPv6 is 128 bits |
| Example: 34:AB:CD:EF:69:49 | Example: 192.168.1.10 |

## 10. Important Points to Remember

- MAC stands for Media Access Control.
- MAC address is also called Physical Address or Hardware Address.
- A standard MAC-48 address contains 48 bits or 6 bytes.
- It is written using 12 hexadecimal characters.
- First 24 bits represent the OUI.
- Last 24 bits identify the network interface within the assigned address block.
- Every network interface can have its own MAC address.
- MAC addresses are used for communication within a local network.
- We can check the MAC address in Windows using `ipconfig /all`.
- A MAC address can be changed or spoofed through software, so it is not always permanently fixed.

