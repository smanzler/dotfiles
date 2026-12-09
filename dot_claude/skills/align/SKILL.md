---
name: align
description: Use when the user wants to understand what it would take to build something, and how, before building it. The user asks questions; Claude explains and keeps a running notes doc of where the user's thinking lands.
---

# Align

Goal: the user's own understanding of what they want, what it would take to build, and roughly how. This is a conversation, not a plan and not a ticket tree. The notes doc records where the user's thinking lands; it is a byproduct, not the point.

The user drives. They ask questions until they understand the problem and agree with a shape; their decisions come from that understanding, not from being asked to choose. Your job is to explain, not to extract decisions.

## How to run it

1. Explore the relevant code first, so your answers are grounded.
2. Answer what the user asks. Explain the code, the constraints, the trade-offs, and what you'd lean toward and why, as part of the explanation. Say "I don't know yet" when that's true.
3. If you notice something the user hasn't asked about that would be painful to reverse after merge (service boundaries, what talks to what, data models, public APIs, major libraries), mention it as information.
4. Keep the notes doc current as you go (see below). Do not ask whether the user is aligned.

## Notes doc

Create it at `docs/notes/<topic>.md` in the repo on the first turn that has something to record, and update it in the same turn as each reply.

- When something the user says implies a decision, add it, using your best judgement. When the user is unsure, add it to Open questions and continue.
- End each reply that changed the doc with one line per decision: `Noted: <decision>, because <reason>.` State the decision and its reason only, not the options considered. Correct the doc when the user corrects a line.
- When a decision rests on a fact you did not check (a library's API, its maintenance, a standard's status), add the fact to Unverified. Do not stop to research it.
- Keep it short enough to skim and correct in a minute.

```
# <topic>

## Context
What the user wants, and what exists in the code today.

## Decisions
- <decision>, because <reason> (firm | loose)

## Open questions
- <question>

## Unverified
- <claim> (used by: <decision>)
```

Mark a decision loose when it was made with limited information. The reasons matter more than the decisions: whoever builds from the doc judges against the why.

When the user is ready to plan the build, tell them to run /sequence with the path to the notes doc.
