
# 📥 TOOL 10 – WGET

## 📌 What is WGET?
Wget is a command-line utility used to download files
from websites using HTTP, HTTPS and FTP.

## 🎯 Features
- Download files from URLs
- Resume supported downloads
- Save files to a selected location
- Download web pages
- Download multiple files

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install wget -y
```

## 📱 Install on Termux

```bash
pkg update
pkg install wget -y
```

## ✅ Check Installation

```bash
wget --version
```

## 🧪 Basic Commands

### 1. Download a file
```bash
wget https://example.com/file.zip
```

### 2. Save with a custom filename
```bash
wget -O myfile.zip https://example.com/file.zip
```

### 3. Resume a supported download
```bash
wget -c https://example.com/file.zip
```

### 4. Download a web page
```bash
wget https://example.com
```

### 5. Save download in a specific folder
```bash
wget -P Downloads https://example.com/file.zip
```

## 🔗 Official Links
- Website: https://www.gnu.org/software/wget/
- Manual: https://www.gnu.org/software/wget/manual/
- Source Code: https://git.savannah.gnu.org/cgit/wget.git

## ⚠️ Disclaimer
Download only files you are authorized to access.
Respect website rules and copyright.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
