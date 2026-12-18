---
name: find-runbook
description: Find the runbook, the procedure or the knowledge article for an operations task. Use when the user asks how to restart, fail over, roll back or repair a service, or asks for the documented steps for an alert or a failure.
---

# Find a runbook or a knowledge article

## Steps

1. If `search_knowledge` is in the tool list, call it with the task and the service as the `query`. If it is not in the list, call `ask_biggy` and ask for the runbook for that task.
2. Give the steps in the order the document has them, with the title and the link of the source.
3. If more than one document matches, show the best match first and list the others by title and link.

## Rules

- Quote the steps from the document. Do not add steps, commands or values that are not in it.
- If the document looks old or conflicts with another document, say so and show both links.
- If Biggy finds no document, say that. Do not write a procedure from general knowledge and present it as the organization's runbook.
- Do not run the steps. The user runs them, or asks for an action through the `propose-action` skill.
