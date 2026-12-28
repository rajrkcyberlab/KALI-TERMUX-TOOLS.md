
# 🐧 TOOL 32 – LINPEAS

## 📌 What is LinPEAS?
LinPEAS is a Linux privilege escalation auditing script.
It helps security professionals identify potential
security weaknesses and misconfigurations on Linux systems.

## 🎯 Features
- Linux security auditing
- System configuration checks
- Permission review
- SUID and SGID file discovery
- Potential privilege escalation issue detection

## 💻 Install on Kali Linux

```bash
sudo apt update
sudo apt install peass -y
```

## 📱 Termux

LinPEAS can be reviewed in a Termux environment,
but some checks require Linux permissions and utilities.
Rootless Android may not provide complete results.

Official project:
https://github.com/peass-ng/PEASS-ng

## ✅ Check Installation

```bash
find /usr/share -iname "*linpeas*" 2>/dev/null
```

## 🧪 Basic Commands

### 1. Download the official script
```bash
wget https://github.com/peass-ng/PEASS-ng/releases/latest/download/linpeas.sh
```

### 2. Review the script
```bash
less linpeas.sh
```

### 3. Check file permissions
```bash
ls -l linpeas.sh
```

### 4. Run on your own authorized Linux lab
```bash
chmod +x linpeas.sh
./linpeas.sh
```

## 🔗 Official Links
- GitHub: https://github.com/peass-ng/PEASS-ng
- Documentation: https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS

## ⚠️ Disclaimer
Use LinPEAS only on your own Linux systems
or systems where you have explicit authorization.
Review findings responsibly.

---
**RK CYBER LAB | Ethical Hacking & Cyber Security**
