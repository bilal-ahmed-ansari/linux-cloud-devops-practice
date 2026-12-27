# Setup Linux Environment on Windows, Linux and macOS

## What is a Linux Environment?

A Linux environment allows us to use Linux commands and tools on a computer.

We can use Linux on different operating systems like Windows, Linux and macOS.

There are different ways to run Linux:

- **WSL2:** Run Linux inside Windows.
- **VirtualBox:** Run Linux inside a virtual machine.
- **Cloud VM:** Run Linux on a cloud server like AWS.
- **Docker:** Run Linux inside a container.

## Recommended Method: Docker

We can use Docker to run Ubuntu Linux inside a container.

First, install Docker on your computer.

After installing Docker, we can download an Ubuntu image and create an Ubuntu container.

### Benefits of Docker

- Easy to create Linux containers.
- We can run different Linux distributions.
- Containers start quickly.
- We can practice Linux commands.
- We can use Docker for DevOps learning.

## Step 1: Install Docker

Install Docker Desktop on Windows and macOS.

On Linux, install Docker Engine.

Official websites:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Docker Engine for Linux](https://docs.docker.com/engine/install/)

## Step 2: Create a Folder

Create a folder named `ubuntu-data` on your computer.

This folder will store data from the Ubuntu container.

### Windows

Create the folder inside your Downloads folder.

Example:

`C:\Users\YourUsername\Downloads\ubuntu-data`

### Linux

Create the folder inside your home directory.

Example:

`/home/YourUsername/ubuntu-data`

Command:

```bash
mkdir -p ~/ubuntu-data
```

### macOS

Create the folder inside your Downloads folder.

Example:

`/Users/YourUsername/Downloads/ubuntu-data`

Command:

```bash
mkdir -p ~/Downloads/ubuntu-data
```

## Step 3: Run Ubuntu Container

Open PowerShell or Terminal and run the command for your operating system.

### A. Windows (PowerShell)

Replace `YourUsername` with your Windows username.

```powershell
docker run -dit `
  --name ubuntu-container `
  --hostname ubuntu-dev `
  --restart unless-stopped `
  --cpus="2" `
  --memory="4g" `
  --mount type=bind,source="C:/Users/YourUsername/Downloads/ubuntu-data",target=/data `
  -p 2222:22 `
  -p 8080:80 `
  --env TZ=Asia/Kolkata `
  --env LANG=en_US.UTF-8 `
  ubuntu:latest /bin/bash
```

### B. Linux (Ubuntu)

```bash
docker run -dit \
  --name ubuntu-container \
  --hostname ubuntu-dev \
  --restart unless-stopped \
  --cpus="2" \
  --memory="4g" \
  --mount type=bind,source=/home/YourUsername/ubuntu-data,target=/data \
  -p 2222:22 \
  -p 8080:80 \
  --env TZ=Asia/Kolkata \
  --env LANG=en_US.UTF-8 \
  ubuntu:latest /bin/bash
```

Replace `YourUsername` with your Linux username.

### C. macOS

```bash
docker run -dit \
  --name ubuntu-container \
  --hostname ubuntu-dev \
  --restart unless-stopped \
  --cpus="2" \
  --memory="4g" \
  --mount type=bind,source=/Users/YourUsername/Downloads/ubuntu-data,target=/data \
  -p 2222:22 \
  -p 8080:80 \
  --env TZ=Asia/Kolkata \
  --env LANG=en_US.UTF-8 \
  ubuntu:latest /bin/bash
```

Replace `YourUsername` with your Mac username.

## Step 4: Check Running Container

Run this command:

```bash
docker ps
```

It will show the running containers.

## Step 5: Enter Ubuntu Container

Run:

```bash
docker exec -it ubuntu-container bash
```

Now you are inside the Ubuntu container.

You can start practising Linux commands.

## Step 6: Practice Linux Commands

```bash
pwd
whoami
hostname
ls -l
mkdir test
touch file.txt
df -h
free -h
cat /etc/os-release
```

## Step 7: Exit from Ubuntu Container

To exit the container terminal:

```bash
exit
```

## Important Docker Commands

| Command | Use |
|---|---|
| `docker ps` | Show running containers |
| `docker ps -a` | Show all containers |
| `docker images` | Show downloaded images |
| `docker stop ubuntu-container` | Stop the container |
| `docker start ubuntu-container` | Start the container |
| `docker exec -it ubuntu-container bash` | Enter the container |
| `docker rm ubuntu-container` | Remove the container |

## Remember

- Docker Image is like a template.
- Docker Container is created from an image.
- Docker runs containers on your computer.
- We can use Docker to practise Linux commands without installing a complete Linux operating system.
