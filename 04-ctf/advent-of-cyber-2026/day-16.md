# AoC 2026 — Day 16: Footprints in the Snow
> TryHackMe Advent of Cyber 2026 · Linux auth log analysis, SSH brute force · 2026-12-16

## The challenge
The attackers found a forgotten Linux server on Wareville's network, and the SOC saw hundreds of failed logins before one succeeded. I connected to the host as an analyst and used its authentication logs to confirm the brute-force attack, identify the source and the targeted accounts, and find which account was breached.

## How I solved it
1. **Checked my own context first.** I ran `id` to confirm which user and groups I was investigating as, and therefore which logs I could read.
2. **Looked in the rotated log.** The activity was in **`/var/log/auth.log.1`**, not the current `auth.log`. Linux rotates logs on a schedule, so older events move to `.1`, then into compressed `.gz` files. An investigation that only reads the current file can miss the attack entirely.
3. **Confirmed the brute force.** `grep "Failed password"` showed a sustained burst of failures **from a single source IP** against a small set of IT accounts.
4. **Found the breach.** `grep "Accepted password"` showed the **same source** eventually logging in successfully to one of those accounts.

## Key lesson
Failed logins on their own are background noise: any SSH port exposed to the internet sees constant automated guessing. The line that matters is the **success from the same source after the failures**. That's when "someone is trying" becomes "someone is in". This was textbook **brute force** in Day 2's terms: many attempts against each of a few accounts, unlike spraying's few attempts across many accounts. It also happened on a **forgotten server** (Day 4): the kind of host nobody watches closely, so the attack can run for a long time before anyone notices.

## Detection & defence
**What it looks like in `auth.log`:**
- `Failed password for <user> from <IP>`: a wrong password for a real account
- `Failed password for invalid user <user> from <IP>` / `Invalid user`: a username that doesn't exist. Many of these suggest the attacker is guessing usernames as well as passwords (the Linux equivalent of the `0xC0000064` sub-status from Day 2)
- `Accepted password for <user> from <IP>`: a successful login. **Correlate it with any earlier failures from the same IP.**

**Detection logic:**
- Alert when **one source has many failed SSH logins in a short window followed by an accepted login from that same source**. This is the high-priority signal.
- Alert on **any password-based login on a server that should accept keys only**. If password authentication is meant to be disabled, an `Accepted password` line is wrong by definition.

**After the breach, check what the account did:**
- **`sudo` use:** `auth.log` records `sudo` attempts and the command run, which shows whether the attacker escalated privileges
- **Persistence:** new public keys added to `~/.ssh/authorized_keys` keep the attacker in even after the password is changed (T1098.004)
- **Commands and file access:** `auditd`, as on Day 4. `auth.log` shows the login, not what happened afterwards
- **Session length:** `session opened` / `session closed` entries show how long they were on the host

**Hardening:** key-only SSH (`PasswordAuthentication no`), Fail2Ban or rate limiting, no SSH exposed directly to the internet (use a VPN or bastion host), MFA where possible, and remove unused accounts. For containment: reset the compromised password, **remove any keys the attacker added**, and review that account's activity.

**MITRE ATT&CK:** T1110.001 Brute Force: Password Guessing · T1021.004 Remote Services: SSH · T1078 Valid Accounts · post-breach: T1098.004 Account Manipulation: SSH Authorized Keys

## SOC / cloud relevance
- **SOC:** SSH brute-force alerts are among the most common a Tier 1 analyst sees. The skill is triaging them quickly: most are noise, and the ones with a matching success are incidents.
- **Cloud:** In AWS, the same attack hits **EC2 instances whose security groups allow port 22 from `0.0.0.0/0`**, which is one of the CIS checks in my CSPM scanner. **GuardDuty** has dedicated findings for it (for example `UnauthorizedAccess:EC2/SSHBruteForce`). The better design is not to expose SSH at all: **AWS Systems Manager Session Manager** gives shell access through IAM, with no open inbound port and every session logged.
