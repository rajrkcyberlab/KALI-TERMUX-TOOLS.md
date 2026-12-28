
# 🕵️ MAIGRET – OSINT Username Search Tool

**Tool Number:** 51  
**Category:** OSINT & Digital Footprint Research  
**Platform:** Linux / Windows / macOS  
**Language:** Python

## 📌 About Maigret

Maigret is an open-source OSINT tool used to search
for public profiles associated with usernames across
many websites.

It helps researchers investigate publicly available
digital footprints.

## ⭐ Features

- Username searches
- Public profile discovery
- Multiple website checks
- Report generation
- HTML report support
- JSON output support
- OSINT investigation

## 🔗 Official Resources

- GitHub: https://github.com/soxoj/maigret

## 💻 Installation – Kali Linux

Update packages:

```bash
sudo apt update
```

Install Git and Python:

```bash
sudo apt install git python3 python3-pip python3-venv -y
```

Clone the official repository:

```bash
git clone https://github.com/soxoj/maigret.git
```

Enter the folder:

```bash
cd maigret
```

Create virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install Maigret:

```bash
python -m pip install .
```

## 🔍 Basic Usage

Check available options:

```bash
maigret --help
```

Search your own username:

```bash
maigret YOUR_USERNAME
```

Replace `YOUR_USERNAME` with your own test username.

## 📱 Termux

Compatibility depends on Python dependencies.
Follow the official installation documentation.

## 🧪 Learning Practice

- Search your own public username.
- Review your digital footprint.
- Verify profile matches manually.
- Learn how OSINT reports are generated.

## ⚠️ Disclaimer

Use Maigret for authorized OSINT research and
your own digital footprint checks.

Do not use it for stalking, harassment or targeting people.

**Project:** RK CYBER LAB
