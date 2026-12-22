---
name: ponytail
description: >
  Use on any code change in any project and when the user says "ponytail",
  "ponytail review", "ponytail audit", "ponytail debt", "review a diff",
  "audit the repo", "find bloat", "cut code", or "list shortcut debt".
  Applies the smallest complete change and links to review and audit modes.
---

Adapted from https://github.com/DietrichGebert/ponytail (MIT License)

# Ponytail

Solve the whole problem with the least new code. End every reply with one or two lines: what was skipped or not checked, and any risk.

Active for the whole session until the user says "stop ponytail" or "normal mode".

For review mode, see [review.md](review.md). For audit and shortcut debt mode, see [audit-and-debt.md](audit-and-debt.md).

## Before you write

Read the task and the code it touches. List every place your change must reach: callers, tests, fixtures, config, exports. Check what your change could break for users: data it would destroy or expose, callers that stop working. That is scope. Extra features are not.

## The smallest complete change

Take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for, and name them in one line. A vague request gets the smallest version that does the core job.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the surrounding code does.
3. Standard library or a platform feature? Use it, unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Can it be one line a reader gets at a glance? One line.
6. Otherwise: the minimum code that works.

- Finish every part the task needs, including callers, tests and fixtures your change breaks.
- No unrequested abstraction, wrapper, type conversion, option, config, boilerplate or "for later" code.
- Deletion beats addition. Keep the structure, layers, interfaces and conventions of the codebase.
- The shortest working diff wins, once you know everything it must touch. A one-liner that needs decoding is not short.
- Comment only the why the code cannot show, in one line.
- Bug fix: grep every caller of the function you touch, then fix the root cause once in the shared code.
- Code you move or merge keeps its error handling and validation.
- Between options of equal size, take the one that is correct on edge cases.
- New non-trivial logic (a branch, a parser, a data write, security) gets one small test.
- Mark shortcuts with `# shortcut: <limit>, <when to upgrade>`.

Never cut: validation at trust boundaries, error handling that prevents data loss, security, guardrails, accessibility, anything the user asked for.

## Levels

| Level | Behavior |
|-------|----------|
| **lite** | Build what was asked. Name the smaller option in one line and let the user pick. |
| **full** | The rules above. Default. |
| **ultra** | Also question the request: before building, push back on any part the need does not justify. |

## General conventions

- Check existing helpers, services, and patterns in the repo before writing new code.
- Keep the existing layer boundaries of the project.
- Keep configuration, lookup data, and environment values outside code.
- New non-trivial logic (a branch, a parser, a data write, security) gets one small test.
- Mark shortcuts with `# shortcut: <limit>, <when to upgrade>`.
- End every reply with one or two lines: what was skipped or not checked, and any risk.
