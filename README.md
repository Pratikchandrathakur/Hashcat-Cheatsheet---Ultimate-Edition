# 🔐 Hashcat Cheatsheet - Ultimate Edition
**The Comprehensive Guide to Hash Cracking with Hashcat**

[![Hashcat](https://img.shields.io/badge/Hashcat-Latest-green?style=for-the-badge&logo=hackaday&logoColor=white)](https://hashcat.net/hashcat/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> ⚠️ **Disclaimer**: This cheatsheet is intended for authorized security testing, CTF competitions, and educational purposes only. Always obtain proper authorization before attempting to crack hashes.

---

## 📋 Table of Contents

- [Quick Start](#-quick-start)
- [Hash Identification](#-hash-identification)
- [Attack Modes](#-attack-modes)
- [Performance Optimization](#-performance-optimization)
- [Charsets & Masks](#-charsets--masks)
- [Rule-Based Attacks](#-rule-based-attacks)
- [Hash Types Reference](#-hash-types-reference)
  - [Operating Systems](#operating-systems)
  - [Web Applications](#web-applications)
  - [Databases](#databases)
  - [Network Protocols](#network-protocols)
  - [Archives & Documents](#archives--documents)
  - [Cryptocurrency](#cryptocurrency)
  - [Password Managers](#password-managers)
- [Hash Extraction Tools](#-hash-extraction-tools)
- [Wordlists & Resources](#-wordlists--resources)
- [Advanced Techniques](#-advanced-techniques)
- [Real-World Scenarios](#-real-world-scenarios)
- [Troubleshooting](#-troubleshooting)
- [Quick Reference](#-quick-reference)

---

## 🚀 Quick Start

### Basic Syntax
```bash
hashcat [options] hashfile [dictionary|mask|directory]
```

### Your First Crack
```bash
# Crack MD5 hash using rockyou wordlist
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

# With output file
hashcat -m 0 -a 0 hash.txt /usr/share/wordlists/rockyou.txt -o cracked.txt
```

### Show Cracked Passwords
```bash
hashcat -m 0 hash.txt --show
```

---

## 🔍 Hash Identification

### Using hash-identifier
```bash
hash-identifier
# Or
hashid -m <hash>
```

### Common Hash Prefixes
| Prefix | Hash Type | Hashcat Mode |
|--------|-----------|--------------|
| `$1$` | md5crypt (MD5 Unix) | 500 |
| `$2a$`, `$2b$`, `$2y$` | bcrypt | 3200 |
| `$5$` | sha256crypt (SHA256 Unix) | 7400 |
| `$6$` | sha512crypt (SHA512 Unix) | 1800 |
| `$apr1$` | Apache MD5 | 1600 |
| `$P$`, `$H$` | phpBB3/WordPress | 400 |
| `$S$` | Drupal 7 | 7900 |
| `$krb5tgs$23$` | Kerberos 5 TGS-REP (RC4) | 13100 |
| `$krb5tgs$17$` | Kerberos 5 TGS-REP (AES128) | 19600 |
| `$krb5tgs$18$` | Kerberos 5 TGS-REP (AES256) | 19700 |
| `$krb5asrep$23$` | Kerberos 5 AS-REP (RC4) | 18200 |
| `$office$` | MS Office | 9400-9600 |
| `$zip2$` | WinZip | 13600 |
| `$rar5$` | RAR5 | 13000 |
| `$7z$` | 7-Zip | 11600 |
| `$argon2i$`, `$argon2d$`, `$argon2id$` | Argon2 | 32500 |

### Hash Length Reference
| Length | Possible Hash Types |
|--------|---------------------|
| 32 | MD5, NTLM, MD4 |
| 40 | SHA1, MySQL5 |
| 56 | SHA224 |
| 64 | SHA256, RIPEMD-256 |
| 96 | SHA384 |
| 128 | SHA512 |

### Example Hashes
📎 https://hashcat.net/wiki/doku.php?id=example_hashes

---

## ⚔️ Attack Modes

### Mode 0: Dictionary Attack
```bash
# Basic dictionary attack
hashcat -m <hash_type> -a 0 hashes.txt wordlist.txt

# With rules
hashcat -m <hash_type> -a 0 hashes.txt wordlist.txt -r rules/best64.rule

# Multiple wordlists
hashcat -m <hash_type> -a 0 hashes.txt wordlist1.txt wordlist2.txt
```

### Mode 1: Combination Attack
Combines words from two wordlists
```bash
# word1 + word2
hashcat -m <hash_type> -a 1 hashes.txt wordlist1.txt wordlist2.txt

# With rules applied to each side
hashcat -m <hash_type> -a 1 hashes.txt wordlist1.txt wordlist2.txt -j '$-' -k '$!'
```

### Mode 3: Brute-Force/Mask Attack
```bash
# 8 character lowercase
hashcat -m <hash_type> -a 3 hashes.txt ? l?l?l?l? l?l?l?l

# With increment (1-8 chars)
hashcat -m <hash_type> -a 3 hashes.txt ?a?a?a?a?a?a?a?a --increment --increment-min=1

# Custom charset (uppercase + numbers)
hashcat -m <hash_type> -a 3 hashes.txt -1 ? u? d ? 1? 1?1?1?1? 1
```

### Mode 6: Hybrid (Wordlist + Mask)
```bash
# word + 4 digits
hashcat -m <hash_type> -a 6 hashes.txt wordlist.txt ? d?d?d?d

# word + special + 2 digits
hashcat -m <hash_type> -a 6 hashes.txt wordlist. txt ?s? d? d
```

### Mode 7: Hybrid (Mask + Wordlist)
```bash
# 4 digits + word
hashcat -m <hash_type> -a 7 hashes.txt ? d?d?d?d wordlist.txt
```

### Mode 9: Association Attack
```bash
# Uses username: hash format with hints
hashcat -m <hash_type> -a 9 hashes.txt wordlist.txt
```

---

## ⚡ Performance Optimization

### MAX POWER Configuration
```bash
--force -O -w 4 --opencl-device-types 1,2
```

| Flag | Description |
|------|-------------|
| `--force` | Ignore warnings (use with caution) |
| `-O` | Enable optimized kernels (limits password length to 32) |
| `-w 4` | Workload profile: Nightmare (highest performance) |
| `--opencl-device-types 1,2` | Use both GPU and CPU |

### Workload Profiles (-w)
| Profile | Name | Description | Desktop Impact |
|---------|------|-------------|----------------|
| 1 | Low | Minimal resource usage | None |
| 2 | Default | Balanced | Slight lag |
| 3 | High | High performance | Noticeable lag |
| 4 | Nightmare | Maximum performance | Unusable |

### GPU Optimization
```bash
# Force specific GPU
hashcat -D 2 -d 1 ... 

# Multiple GPUs
hashcat -D 2 -d 1,2,3 ... 

# Temperature control
hashcat --hwmon-temp-abort=90 ... 

# Benchmark
hashcat -b

# Benchmark specific hash
hashcat -b -m 1000
```

### Memory & Performance Tuning
```bash
# Limit memory usage
hashcat --backend-vector-width=1

# Skip GPU memory test
hashcat --backend-ignore-cuda

# Status timer
hashcat --status --status-timer=10
```

---

## 🎭 Charsets & Masks

### Built-in Charsets
| Charset | Characters | Description |
|---------|------------|-------------|
| `?l` | a-z | Lowercase letters |
| `?u` | A-Z | Uppercase letters |
| `?d` | 0-9 | Digits |
| `?s` | `«space»!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~` | Special characters |
| `?a` | ?l?u?d?s | All printable ASCII |
| `?b` | 0x00-0xff | All bytes |
| `?h` | 0-9a-f | Lowercase hex |
| `?H` | 0-9A-F | Uppercase hex |

### Custom Charsets
```bash
# -1 through -4 for custom charsets
hashcat -m 0 -a 3 -1 ?l?u -2 ?d?s hash.txt ? 1?1?1?2?2

# Specific characters
hashcat -m 0 -a 3 -1 abc123 hash.txt ?1?1?1?1
```

### Common Password Patterns
```bash
# Password + 4 digits (Password1234)
hashcat -m 0 -a 6 hash.txt wordlist.txt ?d?d? d?d

# Capital + lowercase + digits (Admin123)
hashcat -m 0 -a 3 hash.txt ?u?l?l?l?l? d?d? d

# Word + year (summer2024)
hashcat -m 0 -a 6 hash.txt wordlist.txt 20? d?d

# Special + word + digits (! Password1)
hashcat -m 0 -a 3 -1 ?s hash.txt ? 1?u?l?l?l?l?l?l?d

# Common patterns file
# Save patterns in masks. hcmask: 
# ? u?l?l?l?l?l? d?d
# ?u?l?l?l?l?l?l?d?d
# ?u?l?l?l?l?l? d?d?d? d
hashcat -m 0 -a 3 hash.txt masks.hcmask
```

---

## 📐 Rule-Based Attacks

### Using Rules
```bash
# Single rule file
hashcat -m 0 -a 0 hash.txt wordlist.txt -r rules/best64.rule

# Multiple rules (stacking)
hashcat -m 0 -a 0 hash.txt wordlist.txt -r rules/best64.rule -r rules/toggles1.rule

# Generate random rules
hashcat -m 0 -a 0 hash. txt wordlist.txt -g 10000
```

### Best Rule Files
| Rule File | Description | Location |
|-----------|-------------|----------|
| best64.rule | Most effective 64 rules | hashcat/rules/ |
| rockyou-30000.rule | Top 30000 rules | hashcat/rules/ |
| dive.rule | Comprehensive ruleset | hashcat/rules/ |
| OneRuleToRuleThemAll.rule | Combined best rules | [NotSoSecure](https://github.com/NotSoSecure/password_cracking_rules) |
| Hob0Rules | Optimized rules | [Hob0Rules](https://github.com/praetorian-inc/Hob0Rules) |
| nsa-rules | Large effective set | [nsa-rules](https://github.com/NSAKEY/nsa-rules) |

### Rule Syntax Quick Reference
| Rule | Description | Example |
|------|-------------|---------|
| `:` | Do nothing | pass → pass |
| `l` | Lowercase all | PASS → pass |
| `u` | Uppercase all | pass → PASS |
| `c` | Capitalize first | pass → Pass |
| `C` | Lowercase first, uppercase rest | pASS → Pass |
| `t` | Toggle case | PaSs → pAsS |
| `r` | Reverse | pass → ssap |
| `d` | Duplicate | pass → passpass |
| `$X` | Append character X | pass$!  → pass!  |
| `^X` | Prepend character X | pass^! → ! pass |
| `sXY` | Replace X with Y | passso1 → pa11 |
| `@X` | Remove all X | pass@s → pa |
| `[` | Delete first character | pass → ass |
| `]` | Delete last character | pass → pas |

### Custom Rule Examples
```bash
# Create custom. rule file
echo '$1' >> custom.rule       # Append 1
echo '$!' >> custom.rule       # Append ! 
echo 'c$1$!' >> custom.rule    # Capitalize + append 1! 
echo 'u$2$0$2$4' >> custom.rule # Uppercase + append 2024
```

---

## 📚 Hash Types Reference

### Operating Systems

#### Linux/Unix Hashes
| Mode | Name | Example Hash |
|------|------|--------------|
| 500 | md5crypt, MD5(Unix) $1$ | `$1$28772684$iEwNOgGugqO9. bIz5sk8k/` |
| 3200 | bcrypt $2*$ | `$2a$05$LhayLxezLhK1LhWvKxCyLOj0j1u. Kj0jZ0pEmm134uzrQlFvQJLF6` |
| 7400 | sha256crypt $5$ | `$5$rounds=5000$GX7BopJZJxPc/KEK$le16UF8I2Anb. rOrn22AUPWvzUETDGefUmAV8AZkGcD` |
| 1800 | sha512crypt $6$ | `$6$52450745$k5ka2p8bFuSmoVT1tzOyyuaREkkKBcCNqoDKzYiJL9RaE8yMnPgh2XzzF0NDrUhgrcLwg78xs1w5pJiypEdFX/` |
| 1500 | descrypt | `48c/R8JAv757A` |

#### Windows Hashes
| Mode | Name | Description |
|------|------|-------------|
| 1000 | NTLM | Current Windows hash |
| 3000 | LM | Legacy Windows (weak) |
| 5600 | NetNTLMv2 | Network authentication |
| 5500 | NetNTLMv1 | Legacy network auth |
| 27100 | NetNTLMv2 (NT) | NetNTLMv2 with NT hash |

#### macOS Hashes
| Mode | Name |
|------|------|
| 122 | macOS v10.4, v10.5, v10.6 |
| 1722 | macOS v10.7 |
| 7100 | macOS v10.8+ PBKDF2-SHA512 |
| 16300 | Apple Secure Notes |

### Web Applications

| Mode | Application | Hash Format |
|------|-------------|-------------|
| 400 | WordPress/phpBB3 | `$P$984478476IagS59wHZvyQMArzfx58u. ` |
| 2811 | MyBB 1.2+, IPB2+ | md5(md5($salt).md5($pass)) |
| 2612 | PHPS | `$PHPS$34323438373734$5b07e065b9d78d69603e71201c6cf29f` |
| 121 | SMF >= v1.1 | SHA1(strtolower($user).$pass) |
| 11 | Joomla < 2.5.18 | `19e0e8d91c722e7091ca7a6a6fb0f4fa: 54718031842521651757785603028777` |
| 400 | Joomla >= 2.5.18 | Uses phpass |
| 7900 | Drupal7 | `$S$C33783772bRXEx1aCsvY. dqgaaSu76XmVlKrW9Qu8IQlvxHlmzLf` |
| 10000 | Django PBKDF2-SHA256 | `pbkdf2_sha256$20000$... ` |
| 124 | Django SHA1 | `sha1$salt$hash` |
| 1421 | hMailServer | `8fe7ca27a17adc337cd892b1d959b4e487b8f0ef09e32214f44fb1b07e461c532e9ec3` |
| 12001 | Atlassian (PBKDF2-HMAC-SHA1) | `{PKCS5S2}... ` |

#### Modern Hashes
| Mode | Name | Description |
|------|------|-------------|
| 3200 | bcrypt | Very slow, GPU resistant |
| 32500 | Argon2 | Memory-hard, very secure |
| 10900 | PBKDF2-HMAC-SHA256 | Key derivation |
| 10000 | Django PBKDF2-SHA256 | Django default |

### Databases

| Mode | Database | Notes |
|------|----------|-------|
| 12 | PostgreSQL | MD5 with username salt |
| 131 | MSSQL 2000 | 0x0100...  format |
| 132 | MSSQL 2005 | 0x0100... format |
| 1731 | MSSQL 2012/2014 | 0x0200... format |
| 200 | MySQL323 | Old MySQL |
| 300 | MySQL4. 1/5 | SHA1(SHA1(pass)) |
| 3100 | Oracle 7+ | DES-based |
| 112 | Oracle 11g | SHA1 + salt |
| 12300 | Oracle 12c | PBKDF2 |
| 8000 | Sybase ASE | 0xc007... format |
| 1100 | Domain Cached Credentials | mscash |
| 2100 | Domain Cached Credentials 2 | mscash2 |
| 28600 | PostgreSQL SCRAM-SHA-256 | Modern PostgreSQL |
| 24100 | MongoDB ServerKey SCRAM-SHA-1 | MongoDB auth |
| 24200 | MongoDB ServerKey SCRAM-SHA-256 | MongoDB auth |

### Network Protocols

#### Kerberos
| Mode | Type | Identifier |
|------|------|------------|
| 7500 | Kerberos 5 AS-REQ Pre-Auth etype 23 | RC4-HMAC |
| 13100 | Kerberos 5 TGS-REP etype 23 | $krb5tgs$23$ |
| 18200 | Kerberos 5 AS-REP etype 23 | $krb5asrep$23$ |
| 19600 | Kerberos 5 TGS-REP etype 17 | $krb5tgs$17$ (AES128) |
| 19700 | Kerberos 5 TGS-REP etype 18 | $krb5tgs$18$ (AES256) |
| 19800 | Kerberos 5 Pre-Auth etype 17 | AES128 |
| 19900 | Kerberos 5 Pre-Auth etype 18 | AES256 |

#### Wireless
| Mode | Type | Tool to Extract |
|------|------|-----------------|
| 22000 | WPA-PBKDF2-PMKID+EAPOL | hcxdumptool |
| 22001 | WPA-PMK-PMKID+EAPOL | hcxdumptool |
| 16800 | WPA-PMKID-PBKDF2 | hcxdumptool |
| 16801 | WPA-PMKID-PMK | hcxdumptool |

#### Other Protocols
| Mode | Protocol |
|------|----------|
| 16100 | TACACS+ |
| 11500 | CRC32 |
| 23 | Skype |
| 8300 | DNSSEC NSEC3 |
| 25100 | SNMPv3 HMAC-MD5-96 |
| 25200 | SNMPv3 HMAC-SHA1-96 |
| 26610 | SNMP v3 HMAC-SHA224-128 |
| 26620 | SNMP v3 HMAC-SHA256-192 |
| 26630 | SNMP v3 HMAC-SHA384-256 |
| 26640 | SNMP v3 HMAC-SHA512-384 |
| 15000 | FileZilla Server >= 0.9.55 |
| 5300 | IKE-PSK MD5 |
| 5400 | IKE-PSK SHA1 |
| 25400 | PDF 1.4 - 1.6 (Acrobat 5 - 8) - edit password |

### Archives & Documents

#### Archives
| Mode | Format | Notes |
|------|--------|-------|
| 11600 | 7-Zip | Use 7z2john |
| 12500 | RAR3-hp | Use rar2john |
| 13000 | RAR5 | Use rar2john |
| 23700 | RAR3-p (Compressed) | |
| 23800 | RAR3-p (Uncompressed) | |
| 13600 | WinZip | Use zip2john |
| 17200 | PKZIP (Compressed) | |
| 17220 | PKZIP (Compressed Multi-File) | |
| 17225 | PKZIP (Mixed Multi-File) | |
| 17230 | PKZIP (Compressed Multi-File Checksum-Only) | |
| 20500 | PKZIP Master Key | |
| 20510 | PKZIP Master Key (6 byte optimization) | |
| 14700 | iTunes backup < 10.0 | |
| 14800 | iTunes backup >= 10.0 | |

#### Microsoft Office
| Mode | Version |
|------|---------|
| 9700 | MS Office <= 2003 $0/$1 MD5+RC4 |
| 9710 | MS Office <= 2003 $0/$1 MD5+RC4 collider #1 |
| 9720 | MS Office <= 2003 $0/$1 MD5+RC4 collider #2 |
| 9800 | MS Office <= 2003 $3/$4 SHA1+RC4 |
| 9810 | MS Office <= 2003 $3 SHA1+RC4 collider #1 |
| 9820 | MS Office <= 2003 $3 SHA1+RC4 collider #2 |
| 9400 | MS Office 2007 |
| 9500 | MS Office 2010 |
| 9600 | MS Office 2013 |
| 25300 | MS Office 2016 - SheetProtection |

#### PDF
| Mode | Version |
|------|---------|
| 10400 | PDF 1.1 - 1.3 (Acrobat 2 - 4) |
| 10410 | PDF 1.1 - 1.3 (Acrobat 2 - 4) collider #1 |
| 10420 | PDF 1.1 - 1.3 (Acrobat 2 - 4) collider #2 |
| 10500 | PDF 1.4 - 1.6 (Acrobat 5 - 8) |
| 10600 | PDF 1.7 Level 3 (Acrobat 9) |
| 10700 | PDF 1.7 Level 8 (Acrobat 10 - 11) |
| 25400 | PDF 1.4 - 1.6 (Acrobat 5 - 8) - edit password |

#### Other Documents
| Mode | Format |
|------|--------|
| 16200 | Apple Secure Notes |
| 18400 | Open Document Format (ODF) 1.2 SHA-256 + AES-256 |
| 18600 | Open Document Format (ODF) 1.1 SHA-1 + Blowfish |
| 23300 | Apple iWork |

### Cryptocurrency

| Mode | Type |
|------|------|
| 11300 | Bitcoin/Litecoin wallet. dat |
| 12700 | Blockchain My Wallet |
| 15200 | Blockchain My Wallet V2 |
| 18800 | Blockchain My Wallet Second Password |
| 16600 | Electrum Wallet (Salt-Type 1-3) |
| 21700 | Electrum Wallet (Salt-Type 4) |
| 21800 | Electrum Wallet (Salt-Type 5) |
| 15600 | Ethereum Wallet PBKDF2-HMAC-SHA256 |
| 15700 | Ethereum Wallet SCRYPT |
| 26600 | Metamask Wallet |
| 28501 | Bitcoin WIF private key (P2PKH) |
| 28502 | Bitcoin WIF private key (P2WPKH, Bech32) |
| 28503 | Bitcoin WIF private key (P2SH(P2WPKH)) |

### Password Managers

| Mode | Application |
|------|-------------|
| 6800 | LastPass |
| 13400 | KeePass 1/2 (without keyfile) |
| 23400 | Bitwarden |
| 16900 | Ansible Vault |
| 13711 | VeraCrypt PBKDF2-RIPEMD160 + XTS 512 bit |
| 13712 | VeraCrypt PBKDF2-RIPEMD160 + XTS 1024 bit |
| 13713 | VeraCrypt PBKDF2-RIPEMD160 + XTS 1536 bit (boot) |
| 29311-29343 | VeraCrypt (various) |
| 23100 | Apple Keychain |
| 16200 | Apple Secure Notes |

### Enterprise & Cloud

| Mode | Service |
|------|---------|
| 5300 | IKE-PSK MD5 |
| 5400 | IKE-PSK SHA1 |
| 16500 | JWT (JSON Web Token) |
| 29200 | Radmin 3 |
| 22911 | RSA/DSA/EC/OpenSSH Private Keys ($0$) |
| 22921 | RSA/DSA/EC/OpenSSH Private Keys ($6$) |
| 22931 | RSA/DSA/EC/OpenSSH Private Keys ($1$) |
| 22941 | RSA/DSA/EC/OpenSSH Private Keys ($4$) |
| 22951 | RSA/DSA/EC/OpenSSH Private Keys ($5$) |
| 24410 | PKCS#8 Private Keys (PBKDF2-HMAC-SHA1 + 3DES/AES) |
| 24420 | PKCS#8 Private Keys (PBKDF2-HMAC-SHA256 + 3DES/AES) |

---

## 🛠️ Hash Extraction Tools

### Windows Hash Extraction

#### From Live System
```bash
# Mimikatz
mimikatz # privilege::debug
mimikatz # sekurlsa::logonpasswords
mimikatz # lsadump::sam
mimikatz # lsadump:: dcsync /domain:target. local /all /csv

# Impacket secretsdump (remote)
impacket-secretsdump domain/user:password@target

# From DCSync
impacket-secretsdump -just-dc domain/user:password@dc-ip
```

#### From Offline Files
```bash
# NTDS. dit + SYSTEM extraction
impacket-secretsdump -system SYSTEM -ntds ntds.dit -hashes lmhash:nthash LOCAL -outputfile ntlm-extract

# SAM + SYSTEM extraction
impacket-secretsdump -sam SAM -system SYSTEM LOCAL
```

| File | Location | Purpose |
|------|----------|---------|
| SAM | C:\Windows\System32\config\SAM | Local user hashes |
| SYSTEM | C:\Windows\System32\config\SYSTEM | Encryption key |
| NTDS.dit | C:\Windows\NTDS\ntds.dit | AD database |
| SECURITY | C:\Windows\System32\config\SECURITY | LSA secrets |

### Linux Hash Extraction

```bash
# Unshadow (combine passwd and shadow)
unshadow /etc/passwd /etc/shadow > unshadowed.txt

# Direct extraction
sudo cat /etc/shadow | grep -v '!' | grep -v '*'
```

### Wireless Capture

```bash
# Modern method with hcxdumptool
hcxdumptool -i wlan0mon -o capture.pcapng --enable_status=1

# Convert to hashcat format
hcxpcapngtool -o hash.22000 capture.pcapng

# Legacy method (aircrack-ng)
airodump-ng -c [channel] --bssid [AP MAC] -w capture wlan0mon
# Deauth to capture handshake
aireplay-ng -0 1 -a [AP MAC] -c [Client MAC] wlan0mon
# Convert . cap to hashcat format
cap2hccapx capture.cap capture.hccapx  # Legacy
```

### Archive Password Extraction

```bash
# ZIP files
zip2john file.zip > zip. hash
# Clean format for hashcat
zip2john file.zip | cut -d ': ' -f 2 > clean.hash

# RAR files
rar2john file.rar > rar.hash

# 7z files
7z2john file.7z > 7z.hash

# PDF files
pdf2john file.pdf > pdf.hash

# Office documents
office2john file. docx > office.hash

# Keepass databases
keepass2john file.kdbx > keepass.hash
```

### SSH Key Cracking

```bash
# Extract hash from SSH private key
ssh2john id_rsa > ssh.hash
python /usr/share/john/ssh2john.py id_rsa > ssh.hash

# Crack with hashcat
hashcat -m 22911 ssh.hash wordlist.txt
```

### Kerberos Hash Extraction

```bash
# AS-REP Roasting (no pre-auth required)
# Using Impacket
GetNPUsers.py domain/ -usersfile users.txt -format hashcat -outputfile asrep.hash

# Using Rubeus (Windows)
Rubeus.exe asreproast /format:hashcat /outfile:asrep.hash

# Kerberoasting
# Using Impacket
GetUserSPNs.py domain/user: password -request -outputfile kerberoast.hash

# Using Rubeus (Windows)
Rubeus.exe kerberoast /format:hashcat /outfile:kerberoast.hash
```

---

## 📖 Wordlists & Resources

### Essential Wordlists

| Wordlist | Size | Description | Location |
|----------|------|-------------|----------|
| rockyou.txt | 14M | Most common passwords | `/usr/share/wordlists/rockyou.txt` |
| SecLists | Varies | Comprehensive collection | [SecLists](https://github.com/danielmiessler/SecLists) |
| CrackStation | 15GB | Massive wordlist | [CrackStation](https://crackstation.net/crackstation-wordlist-password-cracking-dictionary.htm) |
| Weakpass | Varies | Multiple wordlists | [Weakpass](https://weakpass.com/) |
| Kaonashi | 115GB | Huge collection | [Kaonashi](https://github.com/kaonashi-passwords/Kaonashi) |

### Wordlist Generation Tools

```bash
# CeWL - Create wordlist from website
cewl -d 2 -m 5 -w wordlist.txt https://target.com

# CUPP - Common User Password Profiler
cupp -i  # Interactive mode

# Mentalist - GUI wordlist generator
mentalist

# Crunch - Generate custom wordlists
crunch 8 8 -t @@@@%%%% -o wordlist.txt
# @=lowercase, ,=uppercase, %=numbers, ^=symbols

# Username wordlist from names
username-anarchy -i names.txt > usernames.txt
```

### Online Hash Databases

| Service | URL | Description |
|---------|-----|-------------|
| CrackStation | https://crackstation.net | Free online lookup |
| Hashes.com | https://hashes.com | Hash identification & lookup |
| MD5Decrypt | https://md5decrypt.net | MD5 database |
| HashKiller | https://hashkiller.io | NTLM lookup |

---

## 🔬 Advanced Techniques

### PRINCE Attack (PRobability INfinite Chained Elements)

```bash
# Basic PRINCE attack
pp64. bin --pw-min=8 < dict.txt | hashcat -m 0 -a 0 hash.txt

# Shuffled PRINCE
shuf dict.txt | pp64.bin --pw-min=8 | hashcat -m 0 -a 0 hash.txt

# PRINCE with length limits
pp64.bin --pw-min=8 --pw-max=12 < dict.txt | hashcat -m 0 -a 0 hash.txt
```
Reference: https://github.com/hashcat/princeprocessor

### Purple Rain Attack

Combines PRINCE, dictionary, and random mutations for infinite password combinations.

```bash
shuf dict.txt | pp64.bin --pw-min=8 | hashcat -m <type> -a 0 -w 4 -O hashes.txt -g 300000
```
Reference: https://www.netmux.com/blog/purple-rain-attack

### Markov Chain Attack

Uses statistical analysis for smarter brute-forcing.

```bash
# Generate Markov stats from wordlist
hcstatgen. bin wordlist.txt -o custom. hcstat2

# Use in attack
hashcat -m 0 -a 3 hash.txt --markov-hcstat2=custom.hcstat2 ? a?a?a?a?a?a?a?a
```

### Brain Server (Distributed Cracking)

```bash
# Start brain server
hashcat --brain-server --brain-host=0.0.0.0 --brain-port=13743 --brain-password=secret

# Connect clients
hashcat -m 0 hash.txt wordlist.txt --brain-client --brain-host=server-ip --brain-port=13743 --brain-password=secret
```

### Session Management

```bash
# Save session
hashcat -m 0 hash.txt wordlist.txt --session=mysession

# Restore session
hashcat --session=mysession --restore

# List sessions
ls ~/. hashcat/sessions/

# Checkpoint interval
hashcat -m 0 hash. txt wordlist.txt --checkpoint-interval=300
```

### Loopback Attack

Feeds cracked passwords back as new input. 

```bash
hashcat -m 0 hash. txt wordlist.txt --loopback
```

### Slow Hash Optimization

For expensive hashes (bcrypt, scrypt, Argon2):

```bash
# Use smaller wordlist with good rules
hashcat -m 3200 hash.txt best_passwords.txt -r best64.rule

# Focus on common patterns
hashcat -m 3200 hash.txt -a 6 common_words.txt ? d?d?d?d

# Distribute across multiple machines
# Machine 1
hashcat -m 3200 hash.txt wordlist.txt --skip=0 --limit=1000000
# Machine 2
hashcat -m 3200 hash.txt wordlist.txt --skip=1000000 --limit=1000000
```

---

## 🎯 Real-World Scenarios

### OSCP/CTF Quick Reference

```bash
# Linux shadow file
hashcat -m 1800 -a 0 shadow.hash /usr/share/wordlists/rockyou.txt

# Windows NTLM
hashcat -m 1000 -a 0 ntlm.hash /usr/share/wordlists/rockyou. txt

# WordPress
hashcat -m 400 -a 0 wp. hash /usr/share/wordlists/rockyou.txt

# Kerberoasting
hashcat -m 13100 -a 0 krb5tgs.hash /usr/share/wordlists/rockyou. txt

# AS-REP Roasting
hashcat -m 18200 -a 0 asrep.hash /usr/share/wordlists/rockyou. txt

# WPA/WPA2
hashcat -m 22000 -a 0 wifi.hash /usr/share/wordlists/rockyou.txt
```

### Enterprise Penetration Test Workflow

```bash
# 1. Start with fast hash types
# Domain Cached Credentials 2 (mscash2)
hashcat -m 2100 dcc2.hash wordlist.txt -r best64.rule -O -w 3

# 2. NTLM with rules
hashcat -m 1000 ntlm.hash wordlist.txt -r OneRuleToRuleThemAll. rule -O -w 4

# 3. Targeted attack with company-specific wordlist
cewl -d 3 -m 5 https://company.com -w company_words.txt
hashcat -m 1000 ntlm.hash company_words.txt -r best64.rule

# 4. Pattern-based for remaining
hashcat -m 1000 ntlm.hash -a 3 ? u?l?l?l?l?l? d?d?d?s

# 5. Kerberos hashes (slower)
hashcat -m 13100 krb5tgs.hash wordlist.txt -r best64.rule -w 3
```

### NetNTLMv2 from Responder/Packet Capture

```bash
# Format: user:: domain: challenge:response: blob
# Extract from Responder logs or PCAP

# Crack NetNTLMv2
hashcat -m 5600 netntlmv2.hash wordlist.txt -r best64.rule
```

Reference for PCAP extraction: https://research.801labs.org/cracking-an-ntlmv2-hash/

---

## 🚨 Troubleshooting

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `Separator unmatched` | Wrong hash format | Check mode (-m) matches hash type |
| `Line-length exception` | Hash too long/short | Verify hash integrity |
| `No hashes loaded` | Format issue | Check example hash format |
| `Hardware monitor` | GPU overheating | Add `--hwmon-temp-abort=85` |
| `CUDA error` | Driver issue | Update GPU drivers |
| `Insufficient memory` | GPU RAM full | Use `-w 2` or smaller wordlist |
| `Token length exception` | Corrupted hash | Re-extract hash |
| `Kernel not found` | Missing OpenCL | Install OpenCL runtime |

### Hash Format Validation

```bash
# Check if hash loads correctly
hashcat -m <mode> hash.txt --show

# Verify hash format
hashcat -m <mode> hash.txt --identify

# Test with example hash
echo 'example_hash' | hashcat -m <mode> --stdout
```

### Performance Issues

```bash
# Check device status
hashcat -I

# Benchmark to verify GPU works
hashcat -b

# Force specific backend
hashcat -D 1  # CPU only
hashcat -D 2  # GPU only

# Reduce workload if crashing
hashcat -w 2 ... 
```

### Potfile Management

```bash
# Show all cracked hashes
hashcat --potfile-path=~/.hashcat/hashcat.potfile --show hash.txt

# Disable potfile (re-crack already found)
hashcat --potfile-disable ... 

# Use custom potfile
hashcat --potfile-path=custom.pot ... 
```

---

## 📋 Quick Reference

### Most Used Commands

```bash
# Dictionary attack with rules
hashcat -m <mode> -a 0 hash.txt wordlist.txt -r rules/best64.rule

# Brute force with increment
hashcat -m <mode> -a 3 hash.txt ? a?a?a?a? a?a?a?a --increment

# Hybrid:  words + digits
hashcat -m <mode> -a 6 hash.txt wordlist.txt ? d?d?d?d

# Show cracked
hashcat -m <mode> hash.txt --show

# Continue session
hashcat --session=name --restore

# Status during crack
Press 's' for status
Press 'p' to pause
Press 'r' to resume
Press 'q' to quit
```

### Attack Mode Summary

| Mode | Name | Syntax |
|------|------|--------|
| 0 | Dictionary | `-a 0 hash wordlist` |
| 1 | Combination | `-a 1 hash wordlist1 wordlist2` |
| 3 | Brute-force | `-a 3 hash ? a?a?a?a` |
| 6 | Hybrid (word+mask) | `-a 6 hash wordlist ? d?d` |
| 7 | Hybrid (mask+word) | `-a 7 hash ? d?d wordlist` |
| 9 | Association | `-a 9 hash wordlist` |

### Top 20 Hash Types for Penetration Testing

| Priority | Mode | Hash Type |
|----------|------|-----------|
| 1 | 1000 | NTLM |
| 2 | 1800 | sha512crypt (Linux) |
| 3 | 13100 | Kerberos TGS-REP (RC4) |
| 4 | 18200 | Kerberos AS-REP (RC4) |
| 5 | 5600 | NetNTLMv2 |
| 6 | 22000 | WPA-PBKDF2-PMKID+EAPOL |
| 7 | 500 | md5crypt (Linux) |
| 8 | 3200 | bcrypt |
| 9 | 0 | MD5 |
| 10 | 100 | SHA1 |
| 11 | 1400 | SHA256 |
| 12 | 400 | WordPress/phpBB |
| 13 | 2100 | Domain Cached Creds 2 |
| 14 | 13400 | KeePass |
| 15 | 11600 | 7-Zip |
| 16 | 13600 | WinZip |
| 17 | 9600 | MS Office 2013 |
| 18 | 7900 | Drupal7 |
| 19 | 6800 | LastPass |
| 20 | 16500 | JWT |

---

## 🔗 Resources

### Official Documentation
- Hashcat Wiki: https://hashcat.net/wiki/
- Example Hashes: https://hashcat.net/wiki/doku.php?id=example_hashes
- Hash Modes: https://hashcat.net/wiki/doku.php?id=hashcat

### Tools & Repositories
- Hashcat:  https://github.com/hashcat/hashcat
- John the Ripper: https://github.com/openwall/john
- SecLists: https://github.com/danielmiessler/SecLists
- OneRuleToRuleThemAll: https://github.com/NotSoSecure/password_cracking_rules
- Hob0Rules: https://github.com/praetorian-inc/Hob0Rules
- PRINCE Processor: https://github.com/hashcat/princeprocessor

### Learning Resources
- Sample Hashes: http://openwall.info/wiki/john/sample-hashes
- Hash Identifier: https://hashes.com/en/tools/hash_identifier
- Purple Rain Attack: https://www.netmux.com/blog/purple-rain-attack
- NTLMv2 Cracking from PCAP: https://research.801labs.org/cracking-an-ntlmv2-hash/

---

## 📄 License

This cheatsheet is provided for educational and authorized security testing purposes only. 

---

**⭐ Star this repo if you found it useful! **

**🤝 Contributions welcome! **
