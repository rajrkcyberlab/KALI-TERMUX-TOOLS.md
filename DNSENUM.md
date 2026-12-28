
# 🌐 DNSENUM – DNS Enumeration Tool

## 📌 About
DNSenum is an open-source DNS enumeration tool.
It helps security researchers collect DNS information
about domains during authorized assessments.

## 🎯 Features
- DNS record enumeration
- Domain information gathering
- Name server discovery
- MX record lookup
- Subdomain discovery
- WHOIS information
- DNS configuration research

## 💻 Installation – Kali Linux

```bash
sudo apt update
sudo apt install dnsenum -y
```

## 🚀 Basic Commands

Check help:

```bash
dnsenum --help
```

Check version:

```bash
dnsenum --version
```

Enumerate your own test domain:

```bash
dnsenum example.com
```

Save results:

```bash
dnsenum --output dnsenum-report.xml example.com
```

## 🔍 Basic Workflow

1. Open Kali Linux terminal.
2. Check DNSenum installation.
3. Enter your own test domain.
4. Review DNS records.
5. Examine name server information.
6. Save the report.
7. Document any configuration issues.

## 🧪 Practice
- Inspect your own domain.
- Learn A and AAAA records.
- Understand MX and NS records.
- Review DNS configuration.
- Prepare a DNS investigation report.

## 🔐 Uses
- DNS security assessment
- Domain reconnaissance
- Network administration
- Security auditing
- Cybersecurity education

## ⚠️ Disclaimer
Use DNSenum only on domains you own
or have permission to assess.
Respect applicable laws and service policies.

## 👨‍💻 Project
RK CYBER LAB
