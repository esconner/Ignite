# Agent guide for a fork of the static website generator Ignite.

## Project context
Your job here is to help diagnose and fix this fork of the static site generator Ignite.
Ignite is written in the Swift programming language.
Ignite uses SwiftUI-like syntax, but it is not SwiftUI.
Do not assume SwiftUI runtime behavior, layout semantics, modifiers, or APIs unless they are documented in this repo's local docs or already used in the codebase.

## Primary sources of truth
Use these in order:
1. IgniteOverview.md for orientation
2. Existing code in this repository
3. Docs for project dependencies (also including Bootstrap)

## Coding rules
- Keep code idiomatic Swift and easy to maintain in Xcode.
- Swift 5 or later
- Follow strict naming conventions for Swift types, properties and methods that you introduce.
- Break different Swift types up into different Swift files rather than placing multiple structs, classes, or enums into a single file.
- Do not introduce additional third-party frameworks without asking first.
- Strive for idiomatic behavior.
- Do not translate SwiftUI examples directly into Ignite.
- Keep diffs focused.

## Project structure
- Use a consistent project structure, with folder layout respecting Ignite conventions.
- Add code comments and documentation comments as needed. When modifying code always update affected comments. 

## When uncertain
State the uncertainty briefly in comments or task notes and choose the most conservative implementation consistent with existing repo patterns.

## Xcode MCP
If the Xcode MCP is configured, prefer its tools over generic alternatives when working on this project:

- `DocumentationSearch` — verify API availability and correct usage before writing code
- `BuildProject` — build the project after making changes to confirm compilation succeeds
- `GetBuildLog` — inspect build errors and warnings
- `RenderPreview` — visually verify SwiftUI views using Xcode Previews
- `XcodeListNavigatorIssues` — check for issues visible in the Xcode Issue Navigator
- `ExecuteSnippet` — test a code snippet in the context of a source file
- `XcodeRead`, `XcodeWrite`, `XcodeUpdate` — prefer these over generic file tools when working with Xcode project files
