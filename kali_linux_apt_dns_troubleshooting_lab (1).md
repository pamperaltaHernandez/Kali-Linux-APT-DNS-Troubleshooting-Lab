# 🛡️ Kali Linux APT & DNS Troubleshooting Lab

## 📌 Overview
This repository documents a real-world **Linux system administration and troubleshooting lab** focused on resolving **APT package upgrade failures caused by DNS and hostname misconfiguration** in **Kali Linux**.

This lab was performed as part of my hands-on cybersecurity learning and is designed to demonstrate:
- Linux troubleshooting methodology
- Network & DNS fundamentals
- Package management in Debian-based systems
- Clear technical documentation suitable for a professional portfolio

---

## 🎯 Objectives
- Diagnose why `apt update` and `apt upgrade` were failing
- Resolve hostname and DNS resolution errors
- Successfully upgrade all pending packages
- Preserve a custom hostname (`ngtacademy`)
- Document the process in a repeatable, portfolio-ready format

---

## 🧠 Environment
- **OS:** Kali Linux
- **Package Manager:** APT (Advanced Package Tool)
- **Shell:** Bash
- **Privileges:** Root / sudo
- **Network:** DHCP with manual DNS validation

---

## 🚨 Problem Statement
During routine system maintenance, Kali Linux reported:
- **78 packages held back / not upgrading**
- Repeated errors such as:
  ```
  Unable to resolve host ngtacademy
  Temporary failure resolving 'http.kali.org'
  ```
- `apt-mark showhold` returned **no held packages**
- Package count reduced inconsistently (78 → 72), but never completed

Despite valid repositories, APT could not resolve hostnames, preventing upgrades.

---

## 🔍 Troubleshooting Process

### 1️⃣ Verified Held Packages
```bash
apt-mark showhold
```
✔️ Result: No packages were held

---

### 2️⃣ Checked Hostname Configuration
```bash
hostname
cat /etc/hostname
```
✔️ Hostname correctly set to:
```
ngtacademy
```

---

### 3️⃣ Validated `/etc/hosts`
```bash
nano /etc/hosts
```
**Before (problematic):**
```
127.0.0.1 localhost
```

**After (fixed):**
```
127.0.0.1   localhost
127.0.1.1   ngtacademy
```
✅ This resolved the **"Unable to resolve host"** error

---

### 4️⃣ Verified DNS Configuration
```bash
cat /etc/resolv.conf
```
**Ensured valid DNS servers were present:**
```
nameserver 8.8.8.8
nameserver 1.1.1.1
```

---

### 5️⃣ Restarted Networking Services
```bash
systemctl restart NetworkManager
```

---

### 6️⃣ Cleaned and Updated APT
```bash
apt clean
apt update
apt full-upgrade -y
```

✔️ Packages began resolving correctly
✔️ Upgrade count decreased normally
✔️ No DNS or hostname errors remained

---

## ✅ Final Outcome
- ✅ Hostname **ngtacademy** preserved
- ✅ DNS resolution fully restored
- ✅ APT repositories reachable
- ✅ All pending packages successfully upgraded
- ✅ System returned to a stable, up-to-date state

---

## 🧪 Key Commands Reference
```bash
hostname
cat /etc/hostname
cat /etc/hosts
cat /etc/resolv.conf
apt-mark showhold
apt update
apt full-upgrade
```

---

## 🧠 Key Takeaways
- DNS and hostname misconfigurations can silently disrupt package management
- `/etc/hosts` is critical for **local hostname resolution**, even with valid DNS servers
- APT errors are often **symptoms**, not root causes
- Verifying assumptions (held packages, hostname, DNS) prevents unnecessary reinstallation
- Clean documentation transforms troubleshooting into a **portfolio artifact**

---

## 📸 Screenshots & Evidence

The following screenshots are included in this repository and referenced in order to clearly document the troubleshooting process from error to resolution.

| # | Screenshot | Caption |
|---|-----------|---------|
| 1 | `01-apt-upgrade-error.png` | Initial `apt upgrade` failure showing unresolved host and repository errors |
| 2 | `02-unable-to-resolve-host.png` | Terminal output displaying `Unable to resolve host ngtacademy` |
| 3 | `03-check-held-packages.png` | Verification that no packages were held using `apt-mark showhold` |
| 4 | `04-hostname-verification.png` | Confirmed hostname set to `ngtacademy` via `/etc/hostname` |
| 5 | `05-etc-hosts-before.png` | `/etc/hosts` file before correction (missing hostname mapping) |
| 6 | `06-etc-hosts-after.png` | `/etc/hosts` file after adding `127.0.1.1 ngtacademy` |
| 7 | `07-dns-resolution-check.png` | DNS configuration review via `/etc/resolv.conf` |
| 8 | `08-apt-update-success.png` | Successful `apt update` after DNS and hostname fix |
| 9 | `09-package-count-reducing.png` | Package upgrade count decreasing normally (78 → 72 → complete) |
|10 | `10-full-upgrade-complete.png` | Final successful `apt full-upgrade` with no errors |

Each screenshot is intentionally captured to demonstrate **evidence-based troubleshooting** rather than trial-and-error.

---

## 🚀 Why This Matters (Cybersecurity Context)
In cybersecurity and SOC environments, system reliability and patching are non-negotiable.

This lab demonstrates practical skills aligned to real-world security operations:
- **Patch Management:** Ensuring systems can receive security updates
- **Baseline Hardening:** Correct hostname and DNS configuration
- **Incident Triage:** Identifying root cause vs. surface-level errors
- **Operational Discipline:** Structured troubleshooting under pressure

These skills directly support roles such as:
- SOC Analyst (Tier 1 / Tier 2)
- Junior Linux Administrator
- Cybersecurity Analyst

---

## 👩‍💻 Author
**Pamela Peralta-Hernandez**  
Cybersecurity Analyst | CompTIA Security+ | Army Veteran  

🔗 LinkedIn: https://www.linkedin.com/in/pamelaperaltahernandez

---

## 📄 License
This project is licensed under the MIT License – feel free to use it for learning and reference.

---

⭐ *If you found this useful, feel free to star the repo!*

