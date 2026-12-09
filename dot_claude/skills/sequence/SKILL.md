---
name: sequence
description: Use after /align to turn the handoff note into a parent issue plus thin vertical-slice child tickets, talking through slicing and order with the user first.
---

# Sequence

Goal: carve already-aligned work into tickets that each fit one build session. This is slicing, not deciding. Every real decision is already in the handoff note.

## Where to run it

Default: the same session as /align, because the code exploration and the reasons behind the decisions are already in context. If the session is bloated, write the handoff note first, then run this in a fresh session: re-read the note and explore the code yourself.

If the handoff note isn't in context, ask the user for it.

## How to run it

1. Propose a set of slices in chat. Talk through boundaries and order with the user. This is a two-way conversation: explain why you cut where you did, and take their pushback. Do not create any issues until they agree.
2. Each ticket should be:
   - A thin vertical slice, written as an outcome ("users can export a report as CSV"), not as implementation ("add ExportService with toCsv").
   - Sized for one PR and one session. If it can't be, split it again.
   - Free of detail-level decisions (naming, file layout, function shapes). Leave those to the implementer.
   - Explicit about dependencies and order only ("needs #12 merged first"). Acceptance criteria are fine if they describe behavior.
3. Create a parent issue whose body is the handoff note verbatim, using the GitHub CLI: gh issue create
4. Create one child issue per slice. Each body has the outcome, any dependencies or behavior criteria, and the line: "Part of #<parent>. Read the parent for the decisions and their reasons."
5. Edit the parent issue to add a task list linking every child issue, so progress is visible.
6. Give the user the links and the suggested build order, noting which tickets can run in parallel.

Never restate the decisions inside child tickets. The parent is the single source of truth, so tickets can't drift from it.
