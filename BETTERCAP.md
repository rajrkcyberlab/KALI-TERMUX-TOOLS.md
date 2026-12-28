
# 🛡️ TOOL 29 – BETTERCAP

## 📌 What is Bettercap?
Bettercap is a network security testing framework.
It is used by security professionals for authorized
network monitoring and security assessments.

## 🎯 Features
- Network discovery
- Network traffic analysis
- Network monitoring
- Protocol analysis
- Security testing in controlled labs

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install bettercap -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search bettercap
```

Bettercap may require special network permissions
and compatible hardware. Standard rootless Termux
may not support all features.

## ✅ Check Installation

```bash
bettercap -version
```

## 🧪 Basic Commands

### 1. Show help
```bash
bettercap -h
```

### 2. Check installed version
```bash
bettercap -version
```

### 3. Open interactive console
```bash
sudo bettercap
```

### 4. View available commands
Inside the Bettercap console:

```text
help
```

Practice only in an isolated lab network that you own.

## 🔗 Official Links
- Website: https://www.bettercap.org/
- GitHub: https://github.com/bettercap/bettercap
- Documentation: https://www.bettercap.org/modules/

## ⚠️ Disclaimer
Use Bettercap only on your own devices and lab networks
or where you have explicit written permission.
Do not intercept other people's network traffic.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
