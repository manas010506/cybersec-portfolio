# 🛡️ Cybersecurity Learning Portfolio — Manas

A structured, hands-on record of my work toward roles in **SOC Analysis / Blue Team,
Cloud Security, and Application Security**. Every entry is a real lab, challenge or
project I completed, documented with methodology, reasoning, and remediation — not just
completion badges.

> **ISC2 Certified in Cybersecurity (CC)** — certified August 2026 ·
> 3rd-year Computer Engineering, Xavier Institute of Engineering (Mumbai) ·
> Targeting Summer 2027 security internships

---

## 🔨 Projects

### [SIH 2026 — Multi-Vendor Network Security Compliance Auditor](https://github.com/manas010506/sih26155-auditor)
Team project for Smart India Hackathon 2026 (problem statement SIH26155). Audits Cisco IOS,
Juniper JunOS and Terraform/AWS configurations against CIS and NIST benchmarks, correlates
findings into attack paths, and names the single fix that breaks each path.

**My role:** engine lead — the shared schema, the rule engine, attack-path correlation, and
the Terraform/AWS parser.

### [CSPM Scanner](https://github.com/manas010506/cspm-scanner) · 🔄 In progress
A runtime AWS security posture scanner in Python (boto3). Five CIS AWS Foundations checks —
public S3 buckets, wildcard IAM policies, unencrypted EBS volumes, security groups open to
`0.0.0.0/0`, and CloudTrail disabled — with every finding reported as severity, CIS control,
business risk and remediation, then benchmarked against Prowler.

It complements the SIH work: that project scans infrastructure-as-code *before* deployment;
this one scans a live account *after*.

---

## 📂 Repository Structure

```
cybersec-portfolio/
├── 00-templates/          # Reusable note templates (room + lab)
├── 01-tryhackme/          # TryHackMe rooms, organised by roadmap phase
│   ├── phase1-foundations/      Linux, Windows, networking, Nmap, Wireshark
│   ├── phase2-soc-core/         SIEM, Splunk, Windows Event Logs, MITRE ATT&CK, Sigma
│   ├── phase3-cloud/            AWS, IAM, S3, CloudTrail
│   ├── phase4-active-directory/ Active Directory and Entra ID monitoring
│   └── phase5-ir-forensics/     Incident response
├── 02-portswigger/        # Web Security Academy labs, by vulnerability class
├── 03-cheatsheets/        # Quick-reference distilled from my notes
├── 04-ctf/                # CTF and challenge writeups
└── _assets/screenshots/   # Evidence images referenced in notes
```

---

## 📊 Progress Tracker

### TryHackMe
| Phase | Focus | Status |
|---|---|---|
| 1 | Foundations — Linux, Windows, networking, Nmap, Wireshark | ✅ Complete |
| 2 | SOC Core — SIEM, Splunk, Windows Event Logs, MITRE ATT&CK, Sigma | ✅ Complete |
| 3 | Cloud Security — AWS, IAM, S3, CloudTrail | 🔄 In progress |
| 4 | Identity — Active Directory, Entra ID | ⬜ Planned |
| 5 | Incident Response | ⬜ Planned |

### PortSwigger Web Security Academy
| Path | Labs completed | Status |
|---|---|---|
| [SQL Injection](./02-portswigger/sql-injection/) | 10 | 🔄 In progress |
| Cross-site scripting | 0 | ⬜ Next |
| SSRF | 0 | ⬜ Planned |
| Path Traversal | 0 | ⬜ Planned |
| API Testing | 0 | ⬜ Planned |

### CTF
| Event | Progress | Writeups |
|---|---|---|
| TryHackMe Advent of Cyber 2026 | Days 1–22 complete | [16 writeups](./04-ctf/) (11 full, 5 short) |
| picoGym | 1 challenge | [Packets Primer](./04-ctf/picogym/Packets-Primer.md) |

---

## 🎯 How I Take Notes

Every room note follows a fixed template with a deliberate **two-layer interview
section**: Layer 1 is recall ("what does this command do"), Layer 2 is the
follow-up an interviewer actually asks next ("why is it stealthier / when would
you use it instead"). The reasoning layer is where real understanding shows.

Examples of the depth I aim for:
- [Nmap](./01-tryhackme/phase1-foundations/Nmap.md) — reconnaissance, with interview Q&A
- [Investigating with Splunk](./01-tryhackme/phase2-soc-core/Investigating-with-Splunk.md) —
  reconstructing a multi-stage intrusion from Windows logs and mapping it to MITRE ATT&CK
- [SQL Injection](./02-portswigger/sql-injection/) — methodology, exploitation, remediation,
  and the blue-team detection view

---

## 🧰 Skills & Tools

**Operating Systems:** Linux (CLI, permissions, processes, SSH), Windows
**Networking:** TCP/IP, OSI model, DNS, HTTP, Nmap, Wireshark
**SOC / Blue Team:** SIEM, Splunk, Windows Event Logs, Sysmon, MITRE ATT&CK, Sigma detection rules, log analysis
**Web Security:** Burp Suite, OWASP Top 10, SQL injection *(in progress: XSS, SSRF)*
**Cloud:** AWS fundamentals, Python/boto3 *(in progress: IAM, CloudTrail)*
**Languages:** Python

---

## 📜 Certifications
- **ISC2 Certified in Cybersecurity (CC)** — August 2026 · [Verify on Credly](https://www.credly.com/badges/c58bf41a-53a0-4375-90e4-7d8e33dc8754/public_url)

---

*Updated continuously as I complete rooms, labs, and projects. Each commit reflects
real, dated work.*