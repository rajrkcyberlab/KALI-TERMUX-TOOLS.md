
# 🦈 TOOL 11 – TCPDUMP

## 📌 What is TCPDUMP?
TCPDump is a command-line packet analyzer.
It helps capture and inspect network traffic.

## 🎯 Features
- Capture network packets
- Inspect network traffic
- Filter packets by protocol
- Monitor traffic on a network interface
- Save packet captures for analysis

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install tcpdump -y
```

## 📱 Install on Termux

```bash
pkg update
pkg search tcpdump
```

If a compatible package is available:

```bash
pkg install tcpdump
```

Note: Packet capture may require special permissions.
Rootless Termux may not support capturing all device traffic.

## ✅ Check Installation

```bash
tcpdump --version
```

## 🧪 Basic Commands

### 1. List available network interfaces
```bash
sudo tcpdump -D
```

### 2. Capture packets on an interface
Replace `eth0` with your own interface name.

```bash
sudo tcpdump -i eth0
```

### 3. Capture only 10 packets
```bash
sudo tcpdump -i eth0 -c 10
```

### 4. Capture DNS traffic
```bash
sudo tcpdump -i eth0 port 53
```

### 5. Save captured packets to a file
```bash
sudo tcpdump -i eth0 -w capture.pcap
```

### 6. Read a saved capture file
```bash
tcpdump -r capture.pcap
```

## 🔗 Official Links
- Website: https://www.tcpdump.org/
- Manual: https://www.tcpdump.org/manpages/tcpdump.1.html
- Source Code: https://github.com/the-tcpdump-group/tcpdump

## ⚠️ Disclaimer
Capture traffic only on your own devices or networks
or where you have explicit permission.
Packet captures may contain private information.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
