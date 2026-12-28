
# 🌐 DNMAP – Distributed Nmap

DNMAP is a distributed Nmap scanning framework that allows authorized network scans to be coordinated between a server and multiple clients.

## 🎯 Purpose
- Distribute Nmap scan tasks.
- Coordinate multiple authorized clients.
- Collect scan results.
- Monitor scan execution.
- Learn distributed network scanning.

## 🧩 Architecture

DNMAP has two main components:

- `dnmap_server` – Coordinates scan tasks.
- `dnmap_client` – Receives and executes assigned Nmap tasks.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install dnmap -y
```

## 🔍 Check Installation

```bash
dnmap_server -h
```

```bash
dnmap_client -h
```

## 📂 Project Information

- Project name: DNMAP
- Category: Network Security
- Main dependency: Nmap
- Architecture: Server and Client
- Platform: Linux

## 🛡️ Security Guidelines

- Use only computers you own or are authorized to manage.
- Keep server and clients inside a trusted lab.
- Do not accept commands from untrusted servers.
- Review all scan commands before execution.
- Protect network scan results.

## ⚠️ Important Note

DNMAP is an older project. Check package availability and compatibility before installing it on a modern Kali Linux system.

## 🔗 Official Resources

- https://sourceforge.net/p/dnmap/wiki/Home/
- https://gitlab.com/kalilinux/packages/dnmap

---
**RK CYBER LAB | DNMAP Documentation**
