---
name: summarize-incident
description: Write an incident summary from Biggy's data. Use when the user asks for a status update, a shift handoff note, an incident timeline, or an executive summary of an incident for leadership or customers.
---

# Summarize an incident

## Steps

1. Find out which incident and which audience. If the user did not name the audience, write for engineering leadership.
2. Call `ask_biggy` and ask for the facts of the incident: impact, start time, current state, timeline, likely cause, actions taken and the next step. If you already have a `conversationId` for this incident, pass it.
3. If the result has status `running`, wait about 30 seconds, then call `get_conversation` with the same `conversationId`.
4. Write the summary in this structure:
    - **Impact**: who and what is affected, in one or two sentences.
    - **Status**: the current state and the time of the last update.
    - **Timeline**: the main events, oldest first.
    - **Cause**: what is known, and how sure Biggy is.
    - **Next steps**: the action, the owner and the time, when Biggy returned them.
5. Add the link to the Biggy conversation at the end.

## Rules

- Use only facts that Biggy returned. Mark anything that is not confirmed as not confirmed.
- For an executive audience, leave out tool names, hostnames and ticket numbers unless the user asks for them. Keep it to what a reader can decide on.
- Show each time as Biggy returned it, with its time zone.
- Do not send or post the summary anywhere. Give it to the user. To post it, use the `propose-action` skill.
