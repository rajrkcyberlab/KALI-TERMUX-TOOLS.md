
# 🛡️ TOOL 19 – NIKTO

## 📌 What is Nikto?
Nikto is an open-source web server security scanner.
It checks web servers for potentially risky configurations,
outdated software and known issues.

## 🎯 Features
- Web server security checks
- Detect outdated server components
- Identify risky configurations
- Check default files and directories
- Generate scan reports

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install nikto -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search nikto
```

If available:

```bash
pkg install nikto
```

Otherwise, follow the official installation guide.

## ✅ Check Installation

```bash
nikto -Version
```

## 🧪 Basic Commands

### 1. Show help
```bash
nikto -Help
```

### 2. Scan your own local lab web server
```bash
nikto -h http://127.0.0.1:8000
```

### 3. Save results in a text report
```bash
nikto -h http://127.0.0.1:8000 -o nikto-report.txt
```

### 4. Save results as HTML
```bash
nikto -h http://127.0.0.1:8000 -o nikto-report.html -Format html
```

## 🔗 Official Links
- GitHub: https://github.com/sullo/nikto
- Kali Tools: https://www.kali.org/tools/nikto/
- Documentation: https://github.com/sullo/nikto/wiki

## ⚠️ Disclaimer
Nikto sends active requests to web servers.
Use it only on your own lab or systems where you
have explicit permission to perform security testing.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
