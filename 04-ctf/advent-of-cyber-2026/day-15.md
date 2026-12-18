# AoC 2026 — Day 15: Who Turned Out the Lights?
> TryHackMe Advent of Cyber 2026 · Network traffic analysis, Wireshark, HTTP forensics · 2026-12-15

## The challenge
The SOC had captured the last minutes of network traffic before Wareville's grid went down. Using Wireshark, I had to filter that capture, reconstruct what the attackers sent, and identify how they cut the power.

## How I solved it
1. **Practised on a training capture.** I applied the `http` display filter and used **Follow → HTTP Stream** to rebuild a sample login exchange into a readable conversation: the full request and response, not scattered packets.
2. **Filtered the blackout capture.** Out of ~200 packets, the `http` filter cut it down to the handful that mattered.
3. **Traced the attacker's requests.** A repeated **User-Agent** string tied the attacker's requests together. The sequence on a grid admin endpoint was clear: first **`401 Unauthorized`**, then a **`POST` that returned `200 OK`**. That's a state-changing request the server accepted, which turned the power off.
4. **Recovered the credentials.** The requests used **HTTP Basic Authentication** over plain HTTP. Wireshark decodes the `Authorization: Basic` header automatically, which showed the username and password in readable form.

## Key lesson
**Base64 is encoding, not encryption.** The Basic Auth header looks scrambled, but anyone who captures the traffic can decode it instantly. Because it was sent over **plain HTTP** with no TLS, the credentials for a critical control system were readable by anyone on the network path, including me, reading a capture file. Logs tell you *that* something happened. Packets tell you **exactly what was sent**, but only if you captured them and the traffic wasn't encrypted.

## Detection & defence
**What to detect** (detection logic):
- **`401` followed by `200` on a sensitive endpoint, from the same source in a short window.** The first attempt failed and a later one succeeded. That could be guessing (as in Day 2) or someone fixing a typo, so it's a lead, not a verdict. On an admin endpoint for a critical system, it's worth checking every time.
- **State-changing requests (`POST`/`PUT`) to control endpoints from an unexpected source.** Only a short, known list of hosts should ever send commands to a grid controller. Anything else should alert, as with Day 13's allowlist.
- **Credentials sent in cleartext.** A network sensor can flag any `Authorization: Basic` header over unencrypted HTTP as a policy violation before anyone abuses it.
- **Pivot on the User-Agent for scoping.** A repeated User-Agent quickly finds all of the attacker's requests. But it's trivial to change, so it's low on the **Pyramid of Pain**: use it to scope, not as the main detection.

**Open question for the investigation:** where did the attacker get valid credentials? A compromised account (Day 2), a secret left in a file (Day 4), or malware that steals passwords are all possible. The capture shows the credentials were used; it doesn't show how they were obtained.

**Fix:** TLS on every admin interface, no Basic Auth over plain HTTP, MFA for anything that can change the physical world, network segmentation so control interfaces can't be reached from general networks, and **rotate the exposed credentials**. They're now in a capture file, which makes them compromised.

**MITRE ATT&CK:** T1078 Valid Accounts (the attacker logged in with real credentials) · T1040 Network Sniffing (the risk cleartext credentials create; anyone in this position could do what I did)

## SOC / cloud relevance
- **SOC:** Full packet capture is expensive, so most SOCs keep it only at key chokepoints and rely on summaries elsewhere (flow records, or protocol logs from a sensor such as Zeek). Knowing what each data source *can and can't* show decides which questions you can answer in an investigation.
- **Cloud:** In AWS, **VPC Flow Logs** record *metadata only*: source, destination, port, bytes, and whether the traffic was accepted or rejected. They would show that a host connected to the controller, but not the endpoint, the `401`/`200` sequence or the credentials. Payload-level visibility like this needs **VPC Traffic Mirroring** to a capture tool, or application/load-balancer logs.
