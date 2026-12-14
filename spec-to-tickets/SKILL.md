---
name: spec-to-tickets
description: Break an agreed spec into a backlog of small tickets that a coding agent can build one at a time. Use when a spec is agreed and the user wants tickets, a backlog or a breakdown.
---

Break the spec into tickets, so that finishing every ticket finishes the spec. Read the spec, its mockups and its spike results in `.backlog/specs/<short-name>/`, and the technical design (the spec's own section, or `.backlog/architecture.md`) first.

## How to slice

- **Vertical slices.** A ticket cuts one narrow path through every layer it needs (data, logic, UI, tests) and ends with something a person or an agent can try. Data-only, content-only and wide mechanical changes are the exceptions; say so in the ticket.
- **One session each.** Size is the agent context a ticket needs, reading included: S is under 100k tokens, M is 100k to 200k, L is 200k to 300k. Split anything larger. Aim for S and M: use L only when the work cannot be split into parts that can each be proven on their own.
- **Order.** Follow the spec's build plan step by step. The first ticket makes the check command and the app run, and starts `.backlog/verify.md`: how an agent starts the app, drives a feature and cleans up. Put risky work early. Each ticket lists the tickets it depends on.
- **Acceptance.** End each step with a ticket that runs the step's "done when" on the real build and fixes what breaks.
- **Mockups.** A ticket that builds a screen from the mockup lists that screen's screenshot under "Read first", and one "Done when" line says the screen matches it in layout, wording and flow.
- **Open decisions.** A decision that needs the app to exist goes to the ticket that can test it, with the doc where the answer gets recorded.

## Ticket format

Save each ticket as `.backlog/tickets/<number>-<short-name>.md`. Git ignores `.backlog/`, so never commit these files. Number by step (101, 102, then 201), which leaves room to add tickets later.

```markdown
# 101: Scaffold the app

Step 1, Foundation. Size: L. Depends on: none.

## Goal

One sentence: what exists when this ticket is done.

## Read first

- The doc sections this ticket needs, and nothing else.

## Build

- What to build, as behaviour and decisions.

## Not in this ticket

- Nearby work, and the ticket it belongs to.

## Done when

- Checks that someone who did not write the code can run or see.
```

Write for a reader who has only the repo. Point to doc sections instead of repeating them. Describe behaviour instead of naming files or pasting code, which go stale.

## Index

Write `.backlog/tickets/README.md` with:

- a link to the spec and the technical design the tickets build
- the check commands a finished ticket must pass
- one table per step: Done (`[ ]`), Ticket (a link), Size, Depends on
- a table of which tickets build each part of the spec. Use it to confirm nothing in the spec is missed.

If `AGENTS.md` names a tracker such as Linear, create the tickets there instead, with the same sections and its blocking links.

## Done when

Show the user the steps with their ticket counts, and anything you added or changed that the spec did not say. The backlog is done when they approve the slicing and the order.
