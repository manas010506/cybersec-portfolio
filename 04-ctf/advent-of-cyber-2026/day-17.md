# AoC 2026 — Day 17: Unwrap the Evidence
> TryHackMe Advent of Cyber 2026 · Digital forensics, magic bytes, EXIF, embedded archives · 2026-12-17

## The challenge
A suspicious file with no extension, `grid_dump`, was recovered from the attackers' machine. It wouldn't open, because its first bytes had been wiped to hide what it was. The task: work out its real format, repair it, examine the recovered image and its metadata, and extract a hidden archive with the attackers' instructions.

## How I solved it
1. **Identified the file from its bytes, not its name.** `file grid_dump` reported only generic `data`, because the **magic bytes** (the signature at the start of a file that tools use to recognise its format) had been zeroed out. Viewing the header with `xxd grid_dump | head` still showed readable ASCII markers from the format's internal structure, which gave the true file type away.
2. **Repaired the header.** I restored the correct signature with `hexedit`, and the file opened as an image.
3. **Examined the image and its metadata.** The image itself contained a visual clue, and `exiftool` showed embedded metadata, including the capture timestamp and GPS coordinates.
4. **Carved out a hidden archive.** `binwalk` found a password-protected ZIP **appended inside the same file**. Using a password clue found during the investigation, I extracted it and recovered the attackers' orders, including their **command-and-control (C2) server** address.

## Key lesson
A file's name and extension are labels, and labels can lie. Its **content** decides what it really is. The attackers used two simple tricks: **wiping the signature** so tools couldn't identify the file, and **appending an archive** so a harmless-looking image carried hidden data. Neither needs special tools to undo, but both work against defences that only check names, extensions or the first few bytes.

## Detection & defence
**Why attackers wipe or fake signatures:** email attachment filters, upload checks, data-loss-prevention (DLP) tools and some scanners decide what a file is from its extension or signature. A file that reports as `data` may get through checks that would block an archive. **"Unknown type" isn't "harmless"; it should get more scrutiny.**

**What to flag:**
- **A mismatch between a file's extension or declared type and its actual signature**, for example a `.jpg` whose bytes say ZIP
- **Files with no recognisable signature** moving through email, uploads or outbound traffic, especially to external destinations
- **Extra data after a file's normal end** (an appended archive). `binwalk`-style scanning finds it, and so do file-analysis features in many email and endpoint security tools

**Evidence handling (what I'd do in a real case):** repairing a header **changes the evidence**. In a real investigation: take a hash (`sha256sum`) of the original first, work only on a **copy**, record every change, and hash the result. That way you can prove what the original was and that your analysis didn't alter it.

**Treat metadata as a lead, not proof.** EXIF timestamps and GPS coordinates are easy to edit, so they need corroboration from other evidence. From the defender's side, this is also why organisations should **strip metadata** before publishing files (Day 5).

**Using the recovered C2 address:** search for it across proxy, firewall, DNS and flow logs to find **every other host that contacted it**. That's how one recovered file turns into the scope of the whole incident. Block it too, but remember an IP is low on the **Pyramid of Pain**: the attackers can move to a new server cheaply, so the hunt matters more than the block.

**MITRE ATT&CK:** T1027 Obfuscated Files or Information (wiped signature, hidden archive) · T1071 Application Layer Protocol / C2 infrastructure (the recovered server address)

## SOC / cloud relevance
- **SOC:** Analysts regularly get suspicious files from alerts, emails and endpoint quarantines. Identifying a file by its bytes, handling it so it stays valid evidence, and turning its contents into IOCs to hunt for are core incident-response skills.
- **Cloud:** In Amazon S3, an object's `Content-Type` is metadata *set by whoever uploaded it*. S3 doesn't check it against the file's actual bytes. So a bucket that accepts uploads can't trust declared types. Content needs to be checked on upload, for example with malware scanning such as **GuardDuty Malware Protection for S3**, plus validation of the real file type in the application.
