
# 🌐 DNS2TCP

DNS2TCP is a DNS tunneling utility that encapsulates TCP sessions inside DNS packets.

## 🎯 Purpose
- Learn DNS tunneling concepts.
- Understand TCP-over-DNS communication.
- Study DNS traffic in security labs.
- Learn network security monitoring.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install dns2tcp -y
```

## 🔍 Check Installation

```bash
dns2tcpc
```

## 📖 Client Help

```bash
dns2tcpc -h
```

## 📖 Server Help

```bash
dns2tcpd -h
```

## 🧪 Lab Configuration

DNS2TCP has two components:

- `dns2tcpd` – Server component.
- `dns2tcpc` – Client component.

Use only an isolated lab, your own DNS domain and systems you are authorized to test.

## 🛡️ Defensive Monitoring

Look for:
- Unusual DNS traffic volume.
- Unexpected DNS TXT queries.
- Repeated DNS requests to unknown domains.
- Long or unusual DNS query names.

## ⚠️ Security Warning

DNS tunneling can be misused to bypass network controls. Never use it to evade an organization's firewall or access unauthorized systems.

## 🔗 Official Resources

- https://www.kali.org/tools/dns2tcp/
- https://gitlab.com/kalilinux/packages/dns2tcp

---
**RK CYBER LAB | DNS2TCP Documentation**
