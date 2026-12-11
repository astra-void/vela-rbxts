---
title: "Dependabot cannot open security update PRs in this repo, so a transitive advisory is cleared by hand with a floor inside the major"
author: Astra-void
date: 2026-12-11
branch: chore/maintenance
cost: { minutes: 9, tokens: 132314 }
id: l-07287ccb
scope: repo
status: active
src: agent
touches:
  - pnpm-lock.yaml
  - pnpm-workspace.yaml
---

## Decided

A Dependabot alert on a transitive npm dependency is fixed by hand: add a floor to the workspace overrides, kept inside the major the dependent declares, then refresh only the lockfile. Done this way for cross-spawn (alert 87, December 2026), which reaches the tree only through the changesets CLI.

## Tried and ruled out

Waiting for Dependabot to open the pull request. Its "Dependabot Updates" run fails with an unspecified updater error every time (minimatch on 2026-11-04, cross-spawn on 2026-12-10), even when a patched release sits inside the declared range. The cause was not found; the log only says the updater hit one error with no conflicting dependencies.

## Watch out

- The alert closes only once the lockfile change is on the default branch.
- Check that the new floor does not cross a major: the latest cross-spawn was 8.x while the dependent declares 7.x, so the floor is a caret range, not a bare `>=`.
- Rust crates get no alerts at all: both Cargo.lock files are gitignored, so run `cargo audit` inside each crate directory by hand.
- The earlier minimatch alert (86) has since been withdrawn by GitHub.

In the code:

- `pnpm-workspace.yaml`, `overrides:` block, entry `cross-spawn: "^7.1.1"`
- `pnpm install --lockfile-only` rewrites `pnpm-lock.yaml` without needing node_modules
- `pnpm why <pkg> -r` shows which dependent pins the range
- `gh api repos/{owner}/{repo}/dependabot/alerts` lists open alerts; `gh run view <id> --log-failed` shows the failed updater run
