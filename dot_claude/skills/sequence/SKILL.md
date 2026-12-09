---
name: sequence
description: Use after /align to talk through build order with the user. When the order is agreed, turn it into a parent issue, thin vertical-slice child tickets, and standard review, hardening and reflection tickets.
---

# Sequence

Goal: agree with the user on the order to build in. The tickets are the output of that conversation, made at the end. This is ordering and slicing, not deciding what to build: those decisions are in the notes doc from /align.

## Start

1. Read the notes doc (`docs/notes/<topic>.md`). If the user gave no path, look in `docs/notes/`; if there is none, ask.
2. Check each Unverified claim that a decision uses, against the library's docs or the code. Mark it confirmed or wrong in the doc. When a claim is wrong, tell the user and discuss the decision again before you continue.
3. Explore the code you need to cut slices.

## Discuss the order

1. Open with a proposed order and the reason for each step. Then follow the user's pushback; this is a two-way conversation.
2. Talk through: the smallest usable first version and what waits; what depends on what; what can run in parallel; where the risk is.
3. Put risk early: when a slice rests on a decision that is hard to change later, order it early, so the decision meets real code before much is built on it.
4. Settle with the user the Open questions that change the order or where a slice ends. Leave the rest for build, and name each one in the ticket that meets it.
5. Keep a Build order section in the notes doc current. End each reply that changed it with one line per decision: `Noted: <decision>, because <reason>.`
6. Create no issues until the user says the order is right.

## Slice tickets

Each slice ticket:

- Is a thin vertical slice, written as an outcome ("users can export a report as CSV"), not as implementation ("add ExportService with toCsv").
- Has no detail-level decisions (naming, file layout, function shapes).
- States dependencies ("needs #12 merged first") and behavior criteria only.
- Names the cases it leaves for later and where they go: "<cases> go in #<hardening>."

Mark the first slices: "Happy path only: build the smallest thing that works end to end."

## Standard tickets

Every stack gets these three, after the slices, in this order. Their bodies are the files in `templates/` beside this file. Replace `{parent}` and `{hardening}` with the issue numbers, and label each issue with the template's name.

1. Review (`templates/review.md`, label `review`)
2. Hardening (`templates/hardening.md`, label `hardening`)
3. Reflection (`templates/reflection.md`, label `reflection`)

## Create the issues

1. Make sure the labels exist: `gh label create <name> --force` for `review`, `hardening` and `reflection`.
2. Create the parent issue with `gh issue create`. Its body is the notes doc as it is after the checks and the user's answers. From now on the parent is the source of truth; the notes doc stays as a record.
3. Create the hardening ticket, so the slice and review tickets can name it. Then create the slices, the review and the reflection tickets. Each slice body has its outcome, dependencies and criteria, and the line: "Part of #<parent>. Read the parent for the decisions and their reasons."
4. Edit the parent to add a task list of every child, in build order.
4. Give the user the links and the build order, and say which tickets can run in parallel.

Never restate the decisions in child tickets, so tickets can't drift from the parent.
