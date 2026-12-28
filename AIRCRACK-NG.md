
# 📡 TOOL 26 – AIRCRACK-NG

## 📌 What is Aircrack-ng?
Aircrack-ng is a wireless network security auditing suite.
It helps security professionals assess Wi-Fi security
in authorized testing environments.

## 🎯 Features
- Wireless network monitoring
- Wi-Fi packet analysis
- Wireless security auditing
- Capture file analysis
- Security assessment of supported Wi-Fi networks

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install aircrack-ng -y
```

## 📱 Termux
Aircrack-ng requires wireless adapter and driver support.
Standard Android and rootless Termux generally do not
provide the required monitor-mode capabilities.

Check package availability:

```bash
pkg update
pkg search aircrack-ng
```

## ✅ Check Installation

```bash
aircrack-ng --help
```

## 🧪 Basic Commands

### 1. Show help
```bash
aircrack-ng --help
```

### 2. Check available wireless tools
```bash
which airmon-ng
which airodump-ng
which aireplay-ng
```

### 3. Read an authorized capture file
```bash
aircrack-ng sample-capture.cap
```

Use only sample captures created for your own lab.

## 🔗 Official Links
- Website: https://www.aircrack-ng.org/
- Documentation: https://www.aircrack-ng.org/documentation.html
- GitHub: https://github.com/aircrack-ng/aircrack-ng
- Kali Tools: https://www.kali.org/tools/aircrack-ng/

## ⚠️ Disclaimer
Use Aircrack-ng only on wireless networks you own
or have explicit permission to audit.
Never attempt to access someone else's Wi-Fi network.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
