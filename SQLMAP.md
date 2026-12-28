
# 🛡️ TOOL 20 – SQLMAP

## 📌 What is SQLmap?
SQLmap is an open-source penetration testing tool.
It helps security professionals test web applications
for SQL injection vulnerabilities.

## 🎯 Features
- SQL injection detection
- Database security testing
- Multiple database support
- Automated testing
- Security assessment reports

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install sqlmap -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search sqlmap
```

If available:

```bash
pkg install sqlmap
```

Otherwise, follow the official installation instructions.

## ✅ Check Installation

```bash
sqlmap --version
```

## 🧪 Basic Commands

### 1. Show help
```bash
sqlmap -h
```

### 2. Show extended help
```bash
sqlmap -hh
```

### 3. Test a local practice application
Use only a deliberately vulnerable application running
on your own computer or lab.

```bash
sqlmap -u "http://127.0.0.1:8000/item.php?id=1" --batch
```

### 4. Save output in a selected directory
```bash
sqlmap -u "http://127.0.0.1:8000/item.php?id=1" --output-dir=sqlmap-results
```

## 🔗 Official Links
- GitHub: https://github.com/sqlmapproject/sqlmap
- Website: https://sqlmap.org/
- Documentation: https://github.com/sqlmapproject/sqlmap/wiki

## ⚠️ Disclaimer
SQLmap performs active security tests.
Use it only on your own intentionally vulnerable lab
or applications where you have explicit written permission.
Never test random public websites.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
