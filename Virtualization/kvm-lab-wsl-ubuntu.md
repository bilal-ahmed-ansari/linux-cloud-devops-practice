# KVM Installation on Ubuntu WSL

## 1. What is KVM?

KVM stands for Kernel-based Virtual Machine.

KVM is used to create and run virtual machines on Linux.

For example:

Suppose we have one physical computer. Using KVM, we can run multiple virtual machines on that computer.

We can create Linux or Windows virtual machines.

## 2. Lab Setup

I used the following setup for this lab:

- Computer: Windows Laptop
- Operating System: Ubuntu on WSL2
- Virtualization Tool: KVM
- Linux User: bilal

## 3. Install KVM Packages

First, I updated the Ubuntu packages.

```bash
sudo apt update
```

Then I tried to install KVM packages.

```bash
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients virtinst -y
```

**Error:** Package 'qemu-kvm' has no installation candidate.

**Solution:**

Ubuntu could not find the qemu-kvm package in its available package sources.

In simple words:

I asked Ubuntu to install qemu-kvm, but Ubuntu could not find an available package with that name.

Solution:

I used another package name, qemu-system-x86.

```bash
sudo apt install qemu-system-x86 libvirt-daemon-system libvirt-clients virtinst -y
```

## 4. Check Libvirt Version

I used this command to check the installed version of Libvirt.

```bash
virsh --version
```

## 5. Start Libvirt Service

First, I tried to check the service using:

```bash
sudo systemctl status libvirtd
```

**Error:** System has not been booted with systemd as init system.

**Solution:**

The systemctl command uses systemd to manage Linux services.

But in my WSL environment, systemd was not running as the main service manager.

In simple words:

I tried to check the Libvirt service using systemctl, but my WSL environment was not running systemd.

Solution:

I used the service command instead.

```bash
sudo service libvirtd start
```

To check the service status:

```bash
sudo service libvirtd status
```

## 6. Add User to Groups

I added my Linux user to two groups.

```bash
sudo usermod -aG libvirt bilal
```

```bash
sudo usermod -aG kvm bilal
```

**Why did I use these commands?**

These commands give my user access to Libvirt and KVM resources.

## 7. Check Virtual Machines

I used the following command to see all virtual machines.

```bash
virsh list --all
```

This command shows running and stopped virtual machines.

## 8. Useful Commands

| Command | Use |
|---|---|
| `virsh --version` | Check Libvirt version |
| `virsh list --all` | See all virtual machines |
| `virsh nodeinfo` | See CPU and memory information |
| `virsh version` | See version details |
| `sudo service libvirtd status` | Check Libvirt service |

## 9. What I Learned

1. KVM is used for virtualization in Linux.
2. QEMU helps run virtual machines.
3. Libvirt helps manage virtual machines.
4. Virsh is used to manage VMs through commands.
5. `usermod` is used to add a user to groups.
6. `service` is used to start and check Linux services.
7. I learned how to solve package installation and service errors.

## 10. Lab Status

I installed the required packages and started the Libvirt service in Ubuntu WSL.

**Note:** Installing KVM packages does not guarantee that virtual machines can run inside WSL2. Additional virtualization support may be required.
