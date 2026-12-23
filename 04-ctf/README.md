# CTF & Challenge Writeups

Writeups of CTF and challenge events, focused on the defender's view: what the
attack looks like in logs, how to detect it, and how it connects to SOC or cloud work.
Flags and room answers are deliberately left out; the method and reasoning are the point.

## TryHackMe Advent of Cyber 2026

I complete every day of the event. Days that are blue team, log analysis, forensics, incident
response, phishing, AI security or cloud security get a **full** writeup; days that are only partly
relevant get a **short** defender's-view writeup; days that cover fundamentals already
documented elsewhere in this portfolio, or are purely offensive, are completed but not written up.

| Day | Challenge | Topics | Writeup |
|---|---|---|---|
| 1 | [Who's Home?](./advent-of-cyber-2026/day-01.md) | Windows accounts, Security log analysis, Logon Types | Full |
| 2 | [Key Under the Mat](./advent-of-cyber-2026/day-02.md) | Password spraying, credential stuffing, MFA | Full |
| 3 | [Gone Phishing](./advent-of-cyber-2026/day-03.md) | Phishing triage, lookalike domains, incident scoping | Full |
| 4 | [/home Alone](./advent-of-cyber-2026/day-04.md) | Forgotten assets, hardcoded secrets, Linux logging | Full |
| 5 | [Open House](./advent-of-cyber-2026/day-05.md) | OSINT exposure and how to reduce it | Short |
| 6 | hLLM Alone | LLM fundamentals | Completed, no writeup |
| 7 | Home (Page) Alone | HTML/CSS/JS, DNS, HTTP fundamentals | Completed, no writeup |
| 8 | [Behind Every Door](./advent-of-cyber-2026/day-08.md) | Directory brute-forcing in web server logs | Short |
| 9 | [Next Door Neighbour](./advent-of-cyber-2026/day-09.md) | IDOR / broken access control, behavioural detection | Short |
| 10 | Let Myself In | SQL injection login bypass (covered in my [SQLi notes](../02-portswigger/sql-injection/)) | Completed, no writeup |
| 11 | [Say the Magic Words](./advent-of-cyber-2026/day-11.md) | Prompt injection, LLM guardrails, output-side detection | Full |
| 12 | Last Cookie Standing | Race conditions (offensive) | Completed, no writeup |
| 13 | [Neighbourhood Watch](./advent-of-cyber-2026/day-13.md) | SOC alert triage, context, escalation hand-off | Full |
| 14 | [The Pickpocket](./advent-of-cyber-2026/day-14.md) | Infostealers, session cookie theft, response | Short |
| 15 | [Who Turned Out the Lights?](./advent-of-cyber-2026/day-15.md) | Wireshark, HTTP forensics, cleartext credentials | Full |
| 16 | [Footprints in the Snow](./advent-of-cyber-2026/day-16.md) | Linux auth logs, SSH brute force, post-breach checks | Full |
| 17 | [Unwrap the Evidence](./advent-of-cyber-2026/day-17.md) | Magic bytes, EXIF, embedded archives, evidence handling | Full |
| 18 | [Homemade](./advent-of-cyber-2026/day-18.md) | Living off the land, Sysmon, PowerShell/certutil/schtasks chain | Full |
| 19 | [Battle Plan](./advent-of-cyber-2026/day-19.md) | Authorised testing vs real attacks: deconfliction | Short |
| 20 | Casing the Joint | Nmap enumeration, banner grabbing, port knocking (covered in my [Nmap notes](../01-tryhackme/phase1-foundations/Nmap.md)) | Completed, no writeup |
| 21 | Top of the Stairs | Linux privilege escalation via sudo CVE (offensive; patching is the fix) | Completed, no writeup |
| 22 | [Booby-Trapped Invite](./advent-of-cyber-2026/day-22.md) | Indirect prompt injection, AI agent tool abuse, least privilege | Full |

## picoGym

| Challenge | Category | Topics |
|---|---|---|
| [Packets Primer](./picogym/Packets-Primer.md) | Forensics | TCP reassembly, application-layer detection limits |
