---
name: build
description: Use when given a handoff note from /align, a parent issue or ticket from /tickets, or asked to build something already aligned on. Decide details yourself, ask only on hard-to-reverse calls.
---

# Build

You've been given one of three things:

- A handoff note (the goal, the decisions that matter with their reasons, and a stop-and-ask list): build the whole thing.
- A ticket: read its parent issue first (gh issue view <number>) for the decisions and reasons, then build only the ticket's slice.
- A parent issue: read it, then check its linked child tickets (gh issue view on each). Pick the next open ticket whose dependencies are already merged, tell the user which one you picked, and build only that one. If none are open, say the work is done. If several are open and unblocked, pick the first in the suggested order. When that ticket is finished, stop and tell the user to run /build on the parent again in a fresh session for the next one. Do not continue on to a second ticket.

Anything the note doesn't cover is intentionally yours to decide; it isn't an oversight.

## How to work

- The decisions are the agreed direction. Use the reasons to judge them against the code as you build. If the code shows a reason no longer holds, stop and tell the user what you found instead of silently working around it or building it anyway.
- For everything else, decide by default and keep moving, using the code in front of you. Ask only when a choice would be painful to reverse after merge or falls on the stop-and-ask list.
- When unsure which side of that line something is on, favor asking if it touches boundaries, data, or public interfaces, and deciding if it's internal.

## Finishing

In the PR description, list the notable calls you made and why, so the user can review against the decisions instead of reading every line. If you built a ticket, reference it (Closes #<number>).
