
# 🔥 TOOL 17 – GOBUSTER

## 📌 What is Gobuster?
Gobuster is an open-source tool written in Go.
It is used for directory, file, DNS and virtual-host discovery.

## 🎯 Features
- Web directory discovery
- File discovery
- DNS subdomain discovery
- Virtual host discovery
- Custom wordlist support

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install gobuster -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search gobuster
```

If available:

```bash
pkg install gobuster
```

Otherwise, follow the official installation guide.

## ✅ Check Installation

```bash
gobuster version
```

## 🧪 Basic Commands

### 1. Show help
```bash
gobuster --help
```

### 2. Directory discovery on your own local lab
```bash
gobuster dir -u http://127.0.0.1:8000 -w words.txt
```

### 3. Save results to a file
```bash
gobuster dir -u http://127.0.0.1:8000 -w words.txt -o results.txt
```

### 4. DNS discovery for an authorized domain
```bash
gobuster dns -d example.com -w subdomains.txt
```

## 🔗 Official Links
- GitHub: https://github.com/OJ/gobuster
- Documentation: https://github.com/OJ/gobuster#readme

## ⚠️ Disclaimer
Use Gobuster only on your own lab or systems
where you have explicit permission.
Avoid scanning public websites without authorization.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
