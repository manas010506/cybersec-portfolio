# AoC 2026 — Day 4: /home Alone
> TryHackMe Advent of Cyber 2026 · Linux CLI, system enumeration, forgotten assets, hardcoded secrets · 2026-12-04

## The challenge
During a data centre inventory, McSkidy finds a forgotten test server (`ECTO1-WEB`). She still had old credentials for it. The task: log in, check the system's health and running services, work out what it was built for, and find a secret left behind in an old script.

## How I solved it
1. **Oriented myself:** `whoami`, `pwd`, `hostname`, `lsb_release -a`, `uptime`, `free -h`, `df -h`. Ubuntu 24.04, main disk 88% full. Nobody had looked after this machine in a long time.
2. **Read local context:** `notes.txt` in the home directory explained the old project.
3. **Audited services:** `systemctl status` showed the system in a **degraded** state, and `systemctl status apache2` showed a web server **still running**. That's an exposed service nobody owns.
4. **Inspected the web directory:** In `/var/www/ecto1`, the script `call-ecto1.sh` was a simple keyword-matching chatbot with a **secret hardcoded in plain text**, readable by anyone with access to the file.

## Key lesson
The risk wasn't one vulnerability. It was a machine **nobody remembered**: old credentials still worked, a web service was still running, and a secret sat in a script. Forgotten assets don't get patched, credentials on them don't get rotated, and, most importantly for a SOC, they usually **don't send logs to the SIEM**. An attack on a host you don't know about is an attack you can't see.

## Detection & defence
**The enumeration I ran is what attackers run first.** Right after getting access, attackers run the same commands to see where they've landed. In ATT&CK terms that's T1033 System Owner/User Discovery (`whoami`), T1082 System Information Discovery (`hostname`, `uname`, `lsb_release`) and T1007 System Service Discovery (`systemctl`). One command on its own is normal admin work. **A burst of them seconds after a new SSH login** is a discovery pattern worth alerting on.

| What to watch | Linux log source |
|---|---|
| SSH logins (who, from where, password or key) | `/var/log/auth.log` / `journalctl -u ssh` |
| Commands executed | `auditd` execve rules, or Sysmon for Linux |
| Reads of sensitive files | `auditd` file watch, e.g. `-w /var/www/ecto1/call-ecto1.sh -p r` |
| Web traffic to the forgotten service | `/var/log/apache2/access.log` |

**Finding forgotten assets:** compare what's *actually on the network* (network scans, DHCP leases, DNS records, flow data) against the asset inventory, and against the list of hosts sending logs to the SIEM. Anything in the first list but not the other two is a blind spot.

**Hardcoded secrets:** scan code and file systems for secrets (tools like gitleaks or trufflehog), move secrets into a secrets manager, and **rotate** any that were found. A secret that's been exposed stays compromised after you delete it from the file.

**MITRE ATT&CK:** T1078 Valid Accounts (stale credentials) · T1021.004 Remote Services: SSH · T1552.001 Unsecured Credentials: Credentials In Files · T1033 / T1082 / T1007 Discovery

## SOC / cloud relevance
- **SOC:** Visibility comes first. Detection rules only work on hosts that send logs, so asset coverage is the first thing to check.
- **Cloud:** This is the cloud version of the same problem: old EC2 instances from finished projects, IAM users with access keys nobody has used in 90+ days, and secrets in Lambda environment variables or EC2 user data. AWS's IAM credential report shows when each credential was last used, and unused or stale credentials are a standard CSPM check.
