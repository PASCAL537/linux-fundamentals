# Linux Fundamentals Lab

> A personal learning repository documenting my hands-on journey through Linux system administration.
> Labs completed on Ubuntu via the Linux Foundation's LFS101 course and KodeKloud's 100 Days of Cloud challenge.

---

## Environment

| Item | Details |
|---|---|
| OS | Ubuntu 24.04 LTS |
| Setup | VirtualBox VM on Windows host |
| Terminal user | `okonkwo-ifeanyi-pascal` |
| Course | Linux Foundation LFS101 + KodeKloud |

---

## Topics Covered

### 1. Navigating the File System

Learning to move around Linux without a GUI — using the terminal only.

```bash
pwd           # print current working directory
ls -la        # list all files including hidden ones
cd /etc       # change into the /etc directory
cd ~          # go back to home directory
tree          # visualise directory structure
```

**Key insight:** Everything in Linux is a file — even hardware devices and processes are represented as files in the `/proc` and `/dev` directories.

---

### 2. File and Directory Management

Creating, copying, moving, and deleting files and directories.

```bash
mkdir projects                  # create a directory
touch notes.txt                 # create an empty file
cp notes.txt backup/notes.txt   # copy a file
mv notes.txt docs/notes.txt     # move/rename a file
rm -rf old_folder               # remove a directory and its contents
```

**Key insight:** `rm -rf` is permanent — there is no recycle bin in Linux. Always double-check before running it.

---

### 3. File Permissions

Understanding and managing who can read, write, or execute a file.

```bash
ls -l filename          # view permissions
chmod 755 script.sh     # owner: rwx, group: r-x, others: r-x
chmod +x script.sh      # make a file executable
chown user:group file   # change ownership
```

**Permission breakdown:**

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `7` | rwx (4+2+1) |
| `5` | r-x (4+0+1) |
| `4` | r-- (4+0+0) |

**Key insight:** Setting correct permissions is a security practice — especially on scripts and config files.

---

### 4. User and Group Management

Adding users, setting passwords, and managing groups.

```bash
sudo adduser newuser            # create a new user
sudo passwd newuser             # set password
sudo usermod -aG sudo newuser   # add user to sudo group
id newuser                      # check user ID and groups
cat /etc/passwd                 # view all users on the system
```

**Key insight:** In a real server environment, you never work as root directly. You create users with only the access they need — this is least privilege in practice.

---

### 5. SSH Access Control

Configuring secure remote access to a Linux server.

```bash
ssh-keygen -t rsa -b 4096         # generate SSH key pair
ssh-copy-id user@server-ip        # copy public key to server
ssh user@server-ip                # connect to remote server
sudo nano /etc/ssh/sshd_config    # edit SSH config
sudo systemctl restart sshd       # restart SSH service
```

**Security hardening steps practised:**
- Disabled root login (`PermitRootLogin no`)
- Disabled password authentication (`PasswordAuthentication no`)
- Changed default SSH port
- Restricted access to specific users

---

### 6. Package Management (APT)

Installing, updating, and removing software on Ubuntu.

```bash
sudo apt update                  # refresh package list
sudo apt upgrade                 # upgrade all packages
sudo apt install nginx           # install a package
sudo apt remove nginx            # remove a package
sudo apt autoremove              # clean up unused packages
dpkg -l                          # list installed packages
```

---

### 7. Process Management

Viewing and controlling running processes.

```bash
ps aux                    # list all running processes
top                       # live process monitor
htop                      # improved version of top
kill -9 <PID>             # force kill a process by ID
systemctl status nginx    # check service status
systemctl start nginx     # start a service
systemctl enable nginx    # start service on boot
```

---

### 8. Basic Bash Scripting

Writing simple shell scripts to automate tasks.

```bash
#!/bin/bash
# Simple health check script

echo "System Health Check"
echo "==================="
echo "Hostname: $(hostname)"
echo "Uptime: $(uptime -p)"
echo "Disk usage:"
df -h /
echo "Memory usage:"
free -h
```

**How to run:**
```bash
chmod +x health_check.sh
./health_check.sh
```

---

## Progress Tracker

| Topic | Status |
|---|---|
| File system navigation | ✅ Done |
| File and directory management | ✅ Done |
| File permissions | ✅ Done |
| User and group management | ✅ Done |
| SSH configuration and hardening | ✅ Done |
| Package management (APT) | ✅ Done |
| Process management | ✅ Done |
| Basic Bash scripting | ✅ Done |
| Cron jobs and scheduling | 🔄 In Progress |
| Networking tools (netstat, curl, nmap) | 🔄 In Progress |

---

## Key Lessons So Far

- The terminal is not intimidating once you understand its logic — everything follows patterns
- Permissions and user management are where security starts on any Linux system
- SSH hardening is not optional in a real server environment — it is the baseline
- Scripting even simple tasks saves time and reduces human error

---

*Part of my broader DevOps and Cloud Engineering learning journey.*
*Connect with me on [LinkedIn](https://www.linkedin.com/in/ifeanyi-pascal-okonkwo-6b22b1128)*
