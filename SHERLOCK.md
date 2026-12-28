
# 🕵️ SHERLOCK – Username OSINT Tool

**Tool Number:** 50  
**Category:** OSINT & Digital Footprint Research  
**Platform:** Linux / Windows / macOS  
**Language:** Python

## 📌 About Sherlock

Sherlock is an open-source OSINT tool used to search
for public profiles associated with a username
across supported websites.

It helps researchers study their own digital footprint
and understand publicly available online information.

## ⭐ Features

- Username searching
- Public profile discovery
- Multiple website checks
- Results reporting
- Command-line interface
- OSINT research support

## 🔗 Official Resources

- GitHub: https://github.com/sherlock-project/sherlock

## 💻 Installation – Kali Linux

Update your system:

```bash
sudo apt update
```

Install Git and Python tools:

```bash
sudo apt install git python3 python3-venv pipx -y
```

Clone the official repository:

```bash
git clone https://github.com/sherlock-project/sherlock.git
```

Enter the folder:

```bash
cd sherlock
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install Sherlock:

```bash
python -m pip install .
```

## 🔍 Basic Usage

Display help:

```bash
sherlock --help
```

Search your own username:

```bash
sherlock YOUR_USERNAME
```

Replace `YOUR_USERNAME` with your own test username.

## 📱 Termux

Termux compatibility may vary.
Use the official installation instructions and
compatible Python dependencies.

## 🧪 Learning Practice

- Check your own public usernames.
- Review your online digital footprint.
- Learn how public profiles can be discovered.
- Verify results manually before drawing conclusions.

## ⚠️ Disclaimer

Use Sherlock for legitimate OSINT research and
checking your own public digital footprint.

Do not use it to stalk, harass or target individuals.

**Project:** RK CYBER LAB
