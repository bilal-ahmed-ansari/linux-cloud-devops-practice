# Hypervisor Basics

## 1. What is a Hypervisor?

A Hypervisor is software that creates and manages Virtual Machines (VMs).

It manages the server's CPU, RAM, and storage of main machine and gives them to different VMs as needed.

### Simple Example

Imagine you have one big house with 10 rooms.

There is a manager who manages all 10 rooms.

The manager decides:

- Who gets which room.
- How much electricity each room can use.
- How much water each room can use.

A Hypervisor works in a similar way.

Imagine you have one powerful physical server with 10 VMs.

The Hypervisor manages the resources of these VMs.

For example:

- How much RAM each VM gets.
- How much CPU each VM gets.
- How much storage each VM gets.

**In simple words:** A Hypervisor is software that creates and manages Virtual Machines.

## 2. Types of Hypervisors

There are two main types of Hypervisors:

1. Type 1 Hypervisor
2. Type 2 Hypervisor

## 3. Type 1 Hypervisor (Bare-Metal Hypervisor)

A Type 1 Hypervisor runs directly on the physical server hardware.

It does not need a general-purpose operating system like Windows or Linux underneath it.

Virtual Machines run on top of the Hypervisor.

### Simple Example

Imagine you have a physical server.

First, you install a Type 1 Hypervisor.

Then, you create multiple Virtual Machines on it.

### Examples

- VMware ESXi
- Microsoft Hyper-V
- KVM
- Proxmox VE (uses KVM for virtualization)

### Advantages

- Good performance.
- Suitable for enterprise environments.
- Manages multiple Virtual Machines.

## 4. Type 2 Hypervisor (Hosted Hypervisor)

A Type 2 Hypervisor runs like an application on an existing operating system.

First, you install Windows or Linux on your computer.

Then, you install Hypervisor software.

After that, you create Virtual Machines inside it.

### Simple Example

Imagine your laptop has Windows installed.

You install VirtualBox on Windows.

Now you can create an Ubuntu VM inside VirtualBox.

### Examples

- Oracle VirtualBox
- VMware Workstation

### Advantages

- Easy to install.
- Good for learning and practice.
- Useful for testing different operating systems.

## 5. Difference Between Type 1 and Type 2 Hypervisor

| Type 1 Hypervisor | Type 2 Hypervisor |
|---|---|
| Runs directly on physical hardware. | Runs on an existing operating system. |
| Commonly used in servers and data centers. | Commonly used on personal computers. |
| Suitable for enterprise virtualization. | Suitable for learning and testing. |
| Example: VMware ESXi. | Example: VirtualBox. |

## 6. Easy Way to Remember

**Type 1:** Hardware → Hypervisor → Virtual Machines.

**Type 2:** Hardware → Windows/Linux → Hypervisor → Virtual Machines.

## 7. Interview Answer

A Hypervisor is software used to create and manage Virtual Machines.

There are two types of Hypervisors.

Type 1 runs directly on physical hardware. Examples are VMware ESXi and Microsoft Hyper-V.

Type 2 runs on an existing operating system. Examples are VirtualBox and VMware Workstation.

Type 1 is commonly used in data centers, while Type 2 is commonly used for learning and testing.
