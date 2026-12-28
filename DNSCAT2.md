
# 🔐 DNSCAT2

DNSCAT2 is a DNS tunneling tool used in cybersecurity labs to understand DNS-based communication and test network security monitoring.

## 🎯 Purpose
- Understand DNS tunneling.
- Study DNS traffic.
- Perform authorized security lab testing.
- Learn how encrypted DNS communication works.
- Help security teams understand suspicious DNS activity.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install dnscat2 -y
```

## 🔍 Check Installation

```bash
dnscat --help
```

## 📌 Check Version

```bash
dnscat --version
```

## 🧪 Lab Safety
DNSCAT2 can create encrypted communication tunnels. Use it only in an isolated lab that you own or have explicit permission to test.

## 🛡️ Defensive Monitoring
Security teams can monitor:
- Unusual DNS request volumes.
- Unexpected TXT and CNAME queries.
- Repeated requests to unknown domains.
- Unusual DNS traffic patterns.

## ⚠️ Important
- Never use this tool on systems without permission.
- Do not create tunnels through networks you do not control.
- Follow your organization's security policies.

## 🔗 Official Resources
- https://github.com/iagox86/dnscat2
- https://www.kali.org/tools/dnscat2/

---
**RK CYBER LAB | DNSCAT2 Documentation**
