
# 🌐 DNSX – DNS TOOLKIT

DNSX is a fast and multi-purpose DNS toolkit developed by ProjectDiscovery.

## 🎯 Purpose
- DNS record lookup.
- Subdomain resolution.
- DNS reconnaissance.
- Check A, AAAA, MX, NS and TXT records.
- Filter wildcard DNS responses.
- Save DNS scan results.

## 💻 Installation (Kali Linux)

```bash
sudo apt update
sudo apt install dnsx -y
```

## 🔍 Check Installation

```bash
dnsx -version
```

## 📖 Help Command

```bash
dnsx -h
```

## 🚀 Basic DNS Lookup

Use only domains you own or are authorized to assess.

```bash
echo your-owned-domain.com | dnsx
```

## 🔎 Check A Records

```bash
echo your-owned-domain.com | dnsx -a -resp
```

## 📧 Check MX Records

```bash
echo your-owned-domain.com | dnsx -mx
```

## 🌐 Check NS Records

```bash
echo your-owned-domain.com | dnsx -ns
```

## 📝 Check TXT Records

```bash
echo your-owned-domain.com | dnsx -txt
```

## 📂 Check a List of Domains

```bash
dnsx -l domains.txt
```

## 💾 Save Results

```bash
dnsx -l domains.txt -o dnsx-results.txt
```

## 📊 JSON Output

```bash
dnsx -l domains.txt -json -o dnsx-results.json
```

## ⚙️ Important Options

| Option | Purpose |
|---|---|
| `-l` | Input domain list |
| `-d` | Domain input |
| `-w` | Wordlist input |
| `-a` | Query A records |
| `-aaaa` | Query AAAA records |
| `-mx` | Query MX records |
| `-ns` | Query NS records |
| `-txt` | Query TXT records |
| `-o` | Save output |
| `-json` | JSON output |
| `-h` | Help |

## 🛡️ Ethical Use
- Test only authorized domains.
- Respect DNS query limits.
- Do not perform unauthorized reconnaissance.
- Protect collected DNS information.

## 🔗 Official Resources
- https://github.com/projectdiscovery/dnsx
- https://docs.projectdiscovery.io/opensource/dnsx
- https://www.kali.org/tools/dnsx/

---
**RK CYBER LAB | DNSX Documentation**
