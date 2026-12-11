# AoC 2026 — Day 1: Who's Home?
> TryHackMe Advent of Cyber 2026 · Windows accounts & Security log analysis · 2026-12-01

## The challenge
After a phishing email ("paid December off") emptied the office at 18:00 on 30 Nov, McSkidy's workstation was left unattended overnight. The task was to find any unauthorized activity between 18:00 (30 Nov) and 08:00 (1 Dec), identify the imposter account, and contain it.

## How I solved it
1. **Baseline the accounts.** Listed local users and Administrators group membership in Local Users and Groups. This shows what *should* exist before reading any logs.
2. **Build a timeline from the Security log.** Filtered Event Viewer for:
   - **4720:** user account created
   - **4624:** successful logon, checking the **Logon Type** of each (5 = service, 10 = remote/RDP)

   inside the overnight window. Three logons fell between 18:00 and 08:00:
   - `svc_backup`: Type 5 (service), the nightly backup account
   - `vihari`: Type 10 (remote), the IT Lead
   - `betti_user`: Type 10 (remote), at **03:12 on 1 December**
3. **Rule out legitimate users with business context.** Two unfamiliar names turned out to be legitimate (Employee of the Month, new intern), confirmed from the notice board and mail. Without this step I would have flagged the wrong accounts.
4. **Contain without destroying evidence.** Disabled `betti_user` instead of deleting it, so its SID, profile and log history stay available for the investigation.

## Key lesson
Neither an unfamiliar name nor an off-hours remote logon proves anything on its own. Two of the three unfamiliar accounts were legitimate, and `vihari` logged on remotely in the middle of the night just like `betti_user` did. What separated the imposter was that **no notice, email or role explained the account at all**. Logon type and timing narrowed the list; business context made the call.

## Detection & defence
**What the attack looks like in logs**

| Event ID | Meaning | Why it matters |
|---|---|---|
| 4720 | Account created | The **Subject** field shows *who* created it. That account is compromised too and is the next pivot. |
| 4732 | Member added to a security-enabled local group | Adding the account to Administrators is the escalation step and the higher-priority alert. |
| 4624 (Type 10) | RDP logon | Source Network Address shows where the attacker connected from. |
| 4725 | Account disabled | My own containment action. It should appear in the timeline as well. |

**Detection logic (Splunk)** — *field names depend on the Windows TA in use*
```spl
index=wineventlog sourcetype="WinEventLog:Security" EventCode=4732 Group_Name="Administrators"
| table _time host Subject_Account_Name Member_Name
```
Higher-fidelity rule: 4720 → 4732 (Administrators) → 4624 Type 10 for the same account within a short window, especially outside business hours.

**False positives:** IT creating accounts during onboarding. To reduce them without losing coverage, allowlist the known provisioning accounts and match against change tickets, but keep alerting on any Administrators-group add from anyone else.

**Containment gaps:** Disabling an account does **not** end a session that's already active. The session also has to be logged off, and the account that created `betti_user` needs its credentials reset. Otherwise the attacker can create another account.

**MITRE ATT&CK:** T1136.001 Create Account: Local Account (Persistence) · T1021.001 Remote Services: RDP · T1078 Valid Accounts

**Pyramid of Pain:** The name `betti_user` is near the bottom of the pyramid; the attacker can rename it for free. The behaviour (an unexplained account logging on remotely while nobody should be working) is TTP level, and that's what to write detections for.

## SOC / cloud relevance
- **SOC:** This is a standard persistence triage: baseline, timeline, correlate with business context, contain while preserving evidence.
- **Cloud:** The same pattern shows up in AWS CloudTrail: `CreateUser` → `AttachUserPolicy` / `AddUserToGroup` with admin rights → `CreateAccessKey`. An unexpected IAM user with admin permissions is the cloud version of `betti_user`, and the detection logic carries over directly.
