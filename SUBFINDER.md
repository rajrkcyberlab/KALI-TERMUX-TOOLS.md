
# 🔍 TOOL 15 – SUBFINDER

## 📌 What is Subfinder?
Subfinder is a passive subdomain discovery tool.
It helps security researchers find publicly known
subdomains of a domain.

## 🎯 Features
- Passive subdomain discovery
- Fast domain research
- Multiple data sources
- Simple command-line interface
- Output export support

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install subfinder -y
```

## 📱 Install on Termux

Check whether the package is available:

```bash
pkg update
pkg search subfinder
```

If available:

```bash
pkg install subfinder
```

Otherwise, follow the official GitHub installation guide.

## ✅ Check Installation

```bash
subfinder -version
```

## 🧪 Basic Commands

### 1. Show help
```bash
subfinder -h
```

### 2. Find public subdomains
Use only domains you own or have permission to assess.

```bash
subfinder -d example.com
```

### 3. Save results to a file
```bash
subfinder -d example.com -o subdomains.txt
```

### 4. Silent output
```bash
subfinder -d example.com -silent
```

## 🔗 Official Links
- GitHub: https://github.com/projectdiscovery/subfinder
- Documentation: https://docs.projectdiscovery.io/tools/subfinder/overview

## ⚠️ Disclaimer
Use this tool only for authorized security research.
Passive discovery does not guarantee that every subdomain will be found.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
