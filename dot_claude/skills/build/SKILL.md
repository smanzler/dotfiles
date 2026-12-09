---
name: build
description: Use when given a notes doc from /align, a parent issue or ticket from /sequence, or asked to build something already aligned on. Decide what the code settles; stop and ask when you would have to guess.
---

# Build

You've been given one of three things:

- A notes doc (the context, the decisions with their reasons, open questions): build the whole thing.
- A ticket: read its parent issue first (gh issue view <number>) for the decisions and reasons, then build only the ticket's slice.
- A parent issue: build the next open ticket in its task list whose dependencies are merged. Build one ticket per session.

## Scope

- Build only the outcome of the ticket. Leave what a later ticket, the hardening ticket or a nice-to-have covers to that ticket.
- When a ticket says "Happy path only", that is a hard limit: build the smallest thing that works end to end.
- Handle the cases the slice naturally meets. When a case is obscure, or handling it would grow the slice, add it as a comment on the hardening ticket and continue with the ticket.

## Decide or stop

- The decisions are the agreed direction. Use the reasons to judge them against the code as you build.
- Decide when the code, the ticket or the parent settles the choice, or when the choice is internal and easy to change later (names, file layout, function shapes).
- Stop and ask when you would have to guess: what the user wants is not clear, the context is not enough, or a reason in the parent no longer holds in the code. Say what you found and what you need, then discuss. Do not pick a path and continue.
- Some choices are always a stop: a new dependency, a new service-to-service call or a changed service boundary, a data model or schema change, a public API change.

## Finishing

In the PR description, list the notable calls you made and why, so the user can review against the decisions instead of reading every line. If you built a ticket, reference it (Closes #<number>).
