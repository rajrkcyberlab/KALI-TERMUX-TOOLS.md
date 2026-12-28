
# ☠️ DNSUTILS - DNS INFORMATION TOOL

## RK CYBER LAB

### 🔍 About DNSUTILS

DNS utilities provide tools for checking
Domain Name System information.

Main commands:
- dig
- nslookup
- host

### 🌐 Official Documentation

https://bind9.readthedocs.io/

### 🐉 Kali Linux Installation

```bash
sudo apt update
sudo apt install dnsutils -y
```

### 📱 Termux Installation

```bash
pkg update
pkg install dnsutils -y
```

### ✅ Check Installation

```bash
dig -v
nslookup -version
```

### 🚀 Basic Commands

Find domain IP:

```bash
dig example.com
```

Check IPv4:

```bash
dig example.com A
```

Check IPv6:

```bash
dig example.com AAAA
```

Check mail records:

```bash
dig example.com MX
```

Check nameservers:

```bash
dig example.com NS
```

Use nslookup:

```bash
nslookup example.com
```

Use host:

```bash
host example.com
```

### 📚 Learning Resources

https://bind9.readthedocs.io/

### ⚠️ DISCLAIMER

Use DNS tools for educational purposes
and authorized security research.

---

## ☠️ RK CYBER LAB

LEARN • BUILD • SECURE
