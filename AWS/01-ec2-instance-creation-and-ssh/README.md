# Create an AWS EC2 Instance and Connect Using WSL

## 1. What is AWS EC2?

**EC2 stands for Elastic Compute Cloud.**

EC2 is a service provided by AWS that allows us to create virtual machines (VMs) in the cloud.

Think about your personal computer.

It has:
- CPU
- RAM
- Storage
- Operating System

An EC2 instance is also a computer, but it runs on AWS cloud instead of your home computer.

We can create a Linux server using EC2 and access it from anywhere through the internet (with proper network access).

## 2. What is WSL?

**WSL stands for Windows Subsystem for Linux.**

WSL allows us to run Linux inside Windows without installing a separate Linux operating system.

For example:

- Windows = Your main operating system.
- WSL Ubuntu = Linux terminal inside Windows.
- AWS EC2 = Remote Linux server running in the cloud.

We can use WSL Ubuntu to connect to our AWS EC2 instance.

## 3. What is SSH?

**SSH stands for Secure Shell.**

SSH is used to connect securely to another computer over a network.

For example:

You are sitting at home and your Linux server is running on AWS.

Using SSH, you can connect to that AWS server from your WSL Ubuntu terminal.

**Remember:**

SSH = Secure connection to a remote Linux server.

## 4. What Do We Need Before Connecting?

Before connecting to EC2, we need:

1. An AWS account.
2. An EC2 instance.
3. A Linux operating system (Ubuntu).
4. A Key Pair (.pem file).
5. Public IPv4 address of EC2.
6. WSL with Ubuntu installed.
7. SSH access allowed in the EC2 Security Group.

## 5. Step-by-Step: Create an EC2 Instance

### Step 1: Login to AWS

1. Open AWS Management Console.
2. Search for EC2.
3. Open the EC2 service.
4. Click on Launch Instance.

### Step 2: Enter Instance Name

Give your instance a name.

Example:

```text
linux-server
```

### Step 3: Select Operating System

Choose Ubuntu as the operating system.

For example:

```text
Ubuntu Server
```

### Step 4: Select Instance Type

Choose an instance type according to your lab requirements.

Example:

```text
t2.micro
```

Check current Free Tier eligibility and pricing before launching.

### Step 5: Create a Key Pair

A Key Pair helps us securely connect to the EC2 instance.

1. Click Create new key pair.
2. Enter a key pair name.
3. Select `.pem` format.
4. Download the key file.

Example:

```text
my-ec2-key.pem
```

**Important:** Keep this file safe. Never share your private key with anyone or upload it to GitHub.

### Step 6: Configure Security Group

A Security Group works like a security guard for your EC2 instance.

It controls which network connections are allowed.

For SSH access, add this rule:

| Setting | Value |
|---|---|
| Type | SSH |
| Protocol | TCP |
| Port | 22 |
| Source | My IP |

This allows SSH connections from your current public IP address.

### Step 7: Launch Instance

Click Launch Instance.

Wait until the instance is running and its status checks are passed.

Your EC2 Linux server is now ready.

## 6. Connect to EC2 Using WSL Ubuntu

Now we will connect our AWS Linux server from the WSL Ubuntu terminal.

### Step 1: Open WSL Ubuntu

Open Windows Terminal or PowerShell and launch Ubuntu.

### Step 2: Check SSH

Run:

```bash
ssh -V
```

This checks whether SSH is installed.

### Step 3: Copy the PEM File to WSL

Suppose your key file is downloaded in the Windows Downloads folder.

Copy it to your WSL home directory:

```bash
mkdir -p ~/.ssh
```

Now copy the key:

```bash
cp /mnt/c/Users/<WindowsUsername>/Downloads/my-ec2-key.pem ~/.ssh/
```

Replace `<WindowsUsername>` with your actual Windows username.

### Step 4: Set Key File Permissions

Run:

```bash
chmod 400 ~/.ssh/my-ec2-key.pem
```

This gives the owner read permission only.

SSH requires the private key file to be protected from access by other users.

### Step 5: Get EC2 Public IP

1. Open AWS Console.
2. Go to EC2.
3. Select Instances.
4. Click your running instance.
5. Copy its Public IPv4 address.

Example:

```text
13.234.XX.XX
```

Use your actual public IP address.

### Step 6: Connect Using SSH

For an Ubuntu EC2 instance, the default username is generally `ubuntu`.

Run:

```bash
ssh -i ~/.ssh/my-ec2-key.pem ubuntu@<EC2-Public-IP>
```

Replace `<EC2-Public-IP>` with your actual EC2 public IP.

Example:

```bash
ssh -i ~/.ssh/my-ec2-key.pem ubuntu@13.234.XX.XX
```

When connecting for the first time, SSH may ask:

```text
Are you sure you want to continue connecting?
```

Type:

```text
yes
```

If the connection is successful, you will enter the EC2 Ubuntu server.

## 7. Verify the EC2 Connection

After connecting, run these commands.

### Check Current User

```bash
whoami
```

Expected output:

```text
ubuntu
```

### Check Hostname

```bash
hostname
```

Displays the server hostname.

### Check Operating System

```bash
cat /etc/os-release
```

Displays Linux distribution information.

### Check IP Address

```bash
ip addr
```

Displays network interface information.

### Check Disk Space

```bash
df -h
```

Displays disk usage.

### Check Memory

```bash
free -h
```

Displays RAM usage.

## 8. How to Disconnect from EC2?

When your work is complete, run:

```bash
exit
```

This disconnects your SSH session and returns you to your local WSL Ubuntu terminal.

**Remember:**

- WSL Ubuntu = Your local Linux terminal.
- EC2 Ubuntu = Your remote Linux server.
- SSH = The secure connection between them.

## 9. Important Troubleshooting

### Error 1: Permission Denied (publickey)

Possible reasons:
- Wrong PEM file.
- Wrong SSH username.
- Incorrect key permissions.
- Wrong key pair selected during instance creation.

Check permissions:

```bash
chmod 400 ~/.ssh/my-ec2-key.pem
```

For Ubuntu, use `ubuntu` as the default SSH username.

### Error 2: Connection Timed Out

Possible reasons:
- EC2 instance is not running.
- Security Group does not allow SSH port 22.
- Your public IP is not allowed.
- Network connectivity issue.
- Instance does not have a reachable public IP.

Check your Security Group and network settings.

## 10. Important Security Points

- Never upload your `.pem` private key to GitHub.
- Allow SSH only from trusted IP addresses.
- Do not open port 22 to everyone unless there is a specific temporary testing requirement.
- Stop or terminate EC2 instances when they are no longer needed.
- Check AWS billing because EC2 resources may incur charges.

## Conclusion

In this practical, we created an Ubuntu EC2 instance on AWS and connected to it using WSL Ubuntu through SSH.

Now we can manage our remote Linux server using Linux commands from our local computer.

This is an important practical skill for Linux System Administration, AWS and DevOps.

---

**Topics Covered:**
- AWS EC2
- Virtual Machines
- WSL Ubuntu
- SSH Connection
- EC2 Key Pair
- PEM File Permissions
- Security Groups
- Linux Server Management
- Basic Troubleshooting
