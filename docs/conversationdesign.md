# Conversation Design — IT Helpdesk Agent (Byte)

**Project:** Corporate IT Helpdesk Agent
**Platform:** Voiceflow
**Agent name:** Byte
**Company context:** Byte Logistics (fictional)


## 1. Problem framing

Employees need fast resolution for two high-frequency, low-complexity IT requests: password resets and software installation requests. These are well-suited to automation because they're repetitive, low-risk, and don't require human judgment when handled correctly. The goal of Byte is to fully resolve these two cases and cleanly hand off everything else, rather than attempting to be a general-purpose IT bot.

Scoping the agent narrowly was a deliberate choice. A bot that tries to handle every IT issue tends to handle all of them poorly. Limiting Byte to two tasks made it possible to design real validation, real escalation logic, and a consistent persona rather than spreading effort thin across a broad but shallow feature set.

## 2. Initial concept vs. final design

The first draft of this flow was a simple linear path: greet → ask intent → capture email → confirm reset. It worked as a proof of concept but had four gaps that became the focus of the redesign:

| Gap in initial draft | Why it matters | Resolution |
|---|---|---|
| No input validation | Users mistype or enter non-email text constantly in real use; an unvalidated capture passes garbage downstream | Added a condition block with regex validation and a retry loop, capped at 3 attempts |
| No fallback for unrecognized input | Any request outside the two buttons had nowhere to go | Added a third "Something Else" path routing to a dedicated fallback/escalation workflow |
| Software request button led nowhere | An incomplete branch undermines trust in the whole agent, not just that feature | Built out the full software request workflow, including ticket logging and confirmation |
| Resolution was asserted, not verified | "A link has been sent" implied an integration that didn't exist | Made the integration step explicit (real or mocked) and added a failure branch so Byte never confirms an outcome it can't verify |


## 3. Scope boundary strategy

Byte uses a "strict but polite" boundary model: the first out-of-scope request gets one redirect back to supported options; a repeat or forced-escalation condition (e.g. failed validation 3 times, explicit request for a human, hostile tone) routes immediately to a human handoff.

This was chosen over two alternatives considered during design:

- **Fully strict** (refuse immediately, no redirect) — rejected because it makes the bot feel unhelpful for what are often simple clarifications, increasing unnecessary escalations.
- **Fully flexible** (attempt to help with anything) — rejected because IT requests outside Byte's defined scope (permissions, network config, account security) carry real risk if handled by guesswork rather than verified logic. A confident-sounding wrong answer is worse than a redirect.

The one-redirect threshold balances these: it gives the user a chance to self-correct without letting the bot improvise on tasks it isn't built to handle.

## 4. Escalation as a first-class outcome

Escalation is treated as a designed conversation outcome. Every escalation path passes full context: captured variables, the reason for escalation, and conversation history: to the human agent, so the employee never has to repeat themselves. This was a deliberate response to a common failure pattern in support bots: dropping context at the exact moment a human takes over, which is when the user is often already frustrated.

## 5. Trust and honesty constraints

Byte is designed to never assert an outcome it hasn't verified. This shows up in two places:

- The password reset flow branches on the actual result of the integration call (`{reset_status}`), rather than assuming success once the email is valid.
- The playbook explicitly prohibits fabricated ticket numbers, invented policy details, or guessed troubleshooting steps.

This constraint was prioritized over making the bot feel more capable. A bot that occasionally says "I can't verify that, let me get someone who can" is more trustworthy long-term than one that always sounds confident.

## 6. Data minimization

Byte only captures what's strictly required for the active task (email for resets; software name, justification, and email for requests) and never asks for passwords, MFA codes, or security answers in the conversation itself. This reflects a real constraint any production IT bot would need, not just a portfolio nicety — a bot that normalizes typing credentials into chat is a phishing vector waiting to happen.

## 7. What I'd improve with more time

- **Confidence-based routing:** currently the AI Step's intent classification falls back to the fallback flow on any low-confidence result; a more refined version would ask one clarifying question before falling back, rather than escalating immediately.
- **Persistent ticket lookups:** an employee returning to check on an existing software request ticket isn't currently supported. Byte can only create new requests, not retrieve status.
- **Multi-language support:** out of scope for this version, but a real Northwind deployment would likely need it given a distributed workforce.