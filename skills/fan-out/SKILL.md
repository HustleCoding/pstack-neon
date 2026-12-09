---
name: fan-out
description: "Fan out N parallel Gemini 4 Neon subagent workers, drain them, and return one consolidated report. Use for /fan-out, 'fan out', parallel coverage, races, gauntlets, and exploration. (Renamed from upstream swarm to avoid colliding with Antigravity's built-in /swarm.)"
disable-model-invocation: true
---

# Fan out

Use this skill for isolated parallel workers that report privately back to the coordinator via `invoke_subagent`. If workers need a shared message board with peer `@mentions`, recommend Antigravity's built-in `/swarm` instead. If the orchestration itself involves many items, staged pipelines, or programmatic filtering in Python, consider `run_workflow` (after reading Antigravity's built-in `run-workflow` skill).

## Start

Call `update_steps` with one entry per phase before launching anything.

1. Frame
2. Fan out
3. Aggregate
4. Report

## Phase A: Frame

1. State the done predicate and the artifact or report the fan-out must return.
2. Choose the shape. Partition into slices, race N workers on identical briefs, or mix both. For a race or mixed shape, declare `first pass`, `rank all`, or `best-of` before spawning.
3. Keep `Model: "inherit"` on every worker so all parallel lanes run on the active session's **Gemini 4 Neon** model. Never pass raw model slugs to `invoke_subagent`.
4. Give each writer worker its own isolated workspace (`Workspace: "branch"` or `"share"`) or its own writable output path so concurrent edits never collide. Keep `Workspace: "inherit"` for read-only workers. When workers verify or measure commits, each brief names the exact SHAs. A measurement brief also names the method (sample count, what one sample is, order). The worker records both in its result.

## Phase B: Fan out

Spawn all N workers concurrently in one turn using `invoke_subagent` with:

- `TypeName: "poteto-agent"` when launched inside `/poteto-mode` and writing/verifying, `"research"` for pure read-only local offline inspection, or `"self"` otherwise.
- A distinct `Role` per worker (for example, `Slice Worker - api`, `Race Worker 1`).
- `Model: "inherit"`.
- `Workspace: "branch"` (or `"share"`) for writers; `Workspace: "inherit"` for readers.

When a worker must start from a non-default branch or commit, tell the worker to inspect or check out that exact ref inside its isolated branch workspace first.

Antigravity subagents run asynchronously in the background automatically. After calling `invoke_subagent` for all N workers, stop calling tools and wait for their completion messages instead of polling.

Every brief stands alone. Include the goal, scope, exact slice or race arm, how to verify, and what to report. Reports use `PASS`, `ISSUES`, or `BLOCKED` with evidence. A worker that can prove a defect reports `ISSUES` and lists every issue it can prove, not only the first.

If a worker drops out or fails, proceed with N-1 and note it.

## Phase C: Aggregate

Read the returned results. Drop a result that does not record the SHAs and method its brief names, and respawn a fresh worker once. After a second miss, record a gap. A gap does not count as a pass. For coverage, every required slice needs a result. For a race, apply the selection rule declared up front (`first pass`, `rank all`, or `best-of`). Do not paste raw worker dumps.

## Phase D: Report

Return one consolidated in-chat report with a result table, issue one-liners, gaps or dropouts, and the race rule when used.
