# Virtualization Basics

## 1. What is Virtualization?

Virtualization means creating multiple virtual computers using one physical computer or server.

### Simple Example

Imagine you have one big house with 10 rooms.

You give each room to a different person.

Each person has their own room and uses it separately, but all 10 rooms are inside the same house.

Virtualization works in a similar way.

Imagine you have one powerful physical server.

Using virtualization, you can create 10 Virtual Machines (VMs) inside that server.

Each VM works like a separate computer.

**In simple words:** Virtualization means creating multiple virtual computers on one physical computer.

## 2. Why Do We Need Virtualization?

Before virtualization, companies needed separate physical servers for different tasks.

For example:

- One server for hosting a website.
- One server for email.
- One server for storing files.
- One server for applications.

Companies had to buy many physical servers.

This increased hardware costs, electricity usage, and maintenance.

Virtualization helps solve this problem.

Now, companies can use one powerful physical server and create multiple VMs on it.

## 3. Advantages of Virtualization

### 1. Saves Money

Instead of buying 10 physical servers, a company can create 10 VMs on one powerful physical server.

This reduces hardware costs, electricity usage, and physical space.

### 2. Easy Testing

Suppose you want to test a new Linux operating system.

You can create a VM, install Linux, and test it.

If something goes wrong, you can delete the VM without affecting your main computer.

This is also useful for learning and practicing Linux at home.

### 3. Snapshot

A snapshot saves the current state of a Virtual Machine.

Suppose you are testing something on a Linux VM.

Before making changes, you take a snapshot.

If something goes wrong, you can restore the VM to its previous state.

### 4. Isolation

Each VM works separately from other VMs.

For example, if one VM has a problem, other VMs can continue working.

However, if the physical host server fails, all VMs running on that host may be affected.

## 4. Real-Life Example

Imagine one physical server running 4 Virtual Machines:

- VM 1 – Web Server
- VM 2 – Database Server
- VM 3 – File Server
- VM 4 – Application Server

All four VMs run on the same physical server.

Each VM can have its own operating system and applications.

## 5. Easy Way to Remember

**Virtualization = Running multiple virtual computers on one physical computer.**

## 6. Interview Answer

Virtualization is a technology that allows us to create multiple Virtual Machines on a single physical server.

Each VM works like a separate computer and can run its own operating system.

Virtualization helps companies save hardware costs, improve resource utilization, and create separate environments for testing and production.
