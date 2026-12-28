
# 🔍 OSQUERY – Operating System Monitoring

**Tool Number:** 36  
**Category:** System Monitoring & Security  
**Platform:** Windows / Linux / macOS  
**Developer:** osquery Project

## 📌 About OSQuery

OSQuery is an open-source tool that allows security
professionals to inspect operating system information
using SQL-based queries.

It converts system information into tables that can
be queried like a database.

## ⭐ Features

- System information monitoring
- Running process inspection
- Installed software inventory
- User and group information
- Network connection inspection
- Security auditing
- SQL-based queries

## 🔗 Official Resources

- GitHub: https://github.com/osquery/osquery
- Website: https://osquery.io/
- Documentation: https://osquery.readthedocs.io/

## 💻 Installation – Kali Linux

Update packages:

```bash
sudo apt update
```

Check package availability:

```bash
apt search osquery
```

Follow the official installation guide for your
Kali Linux version.

## 🐧 Basic Usage

Start the interactive shell:

```bash
osqueryi
```

Example query – Operating system information:

```sql
SELECT name, version FROM os_version;
```

Example query – Running processes:

```sql
SELECT pid, name FROM processes LIMIT 10;
```

Exit:

```sql
.quit
```

## 📱 Termux

Native Termux support may vary.
Check the official documentation for supported builds.

## ⚠️ Disclaimer

Use OSQuery only on systems you own or are authorized
to monitor. Protect collected system information.

**Project:** RK CYBER LAB
