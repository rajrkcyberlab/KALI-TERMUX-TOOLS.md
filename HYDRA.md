
# 🔐 TOOL 23 – THC HYDRA

## 📌 What is Hydra?
THC Hydra is a network login security testing tool.
It helps authorized security professionals evaluate
the strength of authentication systems.

## 🎯 Features
- Authentication security auditing
- Multiple network protocol support
- Login security testing
- Password policy assessment
- Command-line interface

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install hydra -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search hydra
```

If available, check the package details before installing.
Termux support and required permissions may vary.

## ✅ Check Installation

```bash
hydra -h
```

## 🧪 Basic Commands

### 1. Show help
```bash
hydra -h
```

### 2. Check installed version
```bash
hydra -U
```

### 3. View supported service modules
```bash
hydra -h
```

Practice authentication testing only in a deliberately
configured local lab with accounts you control.

## 🔗 Official Links
- GitHub: https://github.com/vanhauser-thc/thc-hydra
- Kali Tools: https://www.kali.org/tools/hydra/

## ⚠️ Disclaimer
Hydra can generate repeated login attempts.
Use it only against your own lab systems or with
explicit written authorization. Never test other
people's accounts or services.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
