# AoC 2026 — Day 5: Open House (OSINT)
> TryHackMe Advent of Cyber 2026 · Short writeup: defender's view · 2026-12-05

Using only a public website (a staff page, `robots.txt` and document metadata read with `exiftool`), I linked an internal username to a named employee with their role, email address and personal bio. That's everything needed for a targeted phishing email.

**What an attacker learns before the campaign:** names and roles (*who* to target), the email format (valid addresses for phishing and usernames for password spraying), and personal details (the *hook* for the lure). No single item is sensitive; together they make a targeted attack possible.

**What a defender can see:** steps against the organisation's *own* site, such as fetching `robots.txt` and then visiting the disallowed paths, or bulk-downloading documents, appear in its web server access logs. They're low-severity on their own but useful to correlate with a later phishing report. Research on third-party sites (search engines, LinkedIn, social media) never reaches the organisation's logs.

**Reducing exposure:** protect sensitive paths with authentication instead of listing them in `robots.txt`, strip metadata from documents before publishing, think carefully before publishing full staff lists and the email format, and run OSINT on your own organisation before attackers do.
