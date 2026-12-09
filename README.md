<p align="center">
  <img src="assets/logo.png" alt="pstack Neon logo" width="128" height="128" />
</p>

# pstack Neon

An open-source, **Google Antigravity**-only port of Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack) (`v0.15.51`, commit `1d1b72ad`), adapted to run exclusively on **Gemini 4 Neon**.

> If you want to go fast, go deep first. Write less, higher-quality code with disciplined playbooks, explicit principles, isolated subagents, and verifiable proof.

## How Gemini 4 Neon pinning works in Antigravity

Antigravity selects exact models at the **session level**, not inside plugin agent files. Both agent YAML frontmatter (`model:`) and `invoke_subagent` only accept model tiers (`inherit`, `flash_lite`, `flash`, `pro`) — passing a raw model slug such as `claude-opus-5-5-xhigh-fast` or `gemini-4-neon-xhigh` causes Antigravity's plugin loader to reject the agent.

To keep every workflow turn and subagent on **Gemini 4 Neon**:

1. Every bundled agent (`poteto-agent`, `comment-sicko`) declares `model: inherit`.
2. Every skill and playbook instructs `invoke_subagent` to use `Model: "inherit"`.
3. You pick **Gemini 4 Neon** on the session itself:
   - **Antigravity App / IDE**: choose **Gemini 4 Neon** in the model selector (`Extra` for `xhigh` reasoning, or `High` / `Medium` / `Low` as needed).
   - **Antigravity CLI**:
     ```bash
     agy --model gemini-4-neon-xhigh
     ```
     Optional shell alias:
     ```bash
     alias agy-neon='agy --model gemini-4-neon-xhigh'
     ```

Because this port uses a single model family, `/arena` candidates, the `/arena` blind judge, `/interrogate` adversaries, and `/show-me-your-work` trail reviewers run as **fresh, clean-slate Gemini 4 Neon subagents**. That gives you **context independence** (isolated sessions without shared history), not cross-vendor diversity.

## Install

Clone the repo and install the plugin with the Antigravity CLI:

```bash
git clone https://github.com/HustleCoding/pstack-neon.git
agy plugin install ./pstack-neon
agy plugin list
```

Alternatively, copy the folder directly into:
- Global (all workspaces): `~/.gemini/config/plugins/pstack-neon/`
- Workspace-scoped (checked into a repo): `.agents/plugins/pstack-neon/`

## Quick start

1. Start an Antigravity session on **Gemini 4 Neon** (`Extra` / `xhigh` recommended).
2. Run `/setup-pstack` to write `~/.gemini/config/rules/pstack-neon.md` with your default Neon effort reminder, parallel panel size (`arena` / `interrogate`), and blind-judge preference.
3. Run `/poteto-mode` with a concrete goal and a falsifiable check:
   ```text
   /poteto-mode repro why webhook retries double-charge on timeout, fix the root cause, and prove it with a failing-then-passing test.
   ```
4. Run `/poteto-help` anytime to route to the right skill or playbook.

Only `/setup-pstack` auto-triggers from natural language. All other skills set `disable-model-invocation: true` so they stay inert until you invoke `/<skill-name>` or `/poteto-mode` routes to them.

## What changed from upstream `cursor/plugins/pstack`

- **Antigravity-native manifest**: replaced the multi-tool/Cursor manifests (`.cursor-plugin/plugin.json`) with a root [`plugin.json`](plugin.json) validated against `https://antigravity.google/schemas/v1/plugin.json` using `agy plugin validate --strict`.
- **Single-model Neon subagents**: rewrote [`agents/poteto-agent.md`](agents/poteto-agent.md) and [`agents/comment-sicko.md`](agents/comment-sicko.md) with `model: inherit`, `subagent: true`, `mainAgent: false`, explicit Antigravity built-in `tools` allowlists, and `.agents/plugins/` + `~/.gemini/config/plugins/` lookup paths. Removed non-Neon model ladders and vendor-routing rules.
- **Native tool & path mapping**:
  | Upstream (Cursor) | `pstack-neon` (Antigravity) |
  | --- | --- |
  | `Task` (`run_in_background: true`) | `invoke_subagent` (async by default) |
  | `subagent_type: generalPurpose` | `TypeName: "self"` (or `"poteto-agent"` inside playbooks) |
  | `readonly: true` | `TypeName: "research"` |
  | `environment: "cloud"` | `Workspace: "branch"` (or `"share"`) |
  | `AskQuestion` | `ask_question` |
  | Todolist tool | `update_steps` |
  | `/loop` | `/goal`, `/schedule`, or the `schedule` tool |
  | `create-skill` | Built-in `agy-customizations` skill |
  | `~/.cursor/rules/pstack-models.mdc` | `~/.gemini/config/rules/pstack-neon.md` (`trigger: always_on`) |
  | `.cursor/skills/` / `~/.cursor/skills/` | `.agents/skills/` / `~/.gemini/config/skills/` |
  | `~/.cursor/projects/<slug>/agent-transcripts/` | Built-in `conversations` skill + `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` |
- **Avoided built-in `/swarm` collision**: renamed upstream `skills/swarm` to [`skills/fan-out`](skills/fan-out/SKILL.md) so Antigravity's native `/swarm` remains unshadowed.
- **Removed non-Antigravity extras**: dropped `automations/benny/`, `docs/harness/claude-code.md`, `skills/make-bot-ui/` (Grok Bot webhook UI), and `cursor-team-kit` tool calls (`/deslop`, `control-cli`, `control-ui`). Generalized `references/bugbot-triage.md` to [`skills/poteto-mode/references/review-bot-triage.md`](skills/poteto-mode/references/review-bot-triage.md).
- **Updated scripts**: updated [`skills/poteto-mode/scripts/worktree-audit.sh`](skills/poteto-mode/scripts/worktree-audit.sh) to scan Antigravity `transcript.jsonl` files (override root with `ANTIGRAVITY_BRAIN_DIR`). Kept `skills/poteto-mode/scripts/watch-pr/` (including its GitHub thread matcher for repos that happen to run Bugbot checks on GitHub), `skills/show-me-your-work/scripts/log.sh`, and `skills/statechart/scripts/`.
- **Lean docs**: omitted the bundled copy of upstream's 10-chapter guide; read the conceptual chapters upstream at [cursor/plugins/pstack/docs/guide](https://github.com/cursor/plugins/tree/main/pstack/docs/guide) while following this repository's files for Antigravity tooling and paths.

## Contents

- **2 subagents**: `poteto-agent`, `comment-sicko`
- **59 skills**:
  - **Core & setup**: `poteto-mode` (with 22 playbooks under `skills/poteto-mode/playbooks/`), `poteto-help`, `setup-pstack`, `figure-it-out`, `show-me-your-work`, `automate-me`, `reflect`, `correct`
  - **Understand & plan**: `in-your-own-words`, `sharpen`, `reframe`, `how`, `why`, `teach`, `recall`, `ketchup`, `ketchup-video`, `blast-radius`, `architect`
  - **Parallel & adversarial**: `arena`, `fan-out`, `interrogate`
  - **Build, clean & write**: `tdd`, `typescript-best-practices`, `no-comments`, `unslop`, `no-prose`, `technical-writing`, `bro`
  - **Verification & formal methods**: `create-verification-skill`, `maintain-verification-skill`, `create-formal-verification-skill`, `maintain-formal-verification-skill`, `statechart`, `benchmark-checklist`
  - **24 principles**: `principle-*` single-rule skills loaded on demand by `/poteto-mode`

## Validate and test

```bash
# Validate the Antigravity plugin manifest, agents, and all 59 skills
agy plugin validate --strict .

# Run bundled watch-pr checks (requires Bun)
(cd skills/poteto-mode/scripts && bun install --frozen-lockfile && bun test watch-pr && bun run typecheck)

# Run bundled statechart tests (requires Node.js + dev dependencies)
(cd skills/statechart/scripts && npm install && npm test)

# Check worktree audit script syntax
bash -n skills/poteto-mode/scripts/worktree-audit.sh
```

## Attribution & License

Derived from [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) (`v0.15.51`, `1d1b72adc74c5cfef7a5fbcf8efffb6987f925ce`) by Lauren Tan. Licensed under the [MIT License](LICENSE).
