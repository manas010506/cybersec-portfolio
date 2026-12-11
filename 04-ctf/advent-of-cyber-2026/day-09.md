# AoC 2026 — Day 9: Next Door Neighbour (IDOR)
> TryHackMe Advent of Cyber 2026 · Short writeup: defender's view · 2026-12-09

Logged into the Gazette Subscriber Portal as a normal user, I saw that my profile was fetched by a numeric ID in the request. Changing that number returned other residents' private records with no authorization error, because the server never checked that the logged-in user **owned** the record they asked for. Because the IDs were sequential, the entire subscriber database could be read just by stepping through the numbers. This is **Insecure Direct Object Reference (IDOR)**, a form of Broken Access Control (OWASP A01; in APIs, *Broken Object Level Authorization*).

**Why it's hard to detect:** unlike SQL injection, an IDOR request contains **nothing malicious**. There's no payload, no odd characters, and it comes from an authenticated session and gets a `200` back. A WAF has nothing to match on. Detection has to be **behavioural**: one session requesting many different object IDs, often in sequence, much faster than a human would click. The strongest signal needs **application logging** that records both the session's user and the owner of the record returned, because "user A read user B's record" can only be seen where both are known.

```spl
index=web uri_path="/profile*"
| rex field=uri_query "id=(?<obj_id>\d+)"
| stats dc(obj_id) as distinct_ids by session_id, clientip
| where distinct_ids > 5
```
*Field names and the threshold depend on the application and how its users normally behave.*

**Fix:** an ownership check **on the server, on every request** (deny by default). Hiding the ID from the UI, Base64-encoding it, or switching to random UUIDs makes IDs harder to guess but doesn't fix the missing check. Once the check is in place, log the denials: a spike in `403`s from one session is the same enumeration attempt, now failing and visible.
