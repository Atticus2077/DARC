# Contributing

## Before changing code

- Confirm the current `main` commit and read `AGENTS.md`.
- Use a short-lived branch and keep unrelated changes out of the PR.
- Preserve the independent package boundaries under `darc-js`, `darc-protocol`, and `darc-docs`.

## Commit messages

Use Conventional Commits:

```text
<type>(optional-scope): short imperative summary
```

Common types are `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `build`, `ci`, `chore`, and `revert`. Use `!` or a `BREAKING CHANGE:` footer for incompatible changes.

## Tests

Run checks proportional to the changed area:

- `darc-js`: existing test and build scripts.
- `darc-protocol`: existing Hardhat test and compile scripts.
- `darc-docs`: `npm run build`.

## Release

- Keep `VERSION` as a plain `MAJOR.MINOR.PATCH` value without a leading `v`.
- Merge the Release Please PR only after relevant tests pass. Release Please then creates the matching `vMAJOR.MINOR.PATCH` tag, GitHub Release, and changelog entry.
- Do not manually publish a second tag or release for the same version.

## Rollback

Use a new revert PR or restore from a known-good version tag. Do not force-push `main`, delete tags, or erase changelog history.

