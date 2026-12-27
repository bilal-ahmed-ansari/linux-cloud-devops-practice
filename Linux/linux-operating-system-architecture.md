# Linux Operating System Architecture

Linux OS is divided into different layers. Each layer has its own work. These layers help the user and applications communicate with computer hardware.

## Linux Architecture Layers

```text
+----------------------------------------------------+
| User Applications (Vim, Docker, Apache, etc.)     |
+----------------------------------------------------+
| Shell (Bash, Zsh, Fish, etc.)                     |
+----------------------------------------------------+
| System Libraries (glibc, libc, OpenSSL, etc.)     |
+----------------------------------------------------+
| System Utilities (ls, grep, systemctl, etc.)      |
+----------------------------------------------------+
| Linux Kernel (Process, Memory, Filesystem, Network)|
+----------------------------------------------------+
| Hardware (CPU, RAM, Disk, Network, etc.)          |
+----------------------------------------------------+
```

## 1. Hardware Layer

- Hardware means the physical parts of a computer.
- Examples: CPU, RAM, Hard Disk, Network Card and Keyboard.
- Linux uses device drivers to communicate with hardware.

## 2. Kernel (Core of Linux OS)

- The Kernel is the main part of the Linux Operating System.
- It manages hardware and system resources.
- It works between hardware and software.

**Main responsibilities of the Kernel:**

- **Process Management:** Manages running programs and decides which process gets CPU time.
- **Memory Management:** Manages RAM and gives memory to running programs.
- **Device Drivers:** Help Linux communicate with hardware devices.
- **File System Management:** Manages how files and directories are stored and accessed.
- **Network Management:** Handles network communication between computers.

## 3. System Libraries

- System libraries provide ready-made functions that applications can use.
- They help applications communicate with the Kernel.
- Example: glibc, libc and OpenSSL.

## 4. System Utilities

- System utilities are tools used to manage and operate the Linux system.
- They help users and administrators perform daily tasks.
- Examples: `ls`, `grep`, `systemctl`, `ps` and `df`.

## 5. Shell (Command Line Interface - CLI)

- Shell is a program that accepts commands from users.
- It passes the required requests to the Operating System.
- It displays the output to the user.
- Examples: Bash, Zsh, Fish, Dash and Ksh.

## 6. User Applications

- User applications are programs used to perform different tasks.
- They run on top of the Operating System.
- Examples: Vim, Docker, Apache and Web Browsers.

## How Linux Architecture Works

1. The user enters a command in the Shell.
2. The Shell processes the command.
3. The required system calls are made to the Kernel.
4. The Kernel manages the required hardware resources.
5. The result is returned to the user.

**Example:**

When you run the `ls` command:

- You enter `ls` in the terminal.
- The Shell runs the command.
- The system accesses the required directory information.
- The output displays the list of files and directories.

**Remember:** The Kernel is the core of Linux. It manages hardware and system resources, while the Shell allows users to interact with the system.
