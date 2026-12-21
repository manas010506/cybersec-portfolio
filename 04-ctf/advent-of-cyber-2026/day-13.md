# AoC 2026 — Day 13: Neighbourhood Watch
> TryHackMe Advent of Cyber 2026 · SOC fundamentals, alert triage, escalation · 2026-12-13

## The challenge
Wareville lost power. Only the SOC stayed online, on backup power, while a single alert fired from the grid training centre. Working as the SOC analyst in the Wareville Watch simulator, I had to separate routine activity from real anomalies, build a timeline of what happened to the grid controller, and write an evidence-backed escalation hand-off.

## How I solved it
1. **Learned what normal looks like.** I read a routine host connection first to see how a log record is structured, so the anomalies would stand out later.
2. **Triaged a scary-looking alert as benign.** One alert showed the SOC workstation accessing the house generator. Checking the **maintenance schedule** showed it was planned upkeep, so it was a false positive.
3. **Narrowed the haystack.** I filtered roughly 2,500 SIEM records down to the four events on the grid controller (`GRID-TRAIN-01`), then pinned the two that mattered: **three repeated outbound connections to an unapproved IP**, followed immediately by **the controller's heartbeat stopping**.
4. **Escalated without overclaiming.** I classified it as a **lead for investigation, not a confirmed incident**, and wrote the hand-off around what the logs showed, with no guesses about who did it.

## Key lesson
The SOC funnel narrows at each step: **events → logs → alerts → incidents**. An **alert is a question, not a verdict**. One alert in this room was a false positive explained by business context, and the other was a real lead. Neither was "solved" by the alert alone. The analyst's job is to move each alert one step further, as either *closed with a reason* or *escalated with evidence*, and to keep facts separate from guesses in both cases.

## Detection & defence
**1. Context can close an alert, but check that it actually matches.** A maintenance window explained the generator alert. Blanket-suppressing *every* alert during maintenance windows would be a mistake, though: attackers deliberately act during change windows to blend in. Before closing, confirm the alert matches the ticket: the **right account, the right asset, the right time and the expected action**. Anything outside that scope is still a lead.

**2. Critical systems are easy to baseline, so deviations are high-signal.** A grid controller talks to a small, fixed set of systems. Allowlist its expected destinations and alert on **any connection to a destination outside that list**. On a normal laptop that rule would be noise; on a controller, a new destination is rare enough to investigate every time. Repeated connections to the same unapproved address are stronger still, because they suggest something on the controller is deliberately calling out.

**3. Missing logs are a signal too.** The heartbeat *stopping* was as important as the connections. A detection rule can alert when **an expected log source goes silent for longer than its normal interval**. That catches crashed systems, cut network links, and attackers who disable logging. It **can't tell those apart**, which is why the hand-off said "heartbeat stopped after unapproved connections", not "the attacker shut it down".

**4. A good escalation hand-off:**
- **What happened:** the affected asset, the exact timeline, the specific events (unapproved outbound connections → loss of heartbeat)
- **What's known vs unknown:** confirmed facts in one place, open questions in another
- **What to do next:** for example, isolate the controller, identify what is at the unapproved address, and check whether other controllers contacted it
- **What stays out:** attribution, root cause and impact claims that the evidence doesn't yet support

**MITRE ATT&CK for ICS:** an industrial controller going dark maps to the *Impact* tactic, for example **Loss of View (T0829)**, where operators can no longer see the process. It's *consistent with* that technique; the evidence doesn't confirm it yet.

## SOC / cloud relevance
- **SOC:** This is the Tier 1 job in one room: triage, use context, build a timeline, and escalate with evidence. Writing a hand-off that only claims what the logs show is a skill interviewers test directly.
- **Cloud:** The same three patterns appear in AWS. Unexpected outbound traffic from a workload shows up in **VPC Flow Logs** and **GuardDuty** findings, which are alerts to triage, not verdicts. "Expected logs went silent" has a cloud equivalent too: a CloudTrail **`StopLogging`** or **`DeleteTrail`** call, a known attacker step that should always alert.
