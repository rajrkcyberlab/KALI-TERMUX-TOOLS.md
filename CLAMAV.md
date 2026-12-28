
# 🛡️ CLAMAV – Antivirus & Malware Scanner

**Tool Number:** 38  
**Category:** Antivirus / Malware Detection  
**Platform:** Windows / Linux / macOS  
**Developer:** Cisco Talos

## 📌 About ClamAV

ClamAV is an open-source antivirus engine used to detect
malware, viruses and other malicious files.

It is useful for defensive security, file scanning
and malware detection.

## ⭐ Features

- Virus detection
- Malware scanning
- File and directory scanning
- Signature database updates
- Command-line scanning
- Quarantine workflow support

## 🔗 Official Resources

- Website: https://www.clamav.net/
- GitHub: https://github.com/Cisco-Talos/clamav
- Documentation: https://docs.clamav.net/

## 💻 Installation – Kali Linux

Update packages:

```bash
sudo apt update
```

Install ClamAV:

```bash
sudo apt install clamav clamav-daemon -y
```

Update virus definitions:

```bash
sudo freshclam
```

Check version:

```bash
clamscan --version
```

## 🔍 Basic Usage

Scan a file:

```bash
clamscan sample.txt
```

Scan a folder:

```bash
clamscan -r ~/Downloads
```

Show only infected files:

```bash
clamscan -r -i ~/Downloads
```

## 📱 Termux

ClamAV may require a compatible build or additional
dependencies in Termux. Check package availability first.

## ⚠️ Disclaimer

Use ClamAV for defensive security and authorized
malware scanning. Do not open suspicious files.

**Project:** RK CYBER LAB
