
# 📡 TOOL 28 – REAVER

## 📌 What is Reaver?
Reaver is a wireless security auditing tool associated
with testing Wi-Fi Protected Setup (WPS) security.

It is intended for controlled, authorized security labs.

## 🎯 Features
- WPS security assessment
- Wireless security research
- Wi-Fi configuration auditing
- Compatibility with supported wireless adapters
- Security testing in isolated lab environments

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install reaver -y
```

## 📱 Termux
Reaver requires compatible wireless hardware,
drivers and monitor-mode support.

Standard rootless Termux generally cannot provide
these requirements.

Check package availability:

```bash
pkg update
pkg search reaver
```

## ✅ Check Installation

```bash
reaver --help
```

## 🧪 Basic Commands

### 1. Show help
```bash
reaver --help
```

### 2. Check installed version
```bash
reaver --version
```

### 3. Review available options
```bash
reaver
```

Use the documentation to understand options.
Do not run WPS attempts against real networks.

## 🔗 Official Links
- GitHub: https://github.com/t6x/reaver-wps-fork-t6x
- Kali Tools: https://www.kali.org/tools/reaver/

## ⚠️ Disclaimer
Use Reaver only in an isolated Wi-Fi lab that you own
or have explicit permission to test. Never attempt to
access another person's wireless network.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
