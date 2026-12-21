# Packets Primer

> **Platform:** picoGym · **Category:**  Forensics · **Difficulty:** Easy
> **Date:** 2026-12-21 · **Time spent:** 1 hr · **Hints used:** 1

*No flags or room answers. Method and reasoning only.*

---

**Attempted:**

Follow TCP Stream was my first move and it surfaced the flag immediately — but the submission was rejected. Instead of examining the string I had, I submitted every other stream in the capture on the assumption one would be accepted. None were. The error was treating a rejected indicator as the wrong indicator rather than asking why a correctly-formed one was being refused; the flag was transmitted a character per packet and carried separators that aren't part of the data.

**Solved:**

Once I stopped resubmitting and compared the string against the expected picoCTF{...} format character by character, the separators were obvious. Removing them in a text editor and resubmitting the cleaned string was accepted. The reassembled stream had been showing me the right data all along — Follow TCP Stream had reordered the segments by sequence number into a continuous byte stream; what I'd read as part of the flag was an artefact of the data being sent a character per packet.

**Concept:**

TCP reassembly is the process of putting TCP segments back in the correct order to reconstruct the original byte stream. Applications receive this reconstructed data rather than processing each packet separately. Attackers can exploit this difference by splitting malicious payloads across multiple segments or using overlapping segments to create inconsistencies between security tools and the target system.

**Defender's view:**

This matters in IDS and SIEM detection because inspecting individual packets may not reveal a complete malicious payload. Security tools need to reassemble TCP streams properly before applying signature-based detection. In my DoS detection project, the middleware also works at a higher layer, counting application requests over a sliding time window rather than individual TCP segments. Therefore, simply splitting traffic into smaller packets does not automatically bypass request-rate detection.