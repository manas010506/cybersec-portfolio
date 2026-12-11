# AoC 2026 — Day 8: Behind Every Door (Directory Brute-Forcing)
> TryHackMe Advent of Cyber 2026 · Short writeup: defender's view · 2026-12-08

Using Gobuster with a common-paths wordlist, I found an unlinked admin login panel and, by adding a file-extension search, an environment (`.env`) file in the public web root. It contained admin credentials in plain text, which got me into the dashboard. Hiding a page by not linking to it isn't access control: if the server returns it without authentication, anyone who guesses the URL gets in.

**What it looks like in web server logs:** one client IP making hundreds or thousands of requests within seconds, in wordlist order, almost all returning `404`. Gobuster's default user-agent identifies the tool, but it can be changed with one flag, so the **behaviour** (request rate, 404 ratio, many distinct paths) is the stronger signal. The line that matters most is the rare `200` in that noise: it means the scan **found something**. Follow that IP's next requests: reading the `.env` file, then a `POST` to the admin login, is the chain that turns a scan into a compromise.

```spl
index=web
| bin _time span=1m
| stats count as total count(eval(status=404)) as not_found dc(uri_path) as distinct_paths by clientip, _time
| where not_found > 100
```
*Index and field names depend on the web log source in use.*

**Defence:** put real access control on admin panels (authentication, plus an IP allowlist or VPN), keep `.env` files outside the web root and block dotfiles in the server config, rate-limit or use a WAF to slow scanning, and treat any exposed secret as compromised: **rotate it**, and check the access logs for anyone else who fetched the file. *MITRE: T1595.003 Active Scanning: Wordlist Scanning · T1552.001 Credentials In Files.*
