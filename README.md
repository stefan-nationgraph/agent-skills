# Agent skills

Skills for coding agents that take a feature from idea to verified code:

- `write-spec`: turn an idea into an agreed spec through research and an interview.
- `mockup-flows`: build a throwaway, clickable mockup so the user can try the main flows and pick a design before any code.
- `spec-to-tickets`: break the spec into small tickets an agent can build one at a time.
- `run-backlog`: work through the tickets, with a fresh agent to build each one and another to verify it.
- `implement-ticket`: build one ticket, with tests, and commit it.
- `verify-ticket`: check, in a separate session, whether a ticket is really done.
- `audit-codebase`: find refactors worth doing and turn them into tickets.

## Setup

Link each skill folder into `~/.claude/skills/`.

The skills keep the architecture, specs, mockups, tickets and `verify.md` in `.backlog/` at the repo root, and never commit them. Add `.backlog/` to your global git ignore file, `~/.config/git/ignore`, so they stay out of every repo.

Tools that read only the repo's own ignore files, such as Prettier, still see `.backlog/`. Add it to their ignore file (for example `.prettierignore`) if their checks fail on it.
