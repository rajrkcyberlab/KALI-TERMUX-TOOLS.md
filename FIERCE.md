
# 🔥 FIERCE – DNS RECONNAISSANCE

Fierce is a DNS reconnaissance tool used to discover hostnames and IP address information associated with a domain.

## 🎯 Purpose
- Discover domain subdomains.
- Find DNS hostnames.
- Identify associated IP addresses.
- Perform DNS reconnaissance.
- Support authorized security assessments.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install fierce -y
```

## 🔍 Check Installation

```bash
fierce --help
```

## 🚀 Basic Scan

Use only a domain that you own or have permission to test.

```bash
fierce --domain your-owned-domain.com
```

## 🔎 Check Specific Subdomains

```bash
fierce --domain your-owned-domain.com --subdomains www mail admin
```

## 📂 Use a Custom Subdomain List

```bash
fierce --domain your-owned-domain.com --subdomain-file subdomains.txt
```

## 🌐 Specify DNS Server

```bash
fierce --domain your-owned-domain.com --dns-servers 8.8.8.8
```

## ⏱️ Add Query Delay

```bash
fierce --domain your-owned-domain.com --delay 1
```

## 💾 Save Scan Results

```bash
fierce --domain your-owned-domain.com > fierce-results.txt
```

## ⚙️ Important Options

| Option | Purpose |
|---|---|
| `--domain` | Specify domain |
| `--subdomains` | Specify subdomains |
| `--subdomain-file` | Load subdomain list |
| `--dns-servers` | Specify DNS server |
| `--delay` | Set query delay |
| `--wide` | Expand discovered IP scanning |
| `--help` | Display help |

## 🛡️ Ethical Use
- Scan only authorized domains.
- Respect DNS infrastructure and rate limits.
- Do not perform unauthorized reconnaissance.
- Keep scan results secure.

## 🔗 Official Resources
- https://github.com/mschwager/fierce
- https://www.kali.org/tools/fierce/

---
**RK CYBER LAB | FIERCE Documentation**
