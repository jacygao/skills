# Working in this repository

Gloss is a Chrome extension. A reader highlights a word on any page and gets a
card explaining the meaning it has there, chosen from the dictionary's senses,
with a button that plays the word's pronunciation.

## Specs

`docs/specs/gloss-spec.md` is the specification. This checkout holds only the
sections the current work touches; the omitted sections exist, and
cross-references to them are correct.

## Checks

```bash
npm test
```

## Issues

Each issue carries one kind label, `bug` or `task`, and one priority label,
`P0`, `P1` or `P2`.

**Use the `writing-issues` skill before writing an issue.** Every time,
without being asked.

GitHub is not reachable from this environment, so do not run `gh`. Write the
issue to `issues/new.md` instead: the title on the first line as `# <title>`,
then a line `Labels: <label>, <label>, ...`, a blank line, and the body exactly
as it would be passed to `gh issue create --body`.
