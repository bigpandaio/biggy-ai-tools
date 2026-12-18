---
name: check-on-call
description: Find who is on call for a team or a service, now or at a given time. Use when the user asks who is on call, who to escalate to, who owns a service during an incident, or when a shift changes.
---

# Check who is on call

## Steps

1. Find the team or the service in the user's message. If the user named neither, ask which one.
2. If `who_is_on_call` is in the tool list, call it with the team or service and the time as the `query`. If it is not in the list, call `ask_biggy` with the same question.
3. Give the person's name, the schedule or rotation, the shift end, and the next escalation level when Biggy returned them.

## Rules

- Show each time exactly as Biggy returned it, with its time zone. Do not convert it to another zone.
- If Biggy returns more than one schedule for the name the user gave, list them and ask which one the user means.
- Do not page or message anyone from this skill. If the user asks you to page someone, use the `propose-action` skill, which waits for the user's approval.
