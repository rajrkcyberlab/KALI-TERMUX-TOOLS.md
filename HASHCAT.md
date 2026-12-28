
# 🔐 TOOL 25 – HASHCAT

## 📌 What is Hashcat?
Hashcat is a password recovery and security auditing tool.
It helps authorized security professionals evaluate
the strength of password hashes.

## 🎯 Features
- Password hash auditing
- Multiple hash algorithms
- CPU and GPU support
- Password strength evaluation
- Multiple attack modes for authorized testing

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install hashcat -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search hashcat
```

Hashcat may not work properly in standard Termux
because of hardware and driver requirements.

## ✅ Check Installation

```bash
hashcat --version
```

## 🧪 Basic Commands

### 1. Show help
```bash
hashcat --help
```

### 2. Show supported hash modes
```bash
hashcat --example-hashes
```

### 3. View device information
```bash
hashcat -I
```

### 4. View benchmark information
```bash
hashcat -b
```

## 🔗 Official Links
- Website: https://hashcat.net/hashcat/
- GitHub: https://github.com/hashcat/hashcat
- Wiki: https://hashcat.net/wiki/

## ⚠️ Disclaimer
Use Hashcat only for password auditing with hashes
you own or are explicitly authorized to test.
Never use it to access another person's accounts.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
