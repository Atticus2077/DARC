# DARC Repository Rules

This file defines repository-level engineering and versioning rules. It does not replace rules inside darc-js, darc-protocol, or darc-docs.

## Stable branch

- `main` is the stable trunk and must remain releasable.
- Work on a short-lived branch and open a pull request before merging.
- Do not force-push or rewrite `main`.

## Versioning

- Repository releases use SemVer: `vMAJOR.MINOR.PATCH`.
- `VERSION` is the repository baseline for Release Please. Existing package versions in subprojects remain project-specific and are not overwritten by this repository-level policy.
- Commit messages follow Conventional Commits. A `fix:` normally increments PATCH, `feat:` increments MINOR, and `BREAKING CHANGE:` or a `!` scope increments MAJOR.
- Release Please owns `CHANGELOG.md`, release PRs, tags, and GitHub Releases. Do not hand-edit generated release entries or create a competing tag.

## Tests and release

- Run the relevant existing checks before opening a PR: darc-js tests/build, darc-protocol Hardhat tests/compile, and darc-docs build when those areas change.
- `.github/workflows/ReleaseAWSS3.yml` remains the existing AWS website deployment workflow. `.github/workflows/release-please.yml` only manages repository versions and releases; neither workflow replaces the other.
- Never put AWS credentials or other secrets in source, documentation, logs, or commits.

## Rollback

- Prefer a new revert commit or a PR reverting the offending commit.
- For a released version, compare against the `vMAJOR.MINOR.PATCH` tag and restore through a normal PR; never move or delete a published tag as a first response.
- Record the reason and the tested target in the rollback PR.

