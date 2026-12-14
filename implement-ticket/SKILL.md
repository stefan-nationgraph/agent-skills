---
name: implement-ticket
description: Build one ticket from a backlog, with tests, and commit it. Use when asked to implement, build or work on a ticket.
---

Build one ticket in this session, then stop.

1. Read the repo's `AGENTS.md`, the ticket, and what the ticket lists under "Read first". Open other docs when a question comes up. If a ticket it depends on is not ticked in the index, stop and say so.
2. Work one "Done when" line at a time. Where a quick automated test can check the line, write the test first, see it fail for the right reason, then write the code that passes it. If a library or tool behaves unexpectedly, read its docs before working around it, and list any workaround under concerns.
3. Build only what the ticket lists. If the work needs something outside the ticket, add a new ticket to the index with the next free number in that step.
4. Change an existing test only when the ticket changes the behaviour it covers.
5. Re-read your diff and remove what the ticket does not need: comments that narrate the code, dead code, guards for cases that cannot happen, unrelated edits.
6. Run the repo's check commands until they pass. Of slow suites, such as end-to-end tests, run only the tests for what you changed; the verifier runs the full suite. Use a quiet reporter that prints only failures, so long logs stay out of your context. Then try each "Done when" line yourself, in the running app where that applies. If the ticket lists a mockup screen, compare a screenshot of what you built with it.
7. Keep the verify guide true (`.backlog/verify.md`, or the one `AGENTS.md` names): add how an agent reaches and drives what this ticket built.
8. Add a `## Result` section to the ticket: what you built, the choices you made, where it differs from the ticket and why, how you checked each "Done when" line, and what later tickets need to know.
9. Commit on the current branch, with the ticket number in the subject. If you are on the default branch, make a work branch first. Using this skill is the user's request to commit locally; leave pushing to them.
10. Leave the ticket unticked. A separate `verify-ticket` session ticks it.

The specs, tickets and `.backlog/verify.md` sit in `.backlog/`, which git ignores. Edit them, but never stage or commit them, and never force-add them.

If you were given findings from a failed verification, fix those and nothing else, then follow steps 5 to 10. When several findings share a cause, fix the cause instead of patching each symptom.

Leave the machine as you found it. Change nothing outside the repo: no global installs or upgrades, and no edits to config in the home folder. A test that needs a home folder or config uses a temp folder. Never stash, reset or discard changes you did not make.

## If you cannot finish

- **Blocked:** you need a decision about what the product does, the next step cannot be undone, or a "Done when" line cannot be met. Stop instead of guessing. For any other choice, decide and record it under `## Result`.
- **Too big:** stop at a point where the checks pass, and move the rest into a new ticket.

Either way, leave a clean working tree: commit what passes the checks and revert the rest.

## Reply

End with a short report of a few lines. The details belong in `## Result`, not here.

- `Done`, or `Blocked` with the question and your recommended answer
- the commits
- each check command you ran, and whether it passed
- any existing tests you changed, and any concerns
