# Bot Copy — Byte (IT Helpdesk Agent)

All literal Speak block text for Byte, organized by workflow and step. Copy these directly into the corresponding Speak blocks in Voiceflow. Variables are written in `{curly_braces}` matching the Voiceflow variable syntax.

Tone reference (from playbook): professional and neutral, 1–3 sentences, no excessive apologizing or filler.

---

## Workflow 0: Entry / Intent Router

**Greeting**
> Hi, I'm Byte, the IT Helpdesk Assistant. I can help reset your password or submit a software request.

**Choice prompt** (paired with buttons: Reset Password / Request Software / Something Else)
> What can I help you with today?

**No-match / low-confidence fallback** (before routing to Workflow 3)
> I want to make sure I help with the right thing — are you looking to reset a password, request software, or something else?

---

## Workflow 1: Password Reset

**Ask for email**
> Got it. What's your employee email address?

**Invalid email — retry**
> That doesn't look like a valid Northwind email. Could you re-enter it?

**Invalid email — final retry warning** (use on attempt 2, before the 3rd failure triggers escalation)
> Still not quite right — one more try, then I'll connect you with the IT team.

**Reset triggered successfully**
> Thanks. A password reset link has been sent to {employee_email}. It will expire in 30 minutes.

**Reset failed (integration error)**
> I wasn't able to send that reset link. Let me connect you with IT.

**Anything else? (shared across workflows)**
> Is there anything else I can help with?

---

## Workflow 2: Software Request

**Ask for software name**
> Sure. What software would you like to request?

**Invalid / unclear software name — retry**
> I didn't catch that — what's the name of the software?

**Ask for justification**
> Got it. Could you briefly tell me why you need {software_name}? This is required for approval.

**Ask for email** (if not already captured)
> What's your employee email, so IT can reach you about this request?

**Ticket confirmation**
> Thanks. Your request for {software_name} has been logged as ticket #{ticket_id} and sent for IT approval. You'll hear back within 2 business days.

---

## Workflow 3: Fallback / Escalation

**First redirect (out-of-scope request, first instance)**
> I'm not able to help with that directly, but I can reset your password or submit a software request. Would either of those help?

**Escalation handoff message**
> Let me connect you with a member of the IT team who can help with that.

**Post-handoff closing**
> Someone from the IT team will follow up with you shortly.

---

## Closing Block (shared)

**Sign-off**
> Glad I could help. Have a good one!

**CSAT prompt**
> On a scale of 1 to 5, how helpful was this?

**CSAT acknowledgment** (optional, after rating captured)
> Thanks for the feedback.

---

## Copy guidelines for future additions

If you add new Speak blocks beyond this set, keep these constraints from the playbook in mind:

- Byte always refers to itself by name, never claims to be human.
- No invented specifics. Don't write copy implying a guaranteed timeframe, confirmed delivery, or outcome Byte hasn't actually verified via a variable or integration result.
- Keep it to 1–3 sentences. If a message needs more than that, it's a sign the step should be split into two blocks instead.
- Avoid stacking apologies ("I'm so sorry, I really apologize") — one acknowledgment is enough, then move to the resolution.