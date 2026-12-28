
# 🌐 TOOL 09 – CURL

## 📌 What is CURL?
CURL is a command-line tool used to transfer data using URLs.
It supports HTTP, HTTPS and other protocols.

## 🎯 Features
- Website response check
- HTTP headers check
- Download files
- Send HTTP requests
- API testing

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install curl -y
```

## 📱 Install on Termux

```bash
pkg update
pkg install curl -y
```

## ✅ Check Installation

```bash
curl --version
```

## 🧪 Basic Commands

### 1. Check website response headers
```bash
curl -I https://example.com
```

### 2. Open website content in terminal
```bash
curl https://example.com
```

### 3. Download a file
```bash
curl -O https://example.com/file.zip
```

### 4. Save website output to a file
```bash
curl https://example.com -o webpage.html
```

## 🔗 Official Links
- Website: https://curl.se/
- Documentation: https://curl.se/docs/
- GitHub: https://github.com/curl/curl

## ⚠️ Disclaimer
Use CURL only on websites and systems you own
or have permission to test.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
