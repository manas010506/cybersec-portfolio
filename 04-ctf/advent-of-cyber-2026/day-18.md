# AoC 2026 — Day 18: Homemade
> TryHackMe Advent of Cyber 2026 · Living off the land, Sysmon analysis, attack chain reconstruction · 2026-12-18

## The challenge
A week of antivirus alerts from the power grid's Windows machines before the blackout showed **zero detections**. The attackers hadn't dropped obvious malware; they had used Windows' own trusted tools. Using Sysmon logs and CyberChef, I reconstructed the three-stage attack chain from initial execution to persistence.

## How I solved it
1. **Stage 1: initial execution (PowerShell).** Sysmon **Event ID 1** (process creation) showed `explorer.exe` launching `powershell.exe` with a long **Base64-encoded command**. PowerShell's encoded commands are UTF-16LE, so decoding it in CyberChef needed *From Base64* followed by *Decode text (UTF-16LE)*. The decoded command used `IEX (New-Object Net.WebClient).DownloadString(...)`: download a script and run it **directly in memory**, never writing it to disk. **Event ID 3** (network connection) confirmed the outbound HTTP connection.
2. **Stage 2: payload delivery (certutil).** The downloaded script used `certutil.exe`, a built-in certificate utility, with `-urlcache -split -f` to download a second-stage executable and save it in the Windows directory.
3. **Stage 3: persistence (schtasks).** `schtasks.exe /create` registered a task named to **look like a Windows update check**, set to run the payload **at every logon as `SYSTEM`**, so it would survive reboots with the highest privileges.

The way in was **ClickFix**: a phishing lure with a fake CAPTCHA tricked the user into pasting and running the PowerShell command themselves. That's why `explorer.exe` (the Windows shell, which also runs the Win+R dialog) was the parent process.

## Key lesson
Antivirus looks for **known bad files**. This attack used **trusted, Microsoft-signed programs** (PowerShell, certutil, schtasks), each doing something it's technically allowed to do. Nothing looked like malware on its own. What gave it away was the **behaviour and the sequence**: which process launched which, with what command line, followed by which network connection. That's the gap Sysmon fills, and it's why "no AV alerts" doesn't mean "nothing happened".

## Detection & defence
**Data sources that make this visible:**
- **Sysmon Event ID 1:** process creation, with parent process, full command line and hash
- **Sysmon Event ID 3:** network connections by process
- **Sysmon Event ID 11:** file creation (the second-stage executable landing in the Windows directory)
- **Security Event 4698:** scheduled task created
- **PowerShell Script Block Logging (Event 4104):** records the script **after decoding**, so the analyst sees the real command without needing CyberChef

**Detection logic:**
- **PowerShell with an encoded command (`-enc` / `-EncodedCommand`) launched by `explorer.exe`:** normal users almost never do this. It's the ClickFix signature.
- **PowerShell making an outbound connection to a raw IP address**, especially alongside `DownloadString` or `IEX` in the command line or script block.
- **`certutil.exe` with `-urlcache`, or certutil making any network connection:** it has no routine reason to download files from the internet, so it's a safe, low-noise alert even though certutil itself is legitimate.
- **An executable written into `C:\Windows\` by anything other than an installer or Windows Update.**
- **A scheduled task created to run as `SYSTEM` at logon, pointing to an unusual path,** particularly one named to look like a system task.

**Correlate the chain.** Each signal alone could have a legitimate explanation. **Encoded PowerShell → outbound download → certutil fetch → new SYSTEM task, on the same host within minutes** is almost never legitimate. That's a high-confidence alert from individually medium signals.

**Pyramid of Pain:** the attacker's IP and file hash are near the bottom; they'll change next time. Alerting on **certutil downloading files** or **encoded PowerShell from explorer** targets the technique, which is much harder for the attacker to swap out.

**Prevention:** application control (WDAC/AppLocker) or Attack Surface Reduction rules to restrict tools like certutil for normal users, PowerShell Constrained Language Mode, Script Block Logging turned on everywhere, and user awareness that **no legitimate CAPTCHA ever asks you to paste a command**.

**MITRE ATT&CK:** T1204.004 User Execution: Malicious Copy and Paste (ClickFix) · T1059.001 PowerShell · T1140 Deobfuscate/Decode Files or Information · T1105 Ingress Tool Transfer · T1053.005 Scheduled Task · T1036.004 Masquerade Task or Service

## SOC / cloud relevance
- **SOC:** Living-off-the-land attacks are common because they get past signature-based tools. Reading process trees and command lines in Sysmon, decoding obfuscated PowerShell, and rebuilding a chain stage by stage is everyday SOC investigation work.
- **Cloud:** The cloud has its own version, sometimes called "living off the cloud". An attacker with stolen credentials uses **legitimate AWS APIs and tools** (the AWS CLI, SSM Run Command, IAM calls) instead of malware. Every action appears in CloudTrail as a normal, successful API call. As with LOLBins, detection depends on **behaviour and sequence**, such as a new identity enumerating IAM, then creating access keys, then running commands on instances, not on spotting a malicious file.
