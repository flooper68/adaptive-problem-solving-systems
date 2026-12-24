# Agent guidance

## What APS is

APS (Adaptive Problem Solving) is a framework for systems that solve
problems and improve how they solve them using evidence from real outcomes.
Artifacts, validation, learning, and adaptation support that purpose rather
than replace it. The live framework text is in the maintainer's wiki, **Brain**
(MCP server `https://brain.flooper.me/mcp`), project `aps`, under `reference/`:
start with `readme.md`, then `vocabulary.md`; `schema.md`, `visualization.md` and
`changelog.md` complete it.

## Where the operations history is

Chaos House, later Metis, was the maintainer's self-hosted orchestrator that
ran APS systems, including the operations project `aps-framework-operations`
(key `APS`). It was shut down on 22 October 2026. The recovered APS
tasks, sessions, records and timeline are in the same Brain project under
`archive/metis/`, for reference only.

## How to work here

- **Follow Brain's working agreement.** Before working, call `docs` and
  `get_manifest` and read the `aps` front page; after the work, append one
  paragraph to its journal. If the Brain tools are missing, say so and ask.
- **Publish Brain pages directly.** Leave a draft only when the owner asks for
  one. Read the current revision first and save with its revision ID. Publishing
  there makes nothing public; a public link still needs the owner's yes.
- **Edit the framework in Brain**, under `reference/`, and note the change in
  `changelog.md` there. Never edit the copies in this repository.
- **Ask in plain text.** Never call `AskUserQuestion` or any equivalent
  structured multiple-choice prompt. When a routine call can be made with a
  stated assumption, make it and say so.
- **Titles** of pull requests, and of commits that go directly to `main`:
  `type(scope): outcome`, in lower case, at most 72 characters. Types: `feat`,
  `fix`, `docs`, `refactor`, `test`, `chore`, `ci`. Merge by squash.
- **Never credit an AI agent** as author or co-author: no `Co-Authored-By` lines
  and no "Generated with" lines in commits, pull requests or files. The person
  who asked for the work is the author.
- **Commit, push, open and merge a pull request only on the owner's yes.** A
  request that names the action is that yes.
- **This repository is public.** No private names, addresses, tokens or real
  data in files, commits or pull requests.

## This repository

- `project-export/` was machine-written by the Chaos House repository backup,
  which pushed snapshots to `main`. It is frozen at its last push (1 September
  2026) and no longer updated. Do not hand-edit it.
- `framework/` and `operations/` are the pre-migration repository capsule,
  kept as history and stale. Do not extend or edit them.
- Branch `chaos-house-backup` preserves the pre-migration `main`
  (`43b9f69`, 2026-08-07) and is frozen.
