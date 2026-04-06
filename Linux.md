# 🐧 Linux Complete Guide (Beginner → Advanced)

This guide covers everything from **basic commands → system administration → networking → processes → advanced usage**

---

# What is Linux?

Linux is an **open-source operating system** used in:

* Servers (AWS, GCP, Azure)
* Containers (Docker, Kubernetes)
* Dev environments

---

# Basic Terminal Concepts

| Concept  | Meaning                       |
| -------- | ----------------------------- |
| Shell    | Interface to interact with OS |
| Terminal | Program to run shell          |
| Bash     | Most common shell             |

---

# 1. File System Navigation

```bash
pwd                 # current directory
ls                  # list files
ls -l               # detailed list
ls -a               # hidden files
cd /path            # change directory
cd ..               # go back
```

---

# 2. File & Directory Management

```bash
touch file.txt              # create file
mkdir folder                # create folder
rm file.txt                 # delete file
rm -r folder                # delete folder
cp file1 file2              # copy
mv file1 file2              # move/rename
```

---

# 3. Viewing Files

```bash
cat file.txt
less file.txt
head file.txt
tail file.txt
tail -f logs.txt           # live logs
```

---

# 4. Search & Filters

```bash
grep "text" file.txt
find . -name "file.txt"
```

---

# 5. Permissions

```bash
chmod 755 file.sh
chmod +x script.sh
chown user:user file.txt
```

---

# 6. Users & Groups

```bash
whoami
id
sudo useradd newuser
sudo passwd newuser
```

---

# 7. Process Management

```bash
ps
ps aux
top
htop
kill <pid>
kill -9 <pid>
```

---

# 8. Background Jobs

```bash
command &          # run in background
jobs
fg %1
bg %1
```

---

# 9. Networking

```bash
ip a
ping google.com
curl https://example.com
wget https://example.com/file
netstat -tulnp
ss -tulnp
```

---

# 10. Package Management

## Ubuntu/Debian

```bash
sudo apt update
sudo apt install nginx
```

## RHEL / AlmaLinux / CentOS

```bash
sudo dnf install nginx
```

---

# 11. System Services (systemd)

```bash
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl status nginx
systemctl enable nginx
```

---

# 12. Disk Management

```bash
df -h          # disk usage
du -sh *       # folder size
lsblk          # disks
mount
```

---

# 13. Environment Variables

```bash
echo $PATH
export NAME=value
```

Persist:

```bash
nano ~/.bashrc
```

---

# 14. Editors

## Nano

```bash
nano file.txt
```

## Vim (advanced)

```bash
vim file.txt
```

---

# 15. SSH (Remote Access)

```bash
ssh user@server-ip
scp file.txt user@server:/path
```

---

# 16. Logs

```bash
journalctl
journalctl -u nginx
```

---

# 17. Advanced Commands

## Pipes

```bash
cat file.txt | grep "error"
```

## Redirect

```bash
echo "hello" > file.txt
echo "world" >> file.txt
```

---

# 18. Cron Jobs (Scheduling)

```bash
crontab -e
```

Example:

```bash
* * * * * echo "Hello"
```

---

# 19. Firewall

```bash
sudo firewall-cmd --add-port=3000/tcp --permanent
sudo firewall-cmd --reload
```

---

# 20. Archive & Compression

```bash
tar -cvf file.tar folder/
tar -xvf file.tar
gzip file.txt
gunzip file.txt.gz
```

---

# 21. Linux for DevOps (Important)

* Run servers
* Manage Docker & Kubernetes
* Handle logs
* Monitor systems

---

# 22. Performance Monitoring

```bash
top
htop
free -h
uptime
```

---

# 23. Cleanup

```bash
history
clear
```

---

# Key Concepts Summary

| Concept     | Meaning             |
| ----------- | ------------------- |
| Process     | Running program     |
| File system | Directory structure |
| Permissions | Access control      |
| Service     | Background app      |
| Cron        | Scheduler           |

---

# Real-world Usage (Your Case)

You will use Linux for:

* Running Docker containers
* Managing Kubernetes nodes
* Deploying microservices
* Debugging servers

---

# One-line Summary

 Linux = **Control your system like a pro**

---
