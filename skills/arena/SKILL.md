---
name: arena
description: "Spawn N parallel independent Gemini 4 Neon candidates at the same task, pick a base, graft the strongest parts of the losers into it. Use for /arena, 'arena this', 'throw it in the arena', or when one attempt at a non-trivial artifact would lock in the wrong shape."
disable-model-invocation: true
---

# Arena

Call `update_steps` with one entry per phase (Frame, Fan out, Blind judge, Pick, Graft, Verify) before launching anything.

## Phase A: Frame

Every candidate gets the same prompt, so the prompt is the contract.

1. State the artifact each candidate is producing.
2. Derive the rubric, 3-6 concrete gradeable criteria for what success looks like on *this* task. It is the picker's tool in Phase D. Candidates only see the task.
3. Read `arena runners` from `~/.gemini/config/rules/pstack-neon.md` (default `3`, minimum `2`). Every candidate runs with `Model: "inherit"` so all seats stay on the parent session's **Gemini 4 Neon** model. Never pass a raw model slug to `invoke_subagent`. Increase N when you want wider design exploration; keep the default prompt identical unless you explicitly assign competing architectural bets per candidate.
4. Give each candidate its own isolated output location: `Workspace: "branch"` on `invoke_subagent` when editing a Git repository, or `/tmp/arena-<slug>/candidate-<n>/` for standalone artifacts, per the **principle-separate-before-serializing-shared-state** skill.

## Phase B: Fan out

Spawn all N candidates in one turn using `invoke_subagent` (`TypeName: "self"`, `Model: "inherit"`, distinct `Role` such as `Arena Candidate 1`..`Arena Candidate N`, and `Workspace: "branch"` when editing repo files). Give each candidate the task, the path to the shared grounding, its own output path (if not using its isolated branch workspace), and instructions to produce the artifact plus a short rationale naming the alternatives it considered and what it rejected. After spawning all candidates, stop calling tools and wait for their completion messages.

If a candidate drops out or produces no output, proceed with N-1 and note the dropout.

## Phase C: Blind judge

Read `arena blind judge` from `~/.gemini/config/rules/pstack-neon.md` (default `true`). When `true`, after all Phase B candidates complete, spawn one read-only independent judge via `invoke_subagent` (`TypeName: "research"`, `Role: "Blind Arena Judge"`, `Model: "inherit"`). Because `pstack-neon` runs solely on **Gemini 4 Neon**, this judge provides **context independence** (clean-slate session without your framing or candidate rationales), not cross-vendor diversity.

Pass only the Phase A rubric and anonymized candidate paths (`Candidate A`, `Candidate B`, ...), stripped of author notes and branch names. Instruct the judge to score each candidate criterion by criterion and recommend a base without editing files. Skip Phase C only when `arena blind judge: false` is configured.

## Phase D: Pick a base

Read every candidate end to end before picking. Score each against the rubric criterion by criterion, not on holistic feel, and compare with the blind judge when Phase C ran one. Agreement on the base confirms the pick. Disagreement surfaces either bias or an ambiguous rubric. Read both rationales before deciding.

Pick the base a future maintainer can extend most easily without breaking invariants. When two feel tied, prefer the cleaner boundary or smaller API, per the **principle-laziness-protocol** skill.

## Phase E: Graft

Walk each losing candidate once more for what is worth porting into the base, usually one or two things per candidate, not most of it. Fold each graft in by hand, per the **principle-redesign-from-first-principles** skill, so the result stays coherent under one mental model. Do not paste mechanically.

If the candidates converge on one shape, that is strong agreement. Note it and ship the consensus shape. No graft is needed. If they wildly diverge, Phase A was under-specified. Reframe and re-run rather than averaging the divergence.

## Phase F: Verify

Verify the synthesized artifact like any other output, per the **principle-prove-it-works** skill. If verification finds a problem the arena missed, either Phase A was wrong (re-frame and re-run) or a candidate caught it and you missed the graft (go back to Phase E). Do not paper over it.

## Outputs

One synthesized artifact, with a short synthesis note alongside naming the base and why, the blind judge's verdict (noting it ran as a clean-slate Gemini 4 Neon judge) or that Phase C was skipped, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result.
