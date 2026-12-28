
# 🔎 TOOL 12 – NETDISCOVER

## 📌 What is Netdiscover?
Netdiscover is a network discovery tool.
It helps identify devices on a local network using ARP requests.

## 🎯 Features
- Discover devices on a local network
- Find local IP addresses
- Identify MAC addresses
- View network devices
- Useful for network inventory

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install netdiscover -y
```

## 📱 Termux
Netdiscover generally requires network access and permissions
that standard rootless Termux may not provide.

For Android, use a supported Linux environment with
the necessary permissions.

## ✅ Check Installation

```bash
netdiscover --help
```

## 🧪 Basic Commands

### 1. Show help
```bash
sudo netdiscover -h
```

### 2. Discover devices on your own local network
```bash
sudo netdiscover
```

### 3. Scan a specific authorized local subnet
Replace the example subnet with your own lab network.

```bash
sudo netdiscover -r 192.168.1.0/24
```

## 🔗 Official Links
- GitHub: https://github.com/netdiscover-scanner/netdiscover
- Kali Tools: https://www.kali.org/tools/netdiscover/

## ⚠️ Disclaimer
Use only on your own local network or a network
where you have explicit permission.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
