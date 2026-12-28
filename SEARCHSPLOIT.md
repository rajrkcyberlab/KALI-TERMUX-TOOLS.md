
# 🔎 TOOL 31 – SEARCHSPLOIT

## 📌 What is Searchsploit?
Searchsploit is a command-line search tool for the
Exploit Database. It helps security researchers find
publicly documented vulnerability and exploit references.

## 🎯 Features
- Search Exploit Database offline
- Search by software name
- Search by version
- View exploit references
- Copy research files for authorized lab analysis

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install exploitdb -y
```

## 📱 Termux

Search for package availability:

```bash
pkg update
pkg search exploitdb
```

If unavailable, use the official Exploit Database
repository and installation instructions.

## ✅ Check Installation

```bash
searchsploit --help
```

## 🧪 Basic Commands

### 1. Show help
```bash
searchsploit -h
```

### 2. Search for a software name
```bash
searchsploit apache
```

### 3. Search for a specific product and version
```bash
searchsploit "OpenSSH 9"
```

### 4. Update the local database
```bash
searchsploit -u
```

### 5. View exploit details
```bash
searchsploit -x <EDB-ID>
```

Replace `<EDB-ID>` with an ID shown in your search results.

## 🔗 Official Links
- Exploit Database: https://www.exploit-db.com/
- GitHub: https://github.com/offensive-security/exploitdb
- Kali Tools: https://www.kali.org/tools/exploitdb/

## ⚠️ Disclaimer
Searchsploit is for vulnerability research and authorized
security assessments. Finding an exploit does not mean
you have permission to use it.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
