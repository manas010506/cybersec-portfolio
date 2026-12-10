# Sigma

> **Platform:** TryHackMe · **Phase:** 2 (SOC Core) · **Difficulty:** Medium
> **Date completed:** 2026-12-10 · **Time spent:** [3h, incl. first attempt in Sept]
> **Status:** ✅ Complete

---

## 1. Objective
Learn Sigma, the generic, SIEM-independent format for writing detection rules,
and write a working rule for a real event from my own Splunk investigation.

---

## 2. Core Concepts

### Why Sigma exists
A detection written in Splunk SPL only works in Splunk. If a company moves to
Microsoft Sentinel or Elastic, every detection has to be rewritten. Sigma
separates **the detection logic** from **the query language**: you write the
rule once in YAML, and a converter (pySigma / sigma-cli) turns it into SPL, KQL,
Elastic queries and other backends. This is also why the security community
shares detections as Sigma rules; a Splunk query is useless to a team running
Sentinel.

### Structure of a rule
| Field | Purpose |
|---|---|
| `title`, `id`, `status`, `description` | Metadata. `id` is a UUID that identifies the rule when it is shared |
| `logsource` | **Where** to look: product, service or category of log |
| `detection` | **What** to match: one or more named selections, plus optional filters |
| `condition` | **How** the named blocks combine (boolean logic) |
| `falsepositives` | Known legitimate causes of a match |
| `level` | Severity: informational, low, medium, high, critical |
| `tags` | ATT&CK mapping, e.g. `attack.persistence`, `attack.t1136.001` |

### Why `logsource` matters
`logsource` tells the converter which log type and field mapping to translate
to. Without it, a field like `EventID: 4720` can be checked against the wrong
data, or the rule can't be converted at all. This is the same normalisation
dependency as in a SIEM: correlation and detection only work when the tool knows
what format the data is in.

### Selections, filters and the condition
- A **selection** matches what you are looking for.
- A **filter** matches known-legitimate activity that would otherwise trigger
  the rule.
- `condition: selection and not filter` keeps the matches and drops the known
  false positives.

Filters are how a rule is tuned. A rule without them fires on every legitimate
case too, which produces alert fatigue: analysts start ignoring the alert, and
then they ignore the one that mattered.

### Limitation: one event at a time
A standard Sigma rule evaluates **single events**. It cannot express "event A,
then event B within five minutes". Sequences need **Sigma correlation rules**
or the SIEM's own correlation feature.

---

## 3. My Rules

### Version 1: the basic rule (written from memory)
```yaml
title: Windows User Account Created
status: experimental
description: Detects the creation of a new Windows user account
logsource:
    product: windows
    service: security
detection:
    selection:
        EventID: 4720
    condition: selection
falsepositives:
    - Legitimate user account creation by administrators
level: low
```

### Version 2: with a filter for known provisioning accounts
```yaml
title: Windows Local User Account Created - Excluding Onboarding Service
status: experimental
description: Detects local Windows account creation, excluding the approved onboarding service account
logsource:
    product: windows
    service: security
detection:
    selection:
        EventID: 4720
    filter_onboarding:
        SubjectUserName: svc_onboarding
    condition: selection and not filter_onboarding
falsepositives:
    - Approved account creation by IT administrators or other provisioning tools
level: low
tags:
    - attack.persistence
    - attack.t1136.001
```

`svc_onboarding` is an example value. In a real environment, I would replace it
with the exact creator account recorded in the logs and confirm the field name
against the organisation's Windows event mapping. I would not blindly exclude
all service-account activity: a service account can also be misused. This rule
assumes I am looking at account-creation events from Windows endpoints. If the
same search also includes domain controller logs, I would separate or scope the
domain-account detections; the relevant ATT&CK sub-technique for a domain
account is T1136.002, not T1136.001.

---

## 4. Why the Basic Rule Is a Bad Alert, and What Fixes It
Account creation is a behaviour, not a file hash, IP address or domain. When an
attacker creates an account to keep access to a system, that behaviour sits near
the top of the Pyramid of Pain because it is closer to a TTP than to a simple
indicator. In ATT&CK, creating a local account for persistence maps to
[T1136.001 – Create Account: Local Account](https://attack.mitre.org/techniques/T1136/001/).
The tactic is **Persistence**. If the account is an Active Directory domain
account, I would use T1136.002 instead.

But being high on the Pyramid of Pain does not automatically make an alert
accurate. The Pyramid describes how difficult an indicator or behaviour is for
an attacker to change; it does not tell me how often that behaviour happens for
legitimate reasons. IT teams create accounts as part of normal onboarding, so a
rule that alerts on every Event ID 4720 will be noisy.

A stronger signal is a new account followed shortly afterwards by a change that
gives it privileged group membership:

- **4720:** a user account was created.
- **4732:** a member was added to a security-enabled local group. I would check
  that the group is actually named `Administrators` before treating it as local
  administrator access.
- **4728:** a member was added to a security-enabled global group. This can be
  relevant for groups such as `Domain Admins`, but it is not the same event as
  adding someone to a local Administrators group.

For the local-admin case, I would look for Event ID 4720 followed by Event ID
4732 within a short window, with the account created in 4720 matching the member
added in 4732. Where possible, I would match the account SID from 4720 to the
member SID in 4732 rather than relying only on the account name. A normal
onboarding process may create an account and add it to standard groups, but an
unexpected addition to a privileged group immediately afterwards deserves more
attention. It is still not proof of an attack; some IT roles legitimately need
admin access.

I would add context before raising the severity: was it created outside normal
working hours, which account created it, and did the action come from an
expected IT workstation or provisioning system? I would also look for unusual
or look-alike account names, such as `A1berto` instead of `Alberto`. That is
only a supporting clue, not a detection on its own, because names can be chosen
freely and legitimate names can look unusual.

This needs correlation because the evidence is spread across separate Windows
events. A basic Sigma rule can match 4720 or 4732 individually, but it cannot
prove that the account created in one event is the same account added to the
privileged group in a later event. I would use a Sigma correlation rule, where
supported, or the SIEM's correlation/search feature to join the events by SID
and apply a time window. That gives a more useful detection than alerting on
account creation alone.

---

## 5. Interview Q&A — Two Layers


### Q: What is Sigma and why would a SOC use it?
**A:** Sigma is an open format for writing detection rules in YAML. The main
benefit is that the detection logic is not tied to one SIEM. A SOC can write a
rule once and convert it for tools such as Splunk, Sentinel or Elastic, instead
of maintaining a completely separate version for every platform. The rule
still needs the correct log source, field mapping and tuning before it is useful.

> **↳ Likely follow-up: Your company is on Splunk today. Why not just write SPL?**
> **A:** If the detection is only ever going to be used in Splunk, SPL may be the
> more direct option, especially for complex searches or correlations. I would
> use Sigma when portability and sharing the detection logic matter. Sigma does
> not replace SPL; it gives the team a common format that can be converted to
> different SIEM query languages. I would still test the converted query in the
> target SIEM because field mappings and backend support can differ.

### Q: Write a detection for a new local admin account being created.
**A:** I would look for two events rather than rely on account creation alone.
Event ID 4720 tells me that an account was created. Event ID 4732 tells me that
an account was added to a security-enabled local group. For the local admin case,
I would check that the target group is `Administrators`.

Here is the single-event Sigma rule for the group addition:

```yaml
title: User Added to Local Administrators Group
status: experimental
description: Detects a member being added to the local Administrators group
logsource:
    product: windows
    service: security
detection:
    selection:
        EventID: 4732
        TargetUserName: Administrators
    condition: selection
falsepositives:
    - Approved IT administration or endpoint-management activity
level: high
tags:
    - attack.persistence
    - attack.privilege-escalation
    - attack.t1098.007
```

This rule detects the privileged group addition; by itself, it does not prove
the account was newly created. To detect a **new** local admin account, I would
correlate this event with Event ID 4720 within a short time window and match the
new account's SID (`TargetSid` in 4720) to the member SID (`MemberSid` in 4732).
The target group must also be `Administrators`. The group-addition behaviour
maps to [T1098.007 – Additional Local or Domain Groups](https://attack.mitre.org/techniques/T1098/007/).

> **↳ Likely follow-up: That fires every time IT onboards someone. How do you fix it?**
> **A:** First, I would check whether the activity is expected: who created the
> account, which machine it happened on, which group it was added to, and whether
> it was during an approved change window. I would filter only well-understood
> activity from approved provisioning accounts and systems, rather than
> excluding every account created by IT. I would keep an eye on unusual creators,
> unexpected machines, after-hours changes and accounts that are added to
> privileged groups. I would also review the false positives with the IT team
> and tune the rule based on what is genuinely normal in that environment.

---

## 6. Security Relevance — By Role

- **SOC / Detection Engineering:** Sigma is the common format for writing and
  sharing detections. Being able to read a community rule, judge whether it will
  be noisy, and tune it with filters is everyday detection-engineering work.
- **Cloud Security:** Sigma has log sources for AWS CloudTrail, so the same
  approach applies to cloud detections: for example, alerting on
  `StopLogging` or on IAM policy changes. This is the format for the Phase 3
  CloudTrail detections.
- **AppSec:** web server and WAF logs can be covered by Sigma too, so the SQLi
  detection ideas from my PortSwigger notes could be written as portable rules.

---

## 7. Gotchas & Things I Got Wrong
- First attempt (September): finished the room without understanding what Sigma
  was for. The missing piece was **portability**; once that clicked, the
  structure made sense.
- Didn't know what a `filter` was for. It's the tuning mechanism, and it is what
  separates a rule that works in a lab from one that works in production.
- Assumed a detection high on the Pyramid of Pain was automatically a good
  alert. It isn't: TTP-level behaviour like account creation is also something
  legitimate users do all the time.
- I initially treated Event ID 4720 as if it meant the new account had admin
  rights. It only tells me that an account was created. I need a group-membership
  event, such as 4732 for a local group, to establish whether it was given extra
  privileges.
- I also had to separate 4732 from 4728: 4732 is for a security-enabled local
  group, while 4728 is for a security-enabled global group. The group name still
  matters; the event ID alone does not tell me that the group is privileged.
- The ATT&CK sub-technique depends on the account type. T1136.001 is for a local
  account, while T1136.002 is for a domain account. I should not use the local
  account tag just because the event came from Windows.
- Sigma field names need to match the data and mapping used by the SIEM. Before
  trusting a rule, I would check a real event to confirm fields such as
  `SubjectUserName`, `TargetUserName` and `MemberSid` are populated as expected.

---

## 8. One-Line Summary (for resume/LinkedIn)
I can write a basic Sigma rule for Windows account creation, tune it with a
filter for known provisioning activity, and explain how to correlate account
creation with privileged group changes to make the detection more useful.
# Sigma

> **Platform:** TryHackMe · **Phase:** 2 (SOC Core) · **Difficulty:** Medium
> **Date completed:** 2026-12-10 · **Time spent:** [3h, incl. first attempt in Sept]
> **Status:** ✅ Complete

---

## 1. Objective
Learn Sigma, the generic, SIEM-independent format for writing detection rules,
and write a working rule for a real event from my own Splunk investigation.

---

## 2. Core Concepts

### Why Sigma exists
A detection written in Splunk SPL only works in Splunk. If a company moves to
Microsoft Sentinel or Elastic, every detection has to be rewritten. Sigma
separates **the detection logic** from **the query language**: you write the
rule once in YAML, and a converter (pySigma / sigma-cli) turns it into SPL, KQL,
Elastic queries and other backends. This is also why the security community
shares detections as Sigma rules; a Splunk query is useless to a team running
Sentinel.

### Structure of a rule
| Field | Purpose |
|---|---|
| `title`, `id`, `status`, `description` | Metadata. `id` is a UUID that identifies the rule when it is shared |
| `logsource` | **Where** to look: product, service or category of log |
| `detection` | **What** to match: one or more named selections, plus optional filters |
| `condition` | **How** the named blocks combine (boolean logic) |
| `falsepositives` | Known legitimate causes of a match |
| `level` | Severity: informational, low, medium, high, critical |
| `tags` | ATT&CK mapping, e.g. `attack.persistence`, `attack.t1136.001` |

### Why `logsource` matters
`logsource` tells the converter which log type and field mapping to translate
to. Without it, a field like `EventID: 4720` can be checked against the wrong
data, or the rule can't be converted at all. This is the same normalisation
dependency as in a SIEM: correlation and detection only work when the tool knows
what format the data is in.

### Selections, filters and the condition
- A **selection** matches what you are looking for.
- A **filter** matches known-legitimate activity that would otherwise trigger
  the rule.
- `condition: selection and not filter` keeps the matches and drops the known
  false positives.

Filters are how a rule is tuned. A rule without them fires on every legitimate
case too, which produces alert fatigue: analysts start ignoring the alert, and
then they ignore the one that mattered.

### Limitation: one event at a time
A standard Sigma rule evaluates **single events**. It cannot express "event A,
then event B within five minutes". Sequences need **Sigma correlation rules**
or the SIEM's own correlation feature.

---

## 3. My Rules

### Version 1: the basic rule (written from memory)
```yaml
title: Windows User Account Created
status: experimental
description: Detects the creation of a new Windows user account
logsource:
    product: windows
    service: security
detection:
    selection:
        EventID: 4720
    condition: selection
falsepositives:
    - Legitimate user account creation by administrators
level: low
```

