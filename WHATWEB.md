
# 🌐 TOOL 18 – WHATWEB

## 📌 What is WhatWeb?
WhatWeb is a web technology identification tool.
It helps identify technologies used by websites,
such as CMS platforms, web servers and frameworks.

## 🎯 Features
- Website technology detection
- CMS identification
- Web server identification
- Framework detection
- Technology fingerprinting

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install whatweb -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search whatweb
```

If available:

```bash
pkg install whatweb
```

Otherwise, use the official installation instructions.

## ✅ Check Installation

```bash
whatweb --version
```

## 🧪 Basic Commands

### 1. Show help
```bash
whatweb --help
```

### 2. Check your local lab website
```bash
whatweb http://127.0.0.1:8000
```

### 3. Display detailed information
```bash
whatweb -v http://127.0.0.1:8000
```

### 4. Save results to a file
```bash
whatweb --log-verbose=whatweb-results.txt http://127.0.0.1:8000
```

## 🔗 Official Links
- GitHub: https://github.com/urbanadventurer/WhatWeb
- Kali Tools: https://www.kali.org/tools/whatweb/

## ⚠️ Disclaimer
Use WhatWeb only on websites you own
or have permission to assess.
Respect privacy and applicable laws.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
