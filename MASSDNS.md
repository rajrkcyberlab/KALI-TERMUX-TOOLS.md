
# 🌐 MASSDNS – HIGH-PERFORMANCE DNS RESOLVER

MassDNS is a high-performance DNS stub resolver used for bulk DNS lookups and authorized reconnaissance.

## 🎯 Purpose
- Resolve multiple domain names.
- Perform bulk DNS lookups.
- Check A and AAAA records.
- Process domain lists.
- Save DNS lookup results.
- Support authorized security assessments.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install massdns -y
```

## 🔍 Check Installation

```bash
massdns -h
```

## 📂 Prepare Domain List

Create a file:

```bash
nano domains.txt
```

Add domains that you own or have permission to test.

## 🌐 Prepare DNS Resolver List

Create a file:

```bash
nano resolvers.txt
```

Add trusted DNS resolver IP addresses, one per line.

Example:

```text
1.1.1.1
8.8.8.8
```

## 🚀 Basic DNS Resolution

```bash
massdns -r resolvers.txt domains.txt
```

## 🔎 Check A Records

```bash
massdns -r resolvers.txt -t A domains.txt
```

## 🌍 Check AAAA Records

```bash
massdns -r resolvers.txt -t AAAA domains.txt
```

## 📂 Save Results

```bash
massdns -r resolvers.txt -o S -w results.txt domains.txt
```

## 📊 JSON Output

```bash
massdns -r resolvers.txt -o J -w results.json domains.txt
```

## ⚙️ Important Options

| Option | Purpose |
|---|---|
| `-r` | DNS resolver list |
| `-t` | DNS record type |
| `-o` | Output format |
| `-w` | Save output file |
| `-s` | Concurrent lookup limit |
| `-c` | Number of resolve attempts |
| `-q` | Quiet mode |
| `-h` | Display help |

## 🛡️ Ethical Use
- Resolve only authorized domain lists.
- Use trusted DNS resolvers.
- Avoid excessive DNS traffic.
- Respect resolver rate limits.
- Keep collected results secure.

## 🔗 Official Resources
- https://github.com/blechschmidt/massdns
- https://www.kali.org/tools/massdns/

---
**RK CYBER LAB | MASSDNS Documentation**
