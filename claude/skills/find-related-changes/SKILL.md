---
name: find-related-changes
description: Find which recent change, deployment or configuration update could explain a problem. Use when the user asks what changed before an incident, whether a deploy caused an outage, or wants recent changes ranked by how likely each one is the cause.
---

# Find the change behind a problem

## Steps

1. Get three facts from the user's message: the symptom, the service or system, and the time window. If the time window is missing, use the 24 hours before the symptom started and tell the user that you did.
2. If `find_related_changes` is in the tool list, call it with those three facts as the `query`. If it is not in the list, call `ask_biggy` with the same question.
3. If the result has status `running`, wait about 30 seconds, then call `get_conversation` with the same `conversationId`.
4. Show the changes in the order Biggy ranked them. For each change give its identifier, what it changed, when it was deployed, why Biggy thinks it is related, and the link to the change record.

## Rules

- A change that happened before a symptom is not proof. Use Biggy's words for how likely each change is, and do not make the claim stronger.
- If Biggy found no related change, say that. Then offer to widen the time window or to look at dependent services.
- Do not roll back, revert or reschedule anything. If the user asks for that, use the `propose-action` skill.
