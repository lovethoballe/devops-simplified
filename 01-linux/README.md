# Linux

## 🧠 Explained Simply

Linux is the operating system that runs most servers in the world. If the cloud is a city, Linux is the ground every building stands on.

## 🔑 Key Concepts

- Files & directories (`/etc`, `/var`, `/home`)
- Permissions & users (`chmod`, `chown`, `sudo`)
- Processes & services (`ps`, `top`, `systemctl`)
- Package managers (`apt`, `dnf`)
- Logs (`journalctl`, `/var/log`)

## 🛠️ Lab

**Goal:** Create a user, give them a folder only they can write to, and find which process is using the most memory.

> Run this inside your Multipass VM from [module 00](../00-virtualization/) (`multipass shell devbox`), not on your own computer.

```bash
sudo useradd -m learner
sudo mkdir -p /data/learner && sudo chown learner:learner /data/learner
sudo chmod 700 /data/learner
ps aux --sort=-%mem | head -5
```

## 🎥 Watch

- TikTok: [@lovethoballe](https://www.tiktok.com/@lovethoballe)
- Instagram: [@lovethoballe](https://www.instagram.com/lovethoballe/)
- YouTube: [@lovethoballe-sre](https://www.youtube.com/@lovethoballe-sre)

## ➡️ Next

[Networking](../02-networking/)
