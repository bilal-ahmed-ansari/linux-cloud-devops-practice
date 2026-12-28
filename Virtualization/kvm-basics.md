# KVM (Kernel-based Virtual Machine)

## 1. What is KVM?

KVM stands for **Kernel-based Virtual Machine**.

KVM is a virtualization technology in Linux.

It allows us to create multiple Virtual Machines (VMs) on one physical server.

### Simple Example

Imagine you have one powerful server with 64 GB RAM.

Instead of buying 10 different physical computers, you can create 10 Virtual Machines on that one server.

Each VM works like a separate computer.

This is what KVM does.

**In simple words:** KVM allows us to run multiple virtual computers on one physical Linux server.

## 2. How Does KVM Work?

Imagine you have one physical server with Linux installed.

- **Host:** The physical server where Linux and KVM are running.
- **Guest:** The Virtual Machine created inside the host.

You can install different operating systems inside guest VMs, such as:

- Linux
- Windows

### Simple Example

One physical server can run:

- VM 1 – Rocky Linux
- VM 2 – Ubuntu
- VM 3 – Windows Server

All these VMs run on the same physical server.

## 3. Advantages of KVM

### 1. Open Source
KVM is open-source software and is available as part of the Linux kernel.

### 2. Good Performance
KVM runs efficiently and fast because it directly create VM inside Linux physical server and there is no extra software layer in between.

### 3. Saves Money
We can run multiple VMs on one physical server instead of buying separate physical servers.

This saves hardware costs, electricity, and space.

### 4. Used in Cloud Computing
KVM is used in many virtualization and cloud infrastructure environments.

Learning KVM is useful for Linux System Administration and Cloud Computing.

## 4. Disadvantages of KVM

### 1. Requires Linux
KVM runs on Linux hosts. It is not a native Windows hypervisor.

### 2. Learning Takes Time
Beginners may need time to learn KVM commands in order to operate.

### 3. Support
KVM is open source, so community support is available. For professional enterprise support, companies can use vendors such as Red Hat.

## 5. What is the Difference Between Host and Guest?

| Host | Guest |
|---|---|
| Physical machine running the virtualization platform. | Virtual machine created on the host. |
| Provides CPU, RAM, and storage. | Uses the host's resources. |
| Runs Linux with KVM. | Can run Linux or Windows. |

## 6. Easy Way to Remember

**KVM = Create and run multiple Virtual Machines on one physical Linux server.**

## Interview Answer

KVM stands for Kernel-based Virtual Machine.

It is a Linux virtualization technology that allows us to create and run multiple Virtual Machines on a single physical server.

We can run different operating systems, such as Linux and Windows, inside these Virtual Machines.

KVM helps improve hardware utilization and reduce infrastructure costs.
