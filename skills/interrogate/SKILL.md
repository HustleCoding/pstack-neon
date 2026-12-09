---
name: interrogate
description: "Use for \"interrogate\", \"adversarial review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". Independent Gemini 4 Neon adversaries try to break a change or design, and only findings proven by a run survive."
disable-model-invocation: true
---

# Interrogate

Independent **Gemini 4 Neon** adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Do not apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. State the intent with the **in-your-own-words** skill, from the user's message, the commits, and the PR description. Ask the user when the intent is unclear.

## Fan out

Follow Phase A steps 3 and 4 and Phase B of the **arena** skill, with four changes:

1. Read `interrogate reviewers` from `~/.gemini/config/rules/pstack-neon.md` (default `3`) in place of `arena runners`. All adversaries inherit the parent session's **Gemini 4 Neon** model (`Model: "inherit"`). Because they share one model family, assign each adversary a distinct clean-slate context (and optionally a distinct failure angle such as edge inputs, concurrency/state, or boundary contracts) so they do not duplicate the same probe.
2. Copy the scope's uncommitted changes (for example via a patch file) into each isolated `Workspace: "branch"` worktree if uncommitted edits are in scope.
3. Spawn each adversary via `invoke_subagent` with `TypeName: "self"`, `Model: "inherit"`, and a distinct `Role` (for example `Adversary 1`).
4. In place of the arena task and rationale, give each adversary the scope, the intent, and this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

## Verify

Verify each finding per arena Phase F by rerunning its command against the workspace. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause.

Skip arena Phases C, D, and E. Adversaries find different failures, so the verdict keeps every verified finding, not one adversary's list.

## Output

- **Intent**: the restatement.
- **Findings**: for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say "no verified findings" when none survive.
- **Dropped**: for each adversary, the count of dropped findings and why.
- **Coverage note**: state how many clean-slate Gemini 4 Neon adversaries completed (context-independent, single-model).
