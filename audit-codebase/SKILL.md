---
name: audit-codebase
description: Review a codebase for ways to make it simpler and easier to maintain, and turn the best ones into tickets. Use when asked to audit the codebase, review overall code quality, or find refactors worth doing.
argument-hint: "[area or commit range; default is the whole codebase]"
---

Find the changes that would most improve this codebase without changing what it does, and turn the ones the user picks into tickets. Run this in a fresh session, so you read the code as a newcomer would.

Agents copy the patterns they find. A poor pattern left in place gets repeated in every later ticket, so finding it early is worth more than polishing code that already works.

## Aim high

Agents make large refactors cheap. A restructuring that would take a person weeks is now a few tickets, so propose the change that removes a whole layer, not the one that tidies it. For each area, set a target that sounds too big, such as halving the code or making a kind of bug impossible, and see how close the real code lets you get. Check every idea against the code before you report it.

## What to look for

Read `.backlog/architecture.md` (or the technical design linked from `.backlog/tickets/README.md`) and `AGENTS.md` first, then the code.

- **One thing done several ways:** two patterns for the same job, near-duplicate helpers, copied logic. Name the one to keep.
- **Code that could disappear:** dead code, unused dependencies, wrappers that only pass through, flags and modes nobody uses, guards for cases that cannot happen.
- **Special cases:** branches bolted onto shared code for one feature. Look for a simpler model that makes them unnecessary.
- **Wrong place:** logic outside the layer or module that owns it, and anything that breaks the design's dependency rules.
- **Loose contracts:** `any`, casts, optional fields and silent fallbacks that hide the real shape of the data.
- **Files and functions too large to read in one go.**
- **Weak tests:** tests that would still pass with the feature broken, or that pin how the code is written instead of what it does.
- **Bugs that could come back:** fixes in the git history with no test that would catch the bug again.
- **Unwritten rules:** things the code assumes but never checks. Propose a type, an assertion or a property test that enforces each one.
- **Drift:** docs, `.backlog/verify.md` and the technical design that no longer match the code.

For each pattern that keeps coming back, propose a check that stops it: a lint rule, a type or a boundary rule.

## Report

Give the user up to ten findings, biggest payoff first. Leave out naming and style. For each finding:

- what is wrong, with the files that show it
- the change, and what it removes: files, lines, concepts or a class of bug
- the risk, and how to prove behaviour is unchanged. Where tests are thin, the first step is tests that pin current behaviour.

Change no code in this session. Ask the user which findings to act on, then write those as tickets in the `spec-to-tickets` format and add them to the index. Each ticket's "Done when" includes that the checks pass, behaviour is unchanged, and what was removed.
