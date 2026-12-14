---
name: mockup-flows
description: Build a throwaway, clickable mockup of an app's main screens and flows, so the user can try the design and pick between options before any real code is written. Use when planning anything with a UI, or when asked for a mockup, prototype, wireframe or layout options.
argument-hint: "[spec short name, or the flows to mock]"
---

Let the user try the product before it is built. A plan that sounds right on paper often feels too complex once you click through it, and a mockup shows that for the cost of an afternoon instead of a rebuild. The mockup is thrown away; what lasts is the screens and flows the user agreed to.

Save everything in `.backlog/specs/<short-name>/mockups/`. Git ignores `.backlog/`, so never commit it.

## 1. List the flows

Name the 3 to 5 main jobs a user comes to do, each as steps from start to done, such as "create a project and export the first post". Add the screens those steps pass through. Show the list to the user and agree it before you build. Leave out settings, errors and edge cases unless the user asks for them.

## 2. Build the mockup

- **Throwaway.** Fake data, no backend, state kept in memory. It must open in a browser with no build step or server, so the user can open it in one click.
- **Real enough to judge.** Use real-looking content and the words the app will use. For an existing app, copy its look: colours, fonts, spacing and main components. For a new app, use the UI kit the design plans for.
- **Clickable.** Every step in the agreed flows works. A control outside the flows says "not in the mockup".
- **Simple first.** Start with the fewest screens and controls that do the job. Add only what the user asks for.

## 3. Show options

For each layout or flow the user has not settled, build 2 or 3 versions they can switch between, such as tabs against stages or a list against a grid. Give each a one-line trade-off and your recommendation. Let the user pick by trying them, not by reading about them.

## 4. Walk the user through it

Open the mockup for the user and give them the jobs to try, one at a time. Then ask:

- What felt slow, confusing or more than you need?
- What did you expect to find and could not?
- What would you cut?

Point out what you noticed yourself: many clicks for a common job, two screens for one idea, options most users will never touch. Propose a simpler version for each.

## 5. Write the getting-started page

Write a short getting-started page for the main job against the mockup, the way the finished app's docs would. If it does not fit on one page, the product is too complex: find what to cut with the user.

## 6. Repeat until agreed

Change the mockup in rounds until the user is happy with every flow. Keep the options they rejected out of the final version.

## Save the result

- A screenshot of each agreed screen in `mockups/screens/<screen-name>.png`.
- `mockups/README.md`: the flows with their steps, the screens, what the user picked and why, what is fake, and the getting-started page.

The spec's "What it does" is written from this, and tickets point to these screens.

## Done when

- The user has tried each flow in the mockup and approved the screens.
