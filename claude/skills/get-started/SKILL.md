---
name: get-started
description: Connect Biggy and learn what to ask it. Use when the user asks how to set up or sign in to Biggy, asks what Biggy can do, or when the Biggy tools are missing or return a sign-in or permission error.
---

# Get started with Biggy

Biggy is BigPanda's AI agent for IT operations teams. It answers questions about incidents, changes, on-call schedules, knowledge articles and runbooks from the tools connected to the user's Biggy organization.

## Connect

1. On claude.ai and in Cowork, open the Biggy plugin's page and connect the Biggy connector under Connectors. In Claude Code, run `/mcp`, choose `biggy` and authenticate.
2. Sign in with your own Biggy account when the browser opens. Every request runs with your Biggy permissions and is attributed to you.
3. If your team has not set up Biggy yet, start at https://app.biggy.io.

## Try asking

- What incidents are open right now, and which ones are getting worse?
- Which changes deployed in the last 24 hours could explain the database latency?
- Who is on call for the payments service right now?
- Find the runbook for restarting the checkout service.
- Draft an executive summary of today's major incident for leadership.

## How requests are handled

- Questions go to `ask_biggy`, which is read-only and returns an answer with its sources.
- A long investigation returns status `running`. Call `get_conversation` with the same `conversationId` after about 30 seconds to get the answer.
- Changes go to `ask_biggy_act` when it is available. Biggy proposes a plan and waits for the user's approval before it runs anything.
- Each answer links to the full Biggy conversation.

## If it does not work

- The Biggy tools are not listed: the connector is not connected. Do the steps under Connect.
- Sign-in fails or access is refused: the user's Biggy administrator must allow this AI client and give the user's role the permission to connect AI clients. Tell the user to ask their administrator.
- The organization is hosted in the EU: this plugin's connector does not reach it. The user follows the custom connector steps at https://app.eu.biggy.io/connect.
- For anything else: https://www.bigpanda.io/customer-support/.
