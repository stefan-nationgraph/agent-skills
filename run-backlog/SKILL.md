---
name: run-backlog
description: Work through a ticket backlog one ticket at a time, with a fresh agent session to build each ticket and another to verify it.
disable-model-invocation: true
argument-hint: "[number of tickets, or step N]"
---

You run the loop. Workers write, debug and check the code; you only pick tickets, start workers and read their reports. This keeps your context small enough to run a long backlog.

All state lives in the ticket index, the tickets and git. A new session can pick up where this one stopped by running this skill again.

Git ignores the backlog (`.backlog/`), so it exists only in this checkout. Run every worker in this same checkout, never in a separate worktree or clone, where the tickets would be missing.

## Before you start

- Find the ticket index: `.backlog/tickets/README.md`, unless the repo's `AGENTS.md` names another place.
- Make sure the working tree is clean and you are on a work branch. If you are on the default branch, make one.
- Running this skill is the user's request to commit each ticket locally. Leave pushing to them.

## The loop

1. **Pick** the lowest-numbered unticked ticket whose dependencies are all ticked. Skip tickets waiting on an answer.
2. **Build.** Note the current commit. Start a fresh agent session and wait for it. Its brief: use the `implement-ticket` skill on the ticket, with the repo path and the ticket path. Add any answer the user gave to its earlier question. Point to the ticket instead of retelling it.
3. **Verify.** Start another fresh agent session. Its brief: use the `verify-ticket` skill on the ticket, with the commit range from the commit you noted to the current one. Leave the implementer's report out, so the verifier judges for itself.
4. **Pass:** the ticket is ticked and its `## Verified` section names the commit and what the verifier saw for each "Done when" line. Go to the next ticket without checking in. A pass without that evidence does not count: verify again.
5. **Fail:** start a fresh `implement-ticket` session with the verifier's findings, word for word, then verify again. After two failed fixes, treat the ticket as blocked.
6. **Blocked:** write the question into the ticket under `## Blocked`, and tell the user the question and the worker's recommended answer straight away. Carry on with another ready ticket. If none is ready, wait for the answer.

An implement worker must leave a commit and a clean working tree. If it did not, that attempt failed: send a fresh worker to finish the ticket. A verify worker changes only the ignored ticket files, so it leaves no commit.

## Stop when

- the limit is reached: a number is a ticket count, and `step N` is a step. The default is the end of the current step.
- no ticket is ready
- the user stops you

## Reply

- tickets finished, each with its commit range, so the user can read the code before it merges
- "Done when" lines a verifier left for the user to check
- tickets blocked, each with its question
- mistakes that came up more than once, each with a permanent fix to consider. Prefer a check the tools enforce (a lint rule, a type, a test) over a line in `AGENTS.md`.
- when a step is finished, a suggestion to run `audit-codebase` in a fresh session before the next step
