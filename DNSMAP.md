
# 🔎 DNSMAP

DNSMAP is a DNS subdomain enumeration tool used by security professionals to discover common subdomains of a domain.

## 🎯 Purpose
- Discover common subdomains.
- Perform DNS enumeration.
- Use built-in or custom wordlists.
- Save results in TXT or CSV format.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install dnsmap -y
```

## 🔍 Check Installation

```bash
dnsmap
```

## 📖 Help

```bash
man dnsmap
```

## 🚀 Basic Usage

Only scan a domain that you own or have permission to test.

```bash
dnsmap your-owned-domain.com
```

## 📂 Save Results in TXT

```bash
dnsmap your-owned-domain.com -r results.txt
```

## 📊 Save Results in CSV

```bash
dnsmap your-owned-domain.com -c results.csv
```

## 📚 Use a Custom Wordlist

```bash
dnsmap your-owned-domain.com -w wordlist.txt
```

## ⏱️ Add Query Delay

```bash
dnsmap your-owned-domain.com -d 300
```

## ⚙️ Important Options

| Option | Purpose |
|---|---|
| `-w` | Custom wordlist |
| `-r` | Save TXT results |
| `-c` | Save CSV results |
| `-d` | Set query delay |
| `-i` | Ignore specified IP addresses |

## 🛡️ Ethical Use
- Scan only authorized domains.
- Respect the domain owner's permission.
- Do not use discovered information for unauthorized access.

## 🔗 Official Resources
- https://www.kali.org/tools/dnsmap/
- https://github.com/resurrecting-open-source-projects/dnsmap

---
**RK CYBER LAB | DNSMAP Documentation**
