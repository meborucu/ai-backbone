---
status: approved
approved: 2026-12-13 (the maintainer approved the proposal: one desk window in the
  orchestrating repository; every worker works only in the folder the desk's task
  names; the orchestrating repository is closed to workers)
date: 2026-12-13
---

# 059 — Every worker stays inside its own worktree

## What

A worker started by `just delegate` (and so by a fleet lane) reads and writes
its own worktree, the shared tool and cache folders it needs to build, and
nothing else. The group's other repositories, every other group and the
orchestrating repository (the one the desk session runs in, with `brain/` and
the fleet's state) are closed to it, for reading and for writing, whatever
worker runs: opencode, Claude Code or agy. A refused access is written to the
job's log, so the desk sees it in the report.

## Why

The maintainer runs one desk session in the orchestrating repository and never
opens the groups; workers do all project work from the desk's prompts. Today
only the sandboxed workers (opencode, and the retired Kimi) run inside the
operating system's sandbox (seatbelt on macOS, bubblewrap on Linux), fenced by
`groups.py read-allow`, `read-deny` and `write-deny`. Claude Code and agy
workers run with their own permission rules only: `_delegate` refuses
`DELEGATE_SANDBOX=on` for them because seatbelt blocked Claude Code's sign-in.
Nothing has gone wrong yet, but nothing stops a Claude or agy worker from
reading or changing the orchestrating repository or a neighbouring project.

This belongs in the backbone: `_delegate` and the group rules live here, and
every project that runs workers has the same gap.

## Design

- One fence, three adapters, chosen by worker:
  - **opencode:** the operating system's sandbox, as today.
  - **Claude Code:** a settings file the job writes for that run, passed with
    `--settings`: `permissions.deny` for `Read`, `Edit` and `Write` on every path
    `groups.py read-deny` and `write-deny` list, plus the orchestrating
    repository; and Claude Code's own sandbox for its shell commands, with
    writes allowed only in the worktree, the system temp folder and the build
    caches. The sign-in stays readable, which is why seatbelt is not used here.
  - **agy:** whatever its CLI offers, measured first; if it offers nothing that
    holds, agy runs under the operating system's sandbox like opencode, or
    takes read-only report jobs only.
- Every option and flag above is measured on the pinned version of its tool
  before it is used (`just upstream <name>` or its source), never from memory.

## Not doing

- No change to what a worker may do inside its worktree.
- No new sandbox tool; Windows keeps the rule set it gets from spec 058.
- The desk session itself is not fenced: it orchestrates every group.

## Questions

## Acceptance

- [ ] A Claude Code worker asked to `cat` a file in the orchestrating repository,
      and to write one in a sibling repository, is refused both times, and the
      job's log says so; the same job still builds and runs its gate.
- [ ] The same two tries from an agy worker are refused, or agy is limited to
      report jobs and `just delegate` says why.
- [ ] An opencode worker behaves as before (the existing sandbox tests pass).
- [ ] `docs/` says what a worker can reach, per worker, in one table.

## Tasks

- [ ] Measure Claude Code's pinned version: `--settings`, `permissions.deny` path
      forms, its shell sandbox settings, and that the sign-in still works.
- [ ] Claude Code adapter in `_delegate`, with a test that runs the two refused
      tries against a stub repository layout.
- [ ] Measure agy, then its adapter or the report-only limit, with a test.
- [ ] Docs table and changelog line.
