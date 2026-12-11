---
title: "The open minimatch security alert cannot be fixed by a normal update, because the VS Code language client requires the vulnerable major"
author: Astra-void
date: 2026-11-04
branch: main
cost: { minutes: 2, tokens: 28362 }
id: l-cb58d807
scope: repo
status: active
src: agent
touches:
  - CHANGELOG.md
  - pnpm-lock.yaml
---

## Decided
Dependabot alert #86 (minimatch < 11.0.1, medium, glob-pattern DoS) was left open through the 0.15.0 release, not treated as a blocker. minimatch 10.x reaches the lockfile only through `vscode-languageclient` 10.1.0 and `@vscode/vsce` 4.1.0, both of which declare `^10`, and the first patched version is 11.0.1. So Dependabot's own update job for it fails every time, and that failure is not caused by whatever commit it ran on. In the extension the patterns come from the extension's own document selectors and file watchers, not from untrusted input.

## Tried and ruled out
Waiting for Dependabot to open a PR: it cannot, since no in-range version is patched.

## Watch out
A pnpm override forcing minimatch 11 under the language client would cross a major version inside a dependency that bundles into the VSIX. Try it only with the extension exercised in a real VS Code, or wait for a `vscode-languageclient` release that allows minimatch 11.

In the code:
- pnpm-lock.yaml: `minimatch@10.2.5` / `10.2.6` under `vscode-languageclient@10.1.0` and `@vscode/vsce@4.1.0`
- check with: gh api "repos/astra-void/vela-rbxts/dependabot/alerts?state=open"
