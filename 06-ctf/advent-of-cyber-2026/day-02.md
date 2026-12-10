# AoC 2026 — Day 2: Key Under the Mat
> TryHackMe Advent of Cyber 2026 · Password attacks, OSINT, credential stuffing, MFA · 2026-12-02

## The challenge
After the Day 1 breach, attackers got into SleighTrack, Wareville's gift-tracking system, and changed shipment routes. Using TryHackMe's PassSec simulator, I worked out how the elves' accounts were compromised and then secured them.

## How I solved it
1. **Weak vs strong passwords.** Tested password criteria in the simulator. Length and unpredictability defeat automated guessing; complexity rules applied to a short, predictable base word do not.
2. **OSINT-based guessing.** Read three elves' public social media posts and guessed their passwords from details they had shared (pets, years, favourite things). No cracking tools were needed. The attacker's "wordlist" was the victim's own profile.
3. **Password reuse → credential stuffing.** Traced Elf Sam's compromise. A breach at a third-party service (PizzaGo) leaked his password, which he reused elsewhere. Attackers replayed it and got into his mail and social accounts. CloudDrive was the only account that held, because it had MFA. Fixed it by replacing his reused credentials with unique, manager-generated passwords.

## Key lesson
Sam's accounts didn't fail because his password was weak. They failed because one password **protected several accounts**, so a breach at the least secure service (a pizza site) exposed all of them. MFA was the only control that still worked after the password was known, which is why it matters more than password complexity.

## Detection & defence
Three attack patterns from this room, and how each looks in logs:

| Attack | Log pattern (Windows: 4625 failed / 4624 success) | Why it's hard |
|---|---|---|
| **Brute force** | Many failures, **one account**, one source | Easy to detect; account lockout (4740) stops it |
| **Password spraying** | A few failures **per account**, many accounts, one source | Stays under the lockout threshold, so it only shows up when you aggregate by source |
| **Credential stuffing** | Often a **success on the first attempt**, because the password is genuinely correct | No failure trail. You have to detect on context (new IP/ASN/country, impossible travel, many accounts from one IP) |

**Detection logic (Splunk): password spraying** — *field names depend on the TA in use*
```spl
index=wineventlog EventCode=4625
| bin _time span=10m
| stats dc(user) as distinct_users count by src, _time
| where distinct_users > 10
```
Useful detail: the 4625 **Sub Status** separates a wrong password (`0xC000006A`) from a username that doesn't exist (`0xC0000064`). Many `0xC0000064` results point to username enumeration or a stuffing list full of invalid users.

**The MFA signal:** "correct password, MFA failed" isn't a win. It confirms the password is compromised. That alert should trigger a password reset, not be closed. Repeated MFA prompts the user didn't start point to MFA fatigue (push bombing).

**MITRE ATT&CK:** T1589 Gather Victim Identity Information (OSINT recon) · T1110.001 Password Guessing · T1110.003 Password Spraying · T1110.004 Credential Stuffing · T1078 Valid Accounts · T1621 MFA Request Generation

**Pyramid of Pain:** Blocking the attacker's IP is low pain; stuffing tools rotate through proxies. Detecting the *behaviour* (many accounts per source, success from a never-seen location) costs the attacker far more to evade.

## SOC / cloud relevance
- **SOC:** Authentication attacks are some of the most common alerts a Tier 1 analyst triages. The key skill is telling spraying, stuffing and a user who forgot their password apart, using the shape of the logs.
- **Cloud:** In AWS, CloudTrail `ConsoleLogin` events show success or failure and whether MFA was used (`additionalEventData.MFAUsed`). A console login without MFA, especially as root, is a high-priority finding. Programmatic access keys skip the MFA prompt entirely, so a leaked key is a reused password with no MFA protection. That's why long-lived access keys are a core CSPM check.