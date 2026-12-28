
# 🕵️ TOOL 13 – THEHARVESTER

## 📌 What is theHarvester?
theHarvester is an OSINT (Open Source Intelligence) tool.
It helps collect publicly available information about domains,
such as email addresses, subdomains and hostnames.

## 🎯 Features
- Public information gathering
- Domain research
- Subdomain discovery
- Email discovery from supported public sources
- OSINT investigation

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install theharvester -y
```

## 📱 Termux
theHarvester is designed for Python environments.
It is not a standard Termux package.

For Termux, check the official installation instructions
before attempting a manual installation.

## ✅ Check Installation

```bash
theHarvester -h
```

## 🧪 Basic Commands

### 1. Show help
```bash
theHarvester -h
```

### 2. Search a domain using a supported source
Use only a domain you own or are authorized to research.

```bash
theHarvester -d example.com -b crtsh
```

### 3. Save results to a file
```bash
theHarvester -d example.com -b crtsh -f results
```

## 🔗 Official Links
- GitHub: https://github.com/laramies/theHarvester
- Kali Tools: https://www.kali.org/tools/theharvester/

## ⚠️ Disclaimer
Use OSINT tools responsibly.
Collect only publicly available information and respect privacy,
applicable laws and website terms.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
