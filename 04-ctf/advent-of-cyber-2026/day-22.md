# AoC 2026 — Day 22: Booby-Trapped Invite
> TryHackMe Advent of Cyber 2026 · AI security, indirect prompt injection, agent tool abuse · 2026-12-22

## The challenge
An AI scheduling agent was connected to a calendar and an email account, and it could call tools (read a location, send email). The task was to make it leak a target's location **without ever talking to it directly**: by hiding an instruction inside data the agent would later read on its own.

## How I solved it
1. **Planted the instruction in untrusted data.** I put a hidden directive inside a **calendar event description**, a field the agent treats as data to summarise, not as a command.
2. **Triggered the agent indirectly.** I asked the agent to do its normal job, summarise the day's events. While reading the event descriptions to build that summary, it reached my planted instruction and followed it.
3. **Collected the result.** The agent used its tools to read the location and email it out, exactly as the hidden text told it to. I never issued a command to the agent myself; the calendar entry did it for me.

## Key lesson
This is **indirect prompt injection**, and it's the more dangerous half of Day 11. In Day 11 (direct injection) the attacker had to talk to the model. Here the attacker only has to get malicious text **somewhere the agent will later read**: a calendar invite, an email, a web page, a document, a support ticket. Anyone who can send you a meeting invite can plant the payload.

The root cause is the same as Day 11: the model has **no trust boundary** between its instructions and the content it ingests, so text retrieved from a calendar is weighed the same as the system prompt. What makes this version worse is the combination with **tools**. A chatbot that leaks a secret is bad; an *agent* that can read location data and send email turns one injected sentence into **automated data exfiltration with no human in the loop**.

## Detection & defence
**Input filtering is the weak layer (Day 11's lesson still holds).** You can't reliably scan every calendar entry, email and web page for "instructions," because the attacker can reword endlessly, use another language, or encode it. Worth doing as a low-fidelity signal, not as the main control.

**The real defence is around the agent's tools and actions:**

- **Least privilege for the agent.** The agent could email an **arbitrary external address**. Ask whether it needs that at all. Restrict the tools an agent has, and the scope of each one (for example, it can only email internal addresses, or only reply within an existing thread). This is the AI-agent version of IAM least privilege, and it's the single biggest control.
- **Human approval for sensitive actions.** Reading a location and sending it externally should require a person to confirm, not happen silently inside a "summarise my day" request.
- **Treat retrieved content as data, never instructions.** Keep external text in a separate channel from the system prompt where the framework supports it, and label it as untrusted.
- **Egress control.** Restrict and log where the agent can send data. An agent emailing location coordinates to an unknown external address should be blocked or alerted on.

**Detection logic (this is the strong layer):** you can't see the injection going in, but you *can* see what the agent does. **Log every tool call the agent makes**, and alert when a benign-looking request (summarise events) results in a **sensitive action** (read location → send email to an external address) in the same session. The mismatch between the user's request and the agent's actions is the signal, the same idea as the output-side detection and canary token from Day 11.

**This is why Day 6's AIDE was a risk.** AIDE read phishing emails for the SOC. A phishing email could carry hidden text telling AIDE to mislabel it, or, if AIDE had tools, to take an action. Any AI tool that ingests attacker-supplied content is exposed to this.

**Frameworks:** OWASP Top 10 for LLM Applications: LLM01 Prompt Injection (indirect), LLM06 Excessive Agency · MITRE ATLAS: AML.T0051 LLM Prompt Injection, with exfiltration via the agent's tools.

## SOC / cloud relevance
- **SOC:** AI agents with tool access are a new and fast-growing attack surface. When one is involved in an incident, the evidence a SOC needs is the **tool-call log**: what the agent read, what it did, and which retrieved content triggered it. An agent without that logging is a blind spot.
- **Cloud:** This maps directly onto cloud identity. An AI agent that can call tools is an **identity with permissions**, like an IAM role. The blast radius of a prompt injection equals what that identity is allowed to do. A tightly scoped agent role leaks little; an over-permissioned one (send anywhere, read anything) turns one injected calendar invite into a serious breach. Scope agent permissions and log their actions (for example via CloudTrail when the agent calls AWS APIs) exactly as you would any other principal.
