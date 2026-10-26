# Agent guidance

## What APS is

APS (Adaptive Problem Solving) is a framework for systems that solve
problems and improve how they solve them using evidence from real outcomes.
Artifacts, validation, learning, and adaptation support that purpose rather
than replace it. The live framework text is `reference/aps-framework/` in the
maintainer's memory repository **flooper-brain** (`~/dev_personal/flooper-brain-mirror`,
GitHub `flooper68/flooper-brain-mirror`): start with `README.md`, then
`VOCABULARY.md`; `SCHEMA.md`, `VISUALIZATION.md` and `CHANGELOG.md` complete
it. `context/aps.md` there says where the framework and its operations stand.

## Where the operations history is

Chaos House, later Metis, was the maintainer's self-hosted orchestrator that
ran APS systems, including the operations project `aps-framework-operations`
(key `APS`). It was shut down on 22 October 2026 and its data recovered into
flooper-brain: the APS tasks, sessions, records and timeline are under
`archive/metis/aps-framework-operations/`, read-only. There is no MCP server
any more; the files are the state.

## How to work here

- **Follow the flooper-brain contract.** Before working, read its `README.md`,
  `me.md` and `context/aps.md`; after the work, append one paragraph to its
  `journal/` and a dated line to `decisions.md` when a decision was taken.
- **Edit the framework in flooper-brain**, under `reference/aps-framework/`,
  and note the change in `CHANGELOG.md` there. Never edit the copies in this
  repository.
- **Ask in plain text.** Never call `AskUserQuestion` or any equivalent
  structured multiple-choice prompt. When a routine call can be made with a
  stated assumption, make it and say so.
- **No agent attribution in git in this repository.** Commits, PR titles and
  PR bodies carry no `Co-Authored-By`, "Generated with", or other agent notes.

## This repository

- `project-export/` was machine-written by the Chaos House repository backup,
  which pushed snapshots to `main`. It is frozen at its last push (1 September
  2026) and no longer updated. Do not hand-edit it.
- `framework/` and `operations/` are the pre-migration repository capsule,
  kept as history and stale. Do not extend or edit them.
- Branch `chaos-house-backup` preserves the pre-migration `main`
  (`43b9f69`, 2026-08-07) and is frozen.
