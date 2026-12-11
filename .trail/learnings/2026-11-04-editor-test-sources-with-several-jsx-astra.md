---
title: "Editor test sources with several JSX lines need semicolons, or the editor silently drops to its lexical fallback"
author: Astra-void
date: 2026-11-04
branch: main
cost: { minutes: 42, tokens: 337866 }
id: l-00788e6c
scope: repo
status: active
src: agent
touches:
  - ".changeset/vscode-commands.md"
  - packages/vscode-extension/README.md
  - packages/vscode-extension/package.json
  - packages/vscode-extension/src/extension.ts
  - ".changeset/vela-sort-cli.md"
  - README.md
  - packages/rbxtsc-host/src/index.ts
  - packages/rbxtsc-host/src/sort.ts
  - packages/rbxtsc-host/src/transform.ts
  - packages/vela-rbxts/src/cli/index.ts
---

## Decided
Editor tests that put more than one JSX element in a source string end each line with `;`. Without it, `<frame />\n<textlabel />` does not parse as two statements (the second `<` reads as a comparison or type assertion), so the collector falls back to the lexical `className=` scan. That scan knows nothing about consts or classFunctions, so const and helper cases return no diagnostics and the failure looks like a collector bug.

## Tried and ruled out
Debugging the const-merge logic first: the merge was fine. A one-element source gave the expected diagnostics, and the empty result only appeared once a second element was added without a semicolon.

## Watch out
Any editor feature that depends on the parsed AST (const resolution, classFunctions, element tags, declared props) is missing in the lexical fallback. An unexpectedly empty result from a multi-line test source is a parse failure first.

In the code:
- packages/compiler/src/editor/mod.rs: `collect_class_name_contexts` returns `lexical_class_name_contexts` when `parse_file_as_module` fails
- packages/compiler/test/editor.test.ts: the const and classFunctions tests
