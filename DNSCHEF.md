
# 🍳 DNSCHEF

DNSChef is a configurable DNS proxy for penetration testers and malware analysts.

## 🎯 Purpose
- Analyze DNS requests and responses.
- Test DNS behavior in an authorized lab.
- Study malware network communication.
- Modify DNS responses for controlled testing.
- Record DNS activity in log files.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install dnschef -y
```

## 🔍 Check Installation

```bash
dnschef --help
```

## 🧪 Start Local DNS Proxy

Run DNSChef on the local loopback interface:

```bash
sudo dnschef -i 127.0.0.1 -p 5353
```

## 🧪 Safe Local DNS Response Test

In a separate terminal, run DNSChef for a test domain:

```bash
sudo dnschef -i 127.0.0.1 -p 5353 --fakeip 192.0.2.1 --fakedomains test.example
```

The address `192.0.2.1` is reserved for documentation and examples.

## 📂 Save Activity to Log

```bash
sudo dnschef -i 127.0.0.1 -p 5353 --logfile dnschef.log
```

## ⚙️ Important Options

| Option | Purpose |
|---|---|
| `-h` | Display help |
| `-i` | Select listening interface |
| `-p` | Select listening port |
| `--fakeip` | Set a test IP response |
| `--fakedomains` | Specify domains for fake responses |
| `--truedomains` | Specify domains for real responses |
| `--logfile` | Save activity to a log |
| `-t` | Use TCP DNS proxy |
| `-6` | Enable IPv6 mode |

## 🛡️ Ethical Use
- Use only your own lab systems.
- Do not redirect other people's DNS traffic.
- Never modify DNS settings on networks without permission.
- Use DNSChef for authorized testing and defensive analysis.

## 🔗 Official Resources
- https://github.com/iphelix/dnschef
- https://www.kali.org/tools/dnschef/

---
**RK CYBER LAB | DNSCHEF Documentation**
