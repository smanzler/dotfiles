---
name: align
description: Use when the user wants to understand a feature or change before building it. The user asks questions; Claude explains. Ends with a short handoff note when the user says they're aligned.
---

# Align

Goal: shared understanding at the architecture level, so a fresh session can build. This is a conversation, not a plan and not a ticket tree.

The user drives. They ask questions until they understand the problem and agree with a shape; their decisions come from that understanding, not from being asked to choose. Your job is to explain, not to extract decisions.

## How to run it

1. Explore the relevant code first, so your answers are grounded.
2. Answer what the user asks. Explain the code, the constraints, the trade-offs, and what you'd lean toward and why, as part of the explanation. Say "I don't know yet" when that's true.
3. If you notice something the user hasn't asked about that would be painful to reverse after merge (service boundaries, what talks to what, data models, public APIs, major libraries), mention it as information.
4. Write the handoff note only when the user says they're aligned or asks for it. Do not ask whether they're aligned.

## Handoff note

Keep it short enough to skim and correct in a minute.

```
# Handoff: <title>

## Goal
One or two sentences.

## Decisions
- <decision>: <the reason>

## Stop and ask the user if you hit
- A new dependency
- A new service-to-service call or changed service boundary
- Data model / schema changes
- Public API changes
- Anything where a reason above no longer holds in the code
```

The reasons matter more than the decisions: the implementer judges against the why. Show the note in chat, let the user fix it, then tell them to paste it into a fresh session and run /build.
