
# 🌐 TOOL 14 – OWASP AMASS

## 📌 What is Amass?
OWASP Amass is an attack surface mapping and
network asset discovery tool.

It helps security professionals discover
publicly visible assets related to a domain.

## 🎯 Features
- Subdomain enumeration
- DNS information gathering
- Network asset discovery
- Attack surface mapping
- OSINT research

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install amass -y
```

## 📱 Install on Termux

Amass may not be available as a standard Termux package.
Check package availability:

```bash
pkg update
pkg search amass
```

For other installation methods, follow the official documentation.

## ✅ Check Installation

```bash
amass -version
```

## 🧪 Basic Commands

### 1. Show help
```bash
amass -h
```

### 2. Passive subdomain enumeration
Use only a domain you own or have permission to assess.

```bash
amass enum -passive -d example.com
```

### 3. Save results to a text file
```bash
amass enum -passive -d example.com -o amass-results.txt
```

## 🔗 Official Links
- Website: https://owasp.org/www-project-amass/
- GitHub: https://github.com/owasp-amass/amass
- Documentation: https://github.com/owasp-amass/amass/blob/master/doc/user_guide.md

## ⚠️ Disclaimer
Use Amass only for authorized security research.
Respect privacy, applicable laws and domain-owner permissions.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
