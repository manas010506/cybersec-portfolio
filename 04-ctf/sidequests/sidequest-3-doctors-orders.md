# Advent of Cyber 2026 — Side Quest 3: Doctor's Orders

> **Platform:** TryHackMe · **Phase:** CTF / Side Quest · **Difficulty:** Medium (OSINT + Privilege Escalation)
> **Date completed:** 2026-12-22 · **Time spent:** ~3h
> **Status:** ✅ Complete

*No flags or room answers. Method and reasoning only. Values that are literal room answers (cracked password, AE title, IPs, flags) are deliberately redacted — the event is live for prize-draw competitors.*

---

## 1. Objective
A Medium Side Quest that **presents as OSINT but is a full offensive chain**: recon → OSINT attribution → credential attack → DICOM service exploitation → Linux privilege escalation. The story: a stalker is blackmailing a clinic's doctor into keeping a vulnerable medical-imaging service online. The job is to attribute the attacker, get in, and own the imaging host.

---

## 2. Core Concepts

### DICOM and AE titles
DICOM is the standard protocol/format for medical imaging, usually on port 11112. Connections are "associations," and before any data moves the client must announce a **calling AE title** and a **called AE title**; the server validates the called title against an allow-list and refuses the association if it's wrong. This is why a naïve scan can't talk to it — you need the exact titles, which came from a leaked config screenshot.

### Command injection via a metadata field
The imaging service took the **InstitutionName** DICOM tag and passed it into a shell command without sanitising it. Untrusted input reaching a shell interpreter = command injection — the same bug class as SQLi, just a shell sink instead of a SQL sink.

### Credential reuse (not stuffing)
The attacker reused one password across his own accounts. Cracking it once on the forum gave access to a second app (PeakBook). *Credential reuse* is the weakness; *credential stuffing* is the distinct automated attack that replays breach-leaked pairs across many sites. This was manual reuse of a cracked credential.

### Custom wordlists vs generic lists
The password was a sentimental word + a birth year — something that exists only because the target posted about his life. It would never appear in rockyou.txt. A wordlist scraped from the target's own words (CeWL) + number mangling (John) captures passwords generic lists structurally cannot.

### tar wildcard injection
A root cron ran `tar czf archive.tgz *`. The shell expands `*` into filenames *before* tar runs, and tar treats any argument starting with `--` as an option. Planting files *named* like tar options makes root's tar execute a command.

---

## 3. Commands & Tools

| Command | What it does | When to use it |
|---|---|---|
| `nmap -p- -sV -T4 <ip>` | Full 65535-port scan + version detection | Always — default top-1000 scans miss services on high ports (here, DICOM on 11112) |
| `cewl -d 0 -m 3 --with-numbers -w out.txt <profile-url>` | Scrapes a page's words into a wordlist | Building a targeted wordlist from a specific person's own content |
| `john --wordlist=out.txt --rules --stdout > mangled.txt` | Appends digits/years, case variants | Turning bare words into realistic passwords (word + year) |
| `hydra -l <user> -P list.txt <ip> -s 8080 http-post-form "<path>:<body>:<fail-string>"` | Online brute-force of a login form | Attacking a web login; the fail-string is how it tells wrong from right |
| `echoscu -aec <called> -aet <calling> <ip> 11112 -v` | DICOM C-ECHO ("ping") | Confirming AE titles produce a valid association before exploiting |
| `pydicom` + `pynetdicom` (C-STORE) | Build and send a crafted DICOM object | Delivering the injection payload in the InstitutionName tag |
| `echo "" > "--checkpoint=1"` / `"--checkpoint-action=exec=sh shell.sh"` | Plants tar-option filenames | tar-wildcard privesc when root runs `tar *` in a writable dir |

---

## 4. Walkthrough Notes

- **Recon:** default nmap showed only SSH + a Gunicorn web app. A full `-p-` scan revealed the DICOM service on 11112 — the whole box hinges on the service the lazy scan misses.
- **OSINT:** the web app was a forum. The member list was useless (just names); the signal was in **post content**. First suspect was a red herring — a security-conscious user who was actually *warning* people about password reuse, and in doing so spelled out the exact cracking method. The real suspect outed himself: bragging about surveilling the clinic and reusing one login everywhere.
- **Credential attack:** scraped the suspect's posts with CeWL, hand-added the sentimental word his scraper split, mangled with John to append years, and ran Hydra against the login form. The birth-year variant hit. *Key tuning:* the full John list was ~440k candidates — 7 hours for an online attack. Filtering to the one sentimental base word dropped it to seconds. Online attacks must stay small and high-confidence.
- **Pivot:** the forum password reused into PeakBook (a separate social app on the same host). His private messages held the blackmail thread and a screenshot of the imaging console's DICOM config — which supplied the AE titles, host, and port.
- **Service exploitation:** `echoscu` confirmed a valid association with the leaked AE titles. Then a crafted DICOM object (pydicom/pynetdicom) carried a reverse shell in the InstitutionName tag. Landed a shell as the `orthanc` service account.
- **Privesc:** a root cron ran `tar czf ... *` every 5 minutes in a directory the service account could write to. Planted `--checkpoint=1` and `--checkpoint-action=exec=sh shell.sh` + a script that made a SUID root bash. Root in one cron cycle.

---

## 5. Interview Q&A — Two Layers

### Q: How did you get code execution on the imaging service?
**A:** It processed the InstitutionName DICOM tag unsafely — the value flowed into a shell command without sanitisation, so a crafted tag injected a command. Classic command injection, shell sink.

> **↳ Likely follow-up:** Your exploit failed twice before it worked — why?
> **A:** Two unrelated failures. (1) The DICOM object was rejected because it lacked required UIDs (StudyInstanceUID/SeriesInstanceUID) — the server crashed building the study before it ever reached my tag. (2) After I fixed that and the store returned success, still no shell — because my reverse shell used bash-only syntax (`/dev/tcp`, `>&`) while the injected command ran under `/bin/sh`, which is dash on Ubuntu. Dash can't parse it, so it failed silently. Wrapping the payload in `bash -c` fixed it.

### Q: How did the tar cron give you root?
**A:** It ran `tar czf archive.tgz *` as root in a directory I could write to. The shell expands `*` into filenames before tar runs, and tar reads any `--`-prefixed argument as an option — so I planted files named `--checkpoint=1` and `--checkpoint-action=exec=...`, which made root's tar execute my script.

> **↳ Likely follow-up:** How would you have prevented it?
> **A:** Don't glob untrusted directories: use `tar -- *` or an explicit file list, run the job as a non-privileged user, and keep the archived directory off anything an unprivileged service can write to.

### Q: Why build a custom wordlist instead of using rockyou?
**A:** The password was a personal word + birth year — unique to the target, never in a breach-compiled list. Scraping his own posts (CeWL) and mangling for years (John) was the only way that candidate ever gets generated.

> **↳ Likely follow-up:** Why not just run the whole mangled list?
> **A:** Online brute-forcing is network-bound — my full list was ~440k and would've taken hours. You lead with highest-confidence candidates (his one sentimental word) and only broaden if it misses.

---

## 6. Security Relevance — By Role

- **SOC Analyst:** The whole chain is detectable in logs. Watch for: a burst of failed logins from one source against one account then a success (brute-force signature); a login to a second app with the same credentials shortly after (reuse/lateral); a DICOM C-STORE whose InstitutionName (or any metadata field) contains shell metacharacters (`$()`, backticks, `;`, `|`) — that's injection, no clinical object should carry those; and a service account spawning `bash`/`nc` or a new SUID binary appearing in `/tmp` (privesc). The tar privesc shows up as root executing a child process it normally never would, right after an unprivileged write to the archived directory.
- **Cloud Security:** Same lessons map to cloud — over-permissive service accounts, automation (cron/CI) running privileged commands over attacker-writable paths, and secrets/config leaking via screenshots in chat apps. Least privilege on the service identity would have capped blast radius at the `orthanc` user.
- **AppSec / VAPT:** Input validation is the spine — a metadata field treated as safe is still untrusted input. Parameterise or strictly allow-list anything that reaches a shell. And password reuse across internal apps means one weak app compromises the rest; enforce unique creds + MFA.

---

## 7. Gotchas & Things I Got Wrong

- **Trusted the first "suspect."** The security-conscious user was a decoy; reading his posts carefully showed he was the *warning voice*, not the attacker. Read the whole history before attributing.
- **Thought CeWL produced the password.** It produces *words*; John appended the year. Without John there's no `...1991`.
- **Over-sized the wordlist.** 440k candidates is fine offline, fatal online. Filter to high-confidence first.
- **Reverse shell silently failed** — the dash-vs-bash trap. Store succeeded, no shell = shell mismatch, wrap in `bash -c`.
- **Ran the tar command manually by mistake** — that executes as *me*, not root. The exploit only works when the *root cron* runs it; my job was only to plant the files and wait.

---

## 8. One-Line Summary (for your resume/LinkedIn)

> Chained OSINT attribution, a custom-wordlist credential attack, DICOM metadata command injection, and a tar-wildcard cron misconfig to go from zero to root on a medical-imaging host — and mapped each stage to its SOC detection signature.