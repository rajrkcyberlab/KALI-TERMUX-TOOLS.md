
# 🚀 TOOL 16 – FFUF

## 📌 What is FFUF?
FFUF (Fuzz Faster U Fool) is a fast web fuzzer.
Security professionals use it to test web applications
and discover hidden paths and resources.

## 🎯 Features
- Web directory discovery
- File and endpoint discovery
- HTTP parameter fuzzing
- Custom wordlists
- Fast HTTP request testing

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install ffuf -y
```

## 📱 Install on Termux

Check package availability:

```bash
pkg update
pkg search ffuf
```

If available:

```bash
pkg install ffuf
```

Otherwise, follow the official installation guide.

## ✅ Check Installation

```bash
ffuf -V
```

## 🧪 Basic Commands

### 1. Show help
```bash
ffuf -h
```

### 2. Test a local lab website
Start a local test web server first, then run:

```bash
ffuf -w words.txt -u http://127.0.0.1:8000/FUZZ
```

### 3. Save results
```bash
ffuf -w words.txt -u http://127.0.0.1:8000/FUZZ -o results.json
```

### 4. Use a custom wordlist
```bash
ffuf -w /path/to/your/wordlist.txt -u http://127.0.0.1:8000/FUZZ
```

## 🔗 Official Links
- GitHub: https://github.com/ffuf/ffuf
- Documentation: https://github.com/ffuf/ffuf/wiki

## ⚠️ Disclaimer
Use FFUF only against your own test applications
or systems where you have explicit permission.
Avoid sending high volumes of requests to public websites.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
