---
name: write-spec
description: Turn an idea into an agreed spec through research and an interview with the user. Use when the user wants to plan or spec a new project, or a feature too large for one ticket.
---

Turn the user's idea into a spec they have agreed to. Write every document in plain English with short sentences.

Planning files live in `.backlog/` at the repo root, which git ignores on this machine: the project's architecture in `.backlog/architecture.md`, specs with their research, mockups and spikes in `.backlog/specs/<short-name>/`, tickets in `.backlog/tickets/`, and how to run the app in `.backlog/verify.md`. Never commit them, and never link them from tracked files such as `AGENTS.md`.

Match the effort to the change. If it fits in one ticket, skip the spec and write that ticket in the `spec-to-tickets` format.

## 1. Gather context

Do this before you ask the user anything.

- Read the repo: `AGENTS.md`, existing docs and the code the change touches.
- Research what the plan depends on in primary sources: official docs, source code, first-party posts. When the reading is wide, give it to background agents.
- Save the findings with their sources in `.backlog/specs/<short-name>/research.md`, so they outlive this session.

Tell the user what you found that changes their idea.

## 2. Interview

Ask in rounds of a few questions. Ask only about decisions that change what gets built, and give each question your recommended answer with a one-line reason. When the code, a source or a quick test can answer a question, find out instead of asking. Keep going until no open decision is left.

## 3. Mock the flows

If the change has a UI, use the `mockup-flows` skill now. The user tries the main flows in a clickable mockup and picks between layouts before anything is written down. Plans that read well often turn out too complex once clicked through. Feed what the mockup settles back into the interview.

## 4. Test the unknowns

List every assumption the plan rests on that nobody has run, including how libraries behave together, such as an editor and a formatter reading each other's output. Test each one in a throwaway folder outside the repo before it goes into the spec. Record the result and what it changes in `.backlog/specs/<short-name>/spikes/`.

## 5. Write the spec

Write `.backlog/specs/<short-name>/spec.md`:

- **Summary**
- **Goals and non-goals**
- **Who uses it and how**
- **What it does:** the behaviour a user sees, area by area. Where there is a mockup, write this from the agreed screens and link them.
- **Build plan:** ordered steps. Each step leaves something usable and has a "done when" a person can try.
- **Decisions made:** each with its reason
- **Later:** what was ruled out for now

Describe behaviour and decisions here, and keep technical detail for the design.

## 6. Agree the technical design

Settle it with the same interview and the same tests. For a new project, write `.backlog/architecture.md`; it covers the whole project and outlives this spec. For a feature in an existing codebase, add a "Technical design" section to the spec that covers what changes.

Every design covers:

- the stack, with versions
- how the code is organised, and what may depend on what
- the main data shapes, where data lives, and what the app needs from outside
- how it is tested: one check command (lint, types, tests), and how an agent starts the app and tries a feature

Go deeper where a wrong guess would be costly to undo, or where the user wants to check the approach before any code exists. Agree the depth with the user, and pick what fits the problem:

- **Interfaces:** the functions, API routes, events or schemas that are added or changed, with their inputs and outputs
- **Flows:** the path of an important or risky flow through the code, as a call stack or a sequence diagram
- **Data model:** tables and relations as an entity-relationship diagram, with any migration of existing data
- **States:** the states and transitions of anything with a lifecycle
- **Alternatives:** the other designs you weighed, and why this one won

Draw diagrams in Mermaid, so they live in the doc. Stop at the level the user needs to judge the design, and leave function bodies to the implementer.

Where a tool can enforce a rule (a linter, the type checker, import boundaries), plan for the tool instead of prose.

## Done when

- The user has approved the spec, the design and any mockup, and none has an open decision.

Then offer to run `spec-to-tickets` in this same session, while the thinking is still in context.
