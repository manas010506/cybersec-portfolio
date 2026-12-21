# AoC 2026 — Day 14: The Pickpocket (Infostealers)
> TryHackMe Advent of Cyber 2026 · Short writeup: defender's view · 2026-12-14

In a safe lab simulation, I ran a recovered **infostealer** against an Ubuntu machine. It dumped every password saved in the browser in plain text in seconds, **without admin rights**: browsers encrypt saved logins, but the key sits on the same machine and is unlocked while the user is logged in, so anything running as that user can decrypt them. Run against a **locked password-manager vault**, the same tool got nothing, because the master password exists only in the user's head and never on disk.

**Why it matters to a SOC:** infostealers are a major source of the stolen credentials behind credential stuffing (Day 2) and "valid account" logins (Day 15's open question about where the attacker got the password). They also steal **session cookies**. A stolen session cookie can be replayed to skip both the password and **MFA**, because the user already completed MFA when the session started. So MFA greatly reduces the damage from stolen *passwords*, but doesn't fully neutralise an infostealer.

**What to detect:** a process that **isn't the browser** reading the browser's credential or cookie files, or asking the system keyring to decrypt them; that access followed shortly by an **outbound upload**; and, later, the same account's session appearing from a **new location or device** without a new login or MFA prompt. That last one is the sign of a replayed cookie.

**Response:** treat **everything stored on the infected machine as compromised**, not just the passwords: reset all saved passwords, **revoke active sessions and tokens** so stolen cookies stop working, rotate any keys stored on the machine (such as cloud CLI credentials), and reimage the machine. *MITRE: T1555.003 Credentials from Web Browsers · T1539 Steal Web Session Cookie.*
