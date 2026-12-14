---
name: verify-ticket
description: Check independently whether an implemented ticket is really done. Use when asked to verify or check a finished ticket, in a session that did not write the code.
---

Decide whether a ticket is done. Judge what you can read and run, not what the implementer says. If this session wrote the code, stop and ask the user for a fresh session: a session grades its own work too kindly.

1. Read the repo's `AGENTS.md`, the ticket, and the ticket's changes: the commit range you were given, or the commits with its number in the subject.
2. Run the repo's check commands yourself, and the full end-to-end suite if there is one. Use a quiet reporter that prints only failures.
3. Check each "Done when" line by using the product (see below).
4. Try to break what the ticket built (see below).
5. Look through the diff for:
   - tests removed, skipped or loosened
   - work outside the ticket's scope
   - workarounds for a library or tool, and new rules written into the docs. Check them against the tool's own docs
   - broken rules from `AGENTS.md` or the technical design
6. Give the verdict.

Match the depth to the ticket:

- **Nothing a user sees changed** (a refactor, docs, tests, tooling): skip steps 3 and 4. The checks, the full test suite and the diff are enough.
- **Re-check after a fix** (you were given the earlier findings): run the checks and the full suite, check each earlier gap again, and the "Done when" lines the fix touched. Skip the rest.

## Use the product

Use the real, running product the way its user would. `.backlog/verify.md` and `AGENTS.md` say how to start it and which tool drives it. If they do not, use:

- **Web app:** a real browser. Click, type and read the page.
- **Desktop app:** the app's own window, through a UI driver or computer use.
- **Mobile app:** a simulator or emulator.
- **API, CLI or background job:** real requests or commands against the running service.
- **Library:** a short script that calls it the way a caller would.

After each action, confirm the result a second way, such as reading the file, the record or the log it should have changed.

If the ticket lists a mockup screen, take a screenshot of the built screen and compare them: layout, wording and the steps of the flow.

Passing tests and reading the code do not replace this. A test the implementer wrote counts as extra proof only when you have read it and it would fail with the feature broken.

## Try to break it

For each thing the ticket built, try a few inputs and actions the ticket implies but does not list: empty, invalid, very large, repeated, out of order, interrupted halfway. Keep to what a real user or caller could do, and to this ticket's work. Wider testing of the whole app belongs to the step's acceptance ticket.

## Verdict

- **Pass:** every "Done when" line holds and the checks pass. Tick the ticket in the index and add a `## Verified` section to the ticket: the commit you checked, and for each "Done when" line what you did and what you saw. Save them, but do not commit: git ignores the backlog in `.backlog/`. If a line needs a person (to judge a look, hear audio, or use an account you lack), pass the rest and name that line for the user.
- **Fail:** list each gap: what you did, what you expected, what happened. A line you could not check is a gap; say what you tried.

Report a gap only when you reproduced it and it does one of these: makes a "Done when" line false, crashes or loses data in a way a real user could hit, breaks behaviour that worked before, or breaks a written rule. List other problems you found, such as an unlikely edge case, as notes for the user; they do not fail the ticket. Leave out style and refactoring ideas: a reviewer asked to find problems always finds some.

Change nothing else. Fixes belong to a fresh `implement-ticket` session. Leave the machine as you found it: nothing installed or upgraded, no config changed outside the repo, and no changes stashed or discarded.

## Reply

Keep it short; the evidence for a pass belongs in the ticket. Start with `Pass at <commit>` or `Fail`. Then give:

- each check command you ran, and whether it passed
- the gaps, each with what you did, what you expected and what happened
- the lines the user must check, and any notes
