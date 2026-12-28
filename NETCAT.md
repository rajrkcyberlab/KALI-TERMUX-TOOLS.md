
# ☠️ NETCAT - NETWORK UTILITY

## RK CYBER LAB

### 🔍 About Netcat

Netcat is a networking utility used to
read and write data across network connections.

### 🌐 Official Website

https://nmap.org/ncat/

### 🐉 Kali Linux Installation

```bash
sudo apt update
sudo apt install netcat-openbsd -y
```

### 📱 Termux Installation

```bash
pkg update && pkg upgrade -y
pkg install netcat-openbsd -y
```

### ✅ Check Installation

```bash
nc -h
```

### 🚀 Basic Commands

Check help:

```bash
nc -h
```

Check a local TCP service:

```bash
nc -vz 127.0.0.1 80
```

Test a local port:

```bash
nc -vz 127.0.0.1 22
```

### 🧪 Local Lab Practice

Open a local listener in Terminal 1:

```bash
nc -l 127.0.0.1 4444
```

Connect in Terminal 2:

```bash
nc 127.0.0.1 4444
```

Type a message and see it appear
in the other terminal.

### 📚 Learning Resources

https://nmap.org/ncat/

### ⚠️ DISCLAIMER

Use Netcat only on your own devices
and authorized lab environments.

---

## ☠️ RK CYBER LAB

LEARN • BUILD • SECURE
