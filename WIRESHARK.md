
# ☠️ WIRESHARK - NETWORK ANALYZER

## RK CYBER LAB

### 🔍 About Wireshark

Wireshark is an open-source network protocol analyzer.

It helps users inspect network packets
and understand communication protocols.

### 🌐 Official Website

https://www.wireshark.org/

### 📦 GitHub Repository

https://github.com/wireshark/wireshark

### 🐉 Kali Linux Installation

```bash
sudo apt update
sudo apt install wireshark -y
```

### 📱 Termux

Wireshark GUI is not officially supported
as a normal Termux Android application.

For terminal-based packet inspection,
use tcpdump where supported.

```bash
pkg update
pkg install tcpdump -y
```

### ✅ Check Installation

```bash
wireshark --version
```

### 🚀 Useful Commands

Show Wireshark help:

```bash
wireshark --help
```

Show available interfaces:

```bash
ip addr
```

Start packet capture using tcpdump
on your own authorized interface:

```bash
sudo tcpdump -i any
```

Save capture to a file:

```bash
sudo tcpdump -i any -w capture.pcap
```

### 📚 Learning Resources

https://www.wireshark.org/docs/

### ⚠️ DISCLAIMER

Capture and inspect only traffic
you own or have permission to analyze.

---

## ☠️ RK CYBER LAB

LEARN • BUILD • SECURE
