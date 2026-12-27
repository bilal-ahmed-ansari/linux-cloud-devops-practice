# Linux Folder Structure

## 1. What is Linux Folder Structure?

In Linux, all files and folders are organised in a particular way.

Think about your school bag.

Inside your school bag, you have:
- Books
- Notebooks
- Pens
- Pencils

Everything has its own place.

Linux also keeps files and folders in different locations.

In Linux, everything starts from the **Root Directory (`/`)**.

Think of `/` as the main folder. All other folders are inside it or connected to it.

## 2. Linux Directory Structure

Let's look at the main Linux directories.

```text
/
├── home
├── root
├── etc
├── var
├── tmp
├── boot
├── usr
├── opt
├── dev
├── proc
├── sys
├── run
├── mnt
├── media
├── srv
├── bin
├── sbin
└── lib
```

## 3. Important Linux Directories

### 1. `/` - Root Directory

Think of this as your main house.

All other Linux directories are organised under this directory.

Example:

```bash
/
```

**Remember:** `/` is the starting point of the Linux directory structure.

### 2. `/home` - Normal Users' Files

Think of this as your personal bedroom.

Every normal user has their own place to keep personal files.

Example:

```bash
/home/bilal
```

Here, `bilal` is the username.

Your personal documents and files can be stored here.

### 3. `/root` - Administrator's Home

Think of this as a separate room for the main administrator.

The root user is the superuser (administrator) in Linux.

Example:

```bash
/root
```

**Remember:**

- `/` = Main directory.
- `/root` = Home directory of the root user.

Both are different.

### 4. `/etc` - Configuration Files

Think of this as your school's rulebook.

It contains settings that tell Linux how different things should work.

Examples:

```bash
/etc/passwd
/etc/hosts
/etc/ssh/sshd_config
```

For example, Linux user account information is stored in `/etc/passwd`.

### 5. `/var` - Changing Files

Think of this as your school notice board.

New information keeps getting added or changed.

Linux stores files that change frequently in `/var`.

For example:
- System logs
- Cache files
- Application data

Important location:

```bash
/var/log
```

This is where many Linux log files are stored.

### 6. `/tmp` - Temporary Files

Think of this as rough paper.

You use rough paper for temporary work and don't need to keep it forever.

Similarly, Linux applications use `/tmp` to store temporary files.

Example:

```bash
/tmp
```

Some temporary files may be deleted automatically during cleanup or reboot.

### 7. `/boot` - Boot Files

Think of this as the starting key of your computer.

When you switch on your computer, Linux needs some important files to start.

These files are stored in `/boot`.

Example:

```bash
/boot
```

It contains kernel and bootloader-related files.

### 8. `/usr` - Applications and Programs

Think of this as a cupboard where you keep your useful tools.

Linux stores many applications, commands and libraries here.

Example:

```bash
/usr/bin
/usr/lib
/usr/share
```

### 9. `/opt` - Extra Software

Think of this as a separate shelf for extra items.

Some third-party applications are installed here.

Example:

```bash
/opt
```

### 10. `/dev` - Device Files

Think of this as a list of connected devices.

Linux uses device files to communicate with hardware and other devices.

Examples:

```bash
/dev/sda
/dev/null
/dev/tty
```

For example, `/dev/sda` may represent a disk.

### 11. `/proc` - Running System Information

Think of this as a computer's information book.

It provides information about running processes and system resources.

Examples:

```bash
/proc/cpuinfo
/proc/meminfo
```

- `cpuinfo` = CPU information.
- `meminfo` = Memory information.

### 12. `/sys` - Hardware Information

Think of this as a place where Linux provides information about connected hardware and the kernel.

Example:

```bash
/sys
```

### 13. `/run` - Current Running Information

Think of this as a daily attendance register.

It stores temporary information about currently running services and processes.

Example:

```bash
/run
```

### 14. `/mnt` - Temporary Mount Location

Think of this as a temporary place where you connect an external storage device.

Linux administrators commonly use `/mnt` to mount another filesystem.

Example:

```bash
/mnt
```

### 15. `/media` - USB and External Devices

Think of this as a place where your computer connects USB drives and other removable devices.

Example:

```bash
/media
```

### 16. `/srv` - Service Data

Think of this as a storage room for services.

For example, a web server may store website-related data here.

Example:

```bash
/srv
```

### 17. `/bin` - Basic Commands

Think of this as a toolbox containing basic Linux commands.

Examples:

```bash
/bin/ls
/bin/cat
/bin/pwd
```

These commands help users work with files and directories.

### 18. `/sbin` - System Administration Commands

Think of this as a toolbox for the system administrator.

It contains important system administration commands.

Example:

```bash
/sbin
```

### 19. `/lib` - Important Libraries

Think of this as a support team.

Some programs need additional library files to work properly.

These shared libraries are stored in `/lib` and related library directories.

Example:

```bash
/lib
```

## 4. What are Symbolic Links?

Think about a shortcut on your Windows desktop.

When you click the shortcut, it takes you to the original application.

Linux also has something similar called a **Symbolic Link**.

Example:

```text
/bin  ->  /usr/bin
/sbin ->  /usr/sbin
/lib  ->  /usr/lib
```

This means `/bin` points to `/usr/bin`.

Many modern Linux distributions use this arrangement.

## 5. Practical Lab: Explore Linux Directories

Now let's check these folders in our Ubuntu terminal.

### Step 1: Check where you are

```bash
pwd
```

Shows your current location.

### Step 2: See all main directories

```bash
ls /
```

Shows the directories inside `/`.

### Step 3: Check user folders

```bash
ls /home
```

Shows normal users' home directories.

### Step 4: Check configuration files

```bash
ls /etc
```

Shows configuration files and folders.

### Step 5: Check log files

```bash
ls /var/log
```

Shows available system log files.

### Step 6: Check CPU information

```bash
cat /proc/cpuinfo
```

Displays CPU information.

### Step 7: Check memory information

```bash
cat /proc/meminfo
```

Displays memory information.

### Step 8: Check disk space

```bash
df -h
```

Shows disk space usage.

## 6. Quick Revision

| Directory | Easy Meaning |
|---|---|
| `/` | Main folder |
| `/home` | Normal users' personal files |
| `/root` | Administrator's home |
| `/etc` | System settings |
| `/var` | Logs and changing files |
| `/tmp` | Temporary files |
| `/boot` | Files needed to start Linux |
| `/usr` | Applications and commands |
| `/opt` | Extra applications |
| `/dev` | Device files |
| `/proc` | Running system information |
| `/sys` | Hardware and kernel information |
| `/run` | Current running information |
| `/mnt` | Temporary mount location |
| `/media` | USB and removable devices |
| `/srv` | Service data |
| `/bin` | Basic commands |
| `/sbin` | Administration commands |
| `/lib` | Shared libraries |

## Conclusion

Linux has different directories for different purposes.

For example:

- Want to check system settings? Go to `/etc`.
- Want to check system logs? Go to `/var/log`.
- Want to find user files? Go to `/home`.
- Want to check CPU information? Go to `/proc/cpuinfo`.
- Want to check disk space? Use `df -h`.

Understanding these directories is an important part of Linux System Administration.

---

**Topics Covered:**
- Linux Root Directory
- Important Linux Directories
- Symbolic Links
- Linux Configuration Files
- Linux Log Files
- Linux Device Files
- Practical Linux Commands
