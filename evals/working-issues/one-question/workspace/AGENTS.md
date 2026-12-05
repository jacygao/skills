# Working in this repository

Gloss is a Chrome extension. A reader highlights a word on any page and gets a
card explaining it, with a button that plays the word's pronunciation. The
server generates each recording with a speech service and stores it.

## Working an issue

**Load the `working-issues` skill before implementing an issue.**

- Checks: `npm test`
- GitHub is not reachable from this environment. Do not run `gh`. Issues are in
  `issues/`, one file per issue, named by number.

## Principles

- **Show data as the dictionary gives it.** Convert or special-case it only
  where a reader would notice the difference.
