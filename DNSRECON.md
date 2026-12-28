
# 🌐 DNSRECON – DNS Enumeration Tool

## 📌 About
DNSRecon is an open-source DNS enumeration tool.
It helps security researchers inspect DNS records
and understand domain configurations.

## 🎯 Features
- DNS record enumeration
- A, AAAA and MX record lookup
- NS record discovery
- TXT record inspection
- DNSSEC information
- Zone transfer testing
- Domain security assessment

## 💻 Installation – Kali Linux

```bash
sudo apt update
sudo apt install dnsrecon -y
```

## 🚀 Basic Commands

Check help:

```bash
dnsrecon -h
```

Check version:

```bash
dnsrecon --version
```

Enumerate DNS records for your own domain:

```bash
dnsrecon -d example.com
```

Save results to a file:

```bash
dnsrecon -d example.com -t std --xml dns-report.xml
```

## 🔍 Basic Workflow

1. Open Kali Linux terminal.
2. Check DNSRecon installation.
3. Enter a domain you own or are authorized to assess.
4. Review discovered DNS records.
5. Check for configuration issues.
6. Save the report.
7. Document security recommendations.

## 🧪 Practice
- Inspect your own domain's DNS records.
- Understand A and AAAA records.
- Review MX and NS records.
- Learn about TXT records.
- Prepare a DNS security report.

## 🔐 Uses
- DNS security assessment
- Domain reconnaissance
- Network administration
- Security auditing
- Cybersecurity education

## ⚠️ Disclaimer
Use DNSRecon only for authorized domain research.
Do not attempt unauthorized DNS zone transfers
or access to third-party infrastructure.

## 👨‍💻 Project
RK CYBER LAB
