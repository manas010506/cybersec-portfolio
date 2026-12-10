# AoC 2026 — Day 3: Gone Phishing
> TryHackMe Advent of Cyber 2026 · Phishing triage, lookalike domains, social engineering · 2026-12-03

## The challenge
Triage an inbox of 11 emails in the Wareville Mail simulator and separate real internal messages from phishing. Among the phishing was the "Paid December Off" email that emptied the town before the Day 1 intrusion.

## How I solved it
1. **Checked the real sender, not the display name.** The display name is free text, so anyone can type "Town Hall". The address behind it is what matters. Legitimate mail came only from `@wareville.thm`.
2. **Caught lookalike domains.** Two tricks appeared: a dropped letter (`warevile.thm`) and a homoglyph swap, a capital `I` in place of an `l` (`wareviIle.thm`). Both pass a quick glance.
3. **Previewed links before trusting them.** Hovering showed where each link really went. Several "internal" alerts (a fake CFO request and a fake cloud drive alert) pointed to external URLs.
4. **Read the tone.** The phishing emails used the classic persuasion levers: **authority** (a CFO or the town hall), **urgency** (act now) and a **tempting offer** (a paid month off).

## Key lesson
Spelling and grammar are no longer reliable signs of phishing. AI writes clean, convincing emails at scale. The signals that still work are structural: the sender's real domain, where the links actually go, and whether the request makes sense. For anything unexpected or urgent, the fix is **out-of-band verification**: confirm through a second, trusted channel, never by replying to the email itself.

## Detection & defence
**A lookalike domain can pass every email authentication check.** SPF, DKIM and DMARC prove that mail really came from the domain it claims to be from. If the attacker *registers* `warevile.thm` and sets those records up properly, the mail passes. These checks stop someone forging *your* domain, not someone using a domain that looks like yours.

What does catch lookalikes:
- **Similarity matching** against your own domains: edit distance, plus homoglyph normalisation (`I`→`l`, `0`→`o`, `rn`→`m`)
- **Newly registered domains**: lookalikes are usually days old
- **Header mismatches**: `From` vs `Reply-To` vs `Return-Path`

**Scoping an incident after one user reports a phish**

| Question | Log source |
|---|---|
| Who else received it? | Mail gateway / message trace (search by sender, subject, URL) |
| Who clicked? | Proxy or DNS logs for the phishing domain |
| Who submitted credentials? | Proxy logs: `POST` requests to the phishing domain |
| Did anyone log in with those credentials? | Authentication logs: new-location logons for the affected users (see Day 2) |

**Detection logic (Splunk): who clicked the phishing domain** — *index and field names depend on your proxy source*
```spl
index=proxy (url="*warevile.thm*" OR url="*wareviIle.thm*")
| stats count values(http_method) as methods by user, url
```
Any user with `POST` in `methods` likely entered credentials. Reset those first.

**Response:** purge the email from every mailbox, block the domain and URLs, reset credentials for anyone who submitted them, then check their accounts for follow-on activity.

**MITRE ATT&CK:** T1566.002 Phishing: Spearphishing Link · T1656 Impersonation · T1583.001 Acquire Infrastructure: Domains

**Pyramid of Pain:** Blocking `warevile.thm` is low pain; the attacker registers another lookalike tomorrow. Detecting the *pattern* (new domain, close to ours, sending to many users) is much harder to evade.

## SOC / cloud relevance
- **SOC:** Reported-phish triage is one of the most frequent Tier 1 tasks. The skill isn't "is this phishing?" but **how far did it get**: received → clicked → submitted → used.
- **Cloud:** Phishing is a common way into cloud accounts: fake login pages that capture console or SSO credentials, and OAuth consent phishing that grants an attacker's app access without ever taking the password. The follow-up check is the same: look for logins from new locations (CloudTrail `ConsoleLogin`) for any user who clicked.

## Series context
Days 1–3 make one attack chain, in reverse: **Day 3** phishing (Initial Access) → **Day 2** stolen and reused credentials (Credential Access / Valid Accounts) → **Day 1** a local admin account created and used over RDP (Persistence).
