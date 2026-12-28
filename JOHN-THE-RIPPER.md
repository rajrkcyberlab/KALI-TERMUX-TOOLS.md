
# 🔐 TOOL 24 – JOHN THE RIPPER

## 📌 What is John the Ripper?
John the Ripper is an open-source password auditing tool.
It helps security professionals evaluate password strength
using authorized password hash samples.

## 🎯 Features
- Password strength auditing
- Password hash identification
- Multiple hash format support
- Wordlist-based auditing
- Security assessment

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install john -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search john
```

Check package details carefully before installation.
Some packages named "john" may not be John the Ripper.

## ✅ Check Installation

```bash
john --help
```

## 🧪 Basic Commands

### 1. Show help
```bash
john --help
```

### 2. Show supported formats
```bash
john --list=formats
```

### 3. Check the version
```bash
john --list=build-info
```

### 4. Password auditing practice
Use only sample password hashes created for your
own isolated security lab.

## 🔗 Official Links
- GitHub: https://github.com/openwall/john
- Website: https://www.openwall.com/john/
- Kali Tools: https://www.kali.org/tools/john/

## ⚠️ Disclaimer
Use John the Ripper only for authorized password
security auditing. Never attempt to access accounts
or password data belonging to other people.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
