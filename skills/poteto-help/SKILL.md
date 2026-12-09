---
name: poteto-help
description: Guides users through pstack-neon setup, /poteto-mode, and picking the skill, playbook, or principle for a task in Antigravity on Gemini 4 Neon. Type /poteto-help with a question.
disable-model-invocation: true
---

# Poteto help

Answer the user's question about `pstack-neon`, hand them a prompt they can send, and link the file the answer came from. For a help question, don't start the work. The user asked how, and a `poteto-mode` run spawns real subagents and tokens, so let them send the prompt.

A message that asks for work, such as "use pstack to fix this bug", is not a help question. Read [`poteto-mode`](../poteto-mode/SKILL.md) and do the work under it.

This file maps questions to the skills that hold the answers. Those files own the details. Read the file you route to before you quote it, and trust it when it disagrees with this map. When linking to a public copy on GitHub, use `https://github.com/HustleCoding/pstack-neon/blob/main/` followed by the repo-relative path. Conceptual chapters from Lauren Tan's original guide live upstream at `https://github.com/cursor/plugins/tree/main/pstack/docs/guide` (adapted for Cursor there; follow this plugin's files for Antigravity tools and paths).

## Find out what they need

Infer the need from the message and the conversation. A named situation, such as "which skill reviews a PR?", goes straight to its section. If the need is still unclear, ask one multiple-choice question with `ask_question` using these options, then answer only the section they pick:

- Get set up
- Start a task with `/poteto-mode`
- Pick a skill for a situation
- Fix a run that went wrong
- Make pstack-neon my own

Check the state that changes the answer, and mention it only when it does:

- No `~/.gemini/config/rules/pstack-neon.md` means `/setup-pstack` hasn't run for this user, so every role uses the built-in defaults (`subagent model: inherit`, 3 runners/reviewers, blind judge enabled).
- No `.agents/skills/verify-*/` skill or other app harness in the workspace means agents have no scripted way to drive the app. Mention `/create-verification-skill` when the question is about proving a change works.
- No formal verification skill in the workspace means no property is checked past what tests reach. Mention `/create-formal-verification-skill` when the question is about a race, an invariant, or another case tests rarely hit. When one exists and the code it covers changed after the commit it records as last in sync, mention `/maintain-formal-verification-skill` if the question touches that code.

When the config rule is missing and it matters, ask whether the user wants to run `/setup-pstack` now. Ask at most once per chat. If the need is also unclear, combine both questions in one `ask_question` call:

- Now: give them `/setup-pstack` to send, and answer their question too.
- Later: answer their question, and add one line saying defaults apply until they run `/setup-pstack`.

## Get set up

1. Clone and install locally with the Antigravity CLI:
   ```bash
   git clone https://github.com/HustleCoding/pstack-neon.git
   agy plugin install ./pstack-neon
   ```
2. Select **Gemini 4 Neon** in the Antigravity model selector (`Extra` / `xhigh` recommended for deep work, `High` for lighter work), or launch the CLI with `agy --model gemini-4-neon-xhigh`. Antigravity subagent frontmatter only accepts model tiers (`inherit`, `flash_lite`, `flash`, `pro`), so all `pstack-neon` agents use `model: inherit` and follow your session's active Neon model.
3. Run [`/setup-pstack`](../setup-pstack/SKILL.md). It writes `~/.gemini/config/rules/pstack-neon.md` with your recommended effort level, panel size, and blind-judge preference, and offers once each to scaffold a verification skill and a formal verification skill.
4. Start a real task with `/poteto-mode`, a goal, and a check that can pass or fail.

Installing changes nothing until you invoke a skill. Only `/setup-pstack` can trigger automatically from natural language; the rest use `disable-model-invocation: true`. See the [README](../../README.md) and upstream [setup guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/01-setup.md) for background. Offer to word their first prompt with them, per [`references/prompting.md`](references/prompting.md).

If cost or latency is the worry, lower the session's **Gemini 4 Neon** effort level (via the App selector or `/effort` in the CLI), re-run `/setup-pstack` to drop panel counts to `2` or turn off the blind judge, and save `/poteto-mode` for work that needs rigor.

`pstack-neon` targets **Google Antigravity** with **Gemini 4 Neon** exclusively. For the upstream multi-vendor plugin, see [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack).

## Start a task with `/poteto-mode`

`/poteto-mode` matches the task to a playbook, copies the playbook's steps into `update_steps`, and loads other skills as the steps need them. A good prompt states the goal and how to tell it's done. It doesn't list skills, because a hand-written sequence tends to drop or reorder steps the playbook would keep. Read [`references/prompting.md`](references/prompting.md) before you help word one. See the upstream [poteto-mode guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/02-poteto-mode.md) for conceptual examples.

Start each new non-trivial task with `/poteto-mode` so the full skill body is in context. Mid-chat, say "new task" to match a fresh playbook. `/poteto-mode` uses `TypeName: "poteto-agent"` via `invoke_subagent` for delegates spawned inside playbook steps; ask explicitly to delegate to `poteto-agent` if you want the same style outside a playbook.

## Pick a skill

The default answer is `/poteto-mode`, which runs most of the others when its steps need them. Name a skill directly when the user wants more or less of something than the playbook gives. Read the skill before you recommend it, and give one example prompt.

| The user wants to | Skill |
|---|---|
| Do any non-trivial task with rigor | [`/poteto-mode`](../poteto-mode/SKILL.md) |
| Check that the agent understood their goal and the problem before it starts | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| Get a prompt rewritten deeper, not bigger, before sending it | [`/sharpen`](../sharpen/SKILL.md) |
| Learn the expert words for what they're building, with every cited source checked, and rewrite their description with them | [`/reframe`](../reframe/SKILL.md) |
| Know how code works now, or where new code should live | [`/how`](../how/SKILL.md) |
| Know why code is shaped this way, or where a number came from | [`/why`](../why/SKILL.md) |
| Understand a change or subsystem, explained plainly | [`/teach`](../teach/SKILL.md) |
| Catch up on their own recent work on a topic | [`/recall`](../recall/SKILL.md) |
| Catch up on what changed in this chat since their last message, with every item waiting on them decidable from the reply alone | [`/ketchup`](../ketchup/SKILL.md) |
| Catch up like `/ketchup`, in a short subtitled video of slides, with the waiting calls as text under it | [`/ketchup-video`](../ketchup-video/SKILL.md) |
| Know what a small diff could break outside itself | [`/blast-radius`](../blast-radius/SKILL.md) |
| Settle types and module shape before code that crosses a function boundary | [`/architect`](../architect/SKILL.md) |
| Get several independent Gemini 4 Neon attempts at one brief, merged into the best one | [`/arena`](../arena/SKILL.md) |
| Run parallel isolated workers over slices, or race workers, and return one report | [`/fan-out`](../fan-out/SKILL.md) |
| Have independent Gemini 4 Neon adversaries review a diff and prove failures by running them | [`/interrogate`](../interrogate/SKILL.md) |
| Fix a bug test-first when a cheap local test exists | [`/tdd`](../tdd/SKILL.md) |
| Apply TypeScript rules to `.ts` or `.tsx` work | [`/typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| Strip comments before review, using a reviewer subagent that didn't write them | [`/no-comments`](../no-comments/SKILL.md) |
| Clean AI tells out of prose | [`/unslop`](../unslop/SKILL.md) |
| Write docs, an RFC, a README, a PR description, or a commit message to a standard | [`/technical-writing`](../technical-writing/SKILL.md) |
| Hear the last reply again in plain words | [`/bro`](../bro/SKILL.md) |
| Give agents a scripted way to drive the app and prove behavior | [`/create-verification-skill`](../create-verification-skill/SKILL.md) |
| Bring a verification skill and its feature map back in line with the app | [`/maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| Formally verify a race, invariant, or other property that tests rarely reach | [`/create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| Bring a formal verification back in line after the code it covers changed | [`/maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |
| Show a TLA+ model or a Lean 4 proof as Mermaid charts | [`/statechart`](../statechart/SKILL.md) |
| Vet a performance number before reporting or acting on it | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| Run a large or cross-cutting change, or one to review after stepping away | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| Keep a decision log during a run, and review it afterward | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| Configure Neon session defaults, panel sizes, and blind-judge setting | [`/setup-pstack`](../setup-pstack/SKILL.md) |
| Turn their own working habits into a personal mode skill | [`/automate-me`](../automate-me/SKILL.md) |
| Turn what a finished task taught into skill edits | [`/reflect`](../reflect/SKILL.md) |
| Stop agents from repeating the same mistakes in this repo | [`/correct`](../correct/SKILL.md) |
| Audit agent-facing prose, replace enforceable rules with code and checks, and prune the rest by blinded ablation | [`/no-prose`](../no-prose/SKILL.md) |
| Find their way around `pstack-neon` | `/poteto-help` |

If a skill directory next to this one is missing from the table, read its frontmatter and route by its description. The `principle-*` directories are covered under principles below.

Close calls:

- `/how` explains what the code does. `/why` explains the reasons. `/teach` runs one or both and explains the result plainly.
- `/arena` gives every worker the same brief and merges the best parts. `/fan-out` splits work into slices or a race and returns one report. Built-in `/swarm` puts named workers on a shared live message board.
- `/interrogate` reviews the diff adversarially. `/blast-radius` looks for breakage outside the diff and proves the one fact that makes the change safe.
- `/recall` rebuilds context across recent chats. `/ketchup` covers only this chat since the user's last message. Resuming one specific chat or branch is the Session pickup playbook.
- `/figure-it-out` designs one rigorous run. The Autonomous run playbook drives one task to a finish condition.
- `/correct` starts from recurring agent mistakes and encodes fixes. `/no-prose` audits existing docs, rules, and skills top-down and deletes prose that fails blinded ablation.

Built into Antigravity (not bundled in `pstack-neon`):

- `/swarm`, `/boost`, `/teamwork` — native multi-agent orchestrators (upstream's `swarm` skill was renamed to `/fan-out` so it does not collide with Antigravity's `/swarm`).
- `/plan` — interactive planning.
- `/goal` and `/schedule` — long-running goal loops and recurring timers/crons.
- `/browser` — browser automation via the built-in `browser` subagent.
- `agy-customizations` and `plugin` built-in skills — authoring Antigravity skills, rules, hooks, and plugins.

## Playbooks and principles

Playbooks are step lists inside `/poteto-mode`, not skills, so they have no slash command. Inside `/poteto-mode`, describing the task picks one, and these phrases name one directly:

- "babysit this pr" or "check on pr 123" runs Babysit. It drives the PR to merge-ready and stops there. It doesn't merge unless the user asks to merge, land, or ship.
- "land the stack" runs Shipping.
- "take over this branch" runs Session pickup.
- "pause safely" runs Pause safely.
- "full autopilot on this queue" runs Autopilot-full. "autopilot, don't merge" runs Autopilot-stack.
- "run the eval playbook" runs Eval.

The Playbooks section of [`poteto-mode`](../poteto-mode/SKILL.md) lists every playbook. See the upstream [verify-and-ship guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/06-verify-and-ship.md) for conceptual background.

`pstack-neon` has no standalone planning skill. Antigravity's built-in `/plan` (and `/grill-me`) work alongside it. For work that spans phases or stacked PRs, asking `/poteto-mode` for a plan runs the [Multi-phase plan playbook](../poteto-mode/playbooks/multi-phase-plan.md), which writes the plan without implementing it.

Principles are one-rule skills that `/poteto-mode` reads and cites in its replies. Steer with the names (for example, "apply prove it works and show me the real output"), or type `/principle-<name>` to load one on demand. See the upstream [principles guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/08-principles.md) for the narrative overview.

## Fix a run that went wrong

| Symptom | Fix |
|---|---|
| A run used a model other than Gemini 4 Neon | Switch the session model picker to **Gemini 4 Neon** (or restart CLI with `agy --model gemini-4-neon-xhigh`). Bundled agents use `model: inherit` and follow the parent session. |
| The mode stopped applying later in a long chat | Re-attach `/poteto-mode` on the new task prompt. |
| A question got treated as the next step of the last task | Say "new task", or say the turn doesn't need `/poteto-mode`. |
| A new `/setup-pstack` rule had no effect | Start a new Antigravity session so `~/.gemini/config/rules/pstack-neon.md` reloads. |
| Runs cost more tokens than expected | Lower Gemini 4 Neon's effort level (`/effort` or App selector) or re-run `/setup-pstack` with smaller panel counts. |
| A skill didn't load on its own | Only `/setup-pstack` auto-triggers. The rest require `/<skill-name>` or being routed from `/poteto-mode`. |
| Parallel agents overwrote each other | Have each writer run with `Workspace: "branch"` (or `"share"`) in `invoke_subagent`. |
| A scheduled or overnight run moved but finished nothing | Give `/goal` or `/schedule` a check that can pass or fail, not a duration. See the upstream [overnight guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/07-overnight.md). |
| The reply claims success from a green build | Ask for the real command, flow, stored value, or profile. That's `principle-prove-it-works`. |

For a run that drifts, [`references/prompting.md`](references/prompting.md) has one-line steers. See the upstream [recipes and pitfalls guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/10-recipes-and-pitfalls.md) for more patterns.

## Make pstack-neon my own

- [`/automate-me`](../automate-me/SKILL.md) drafts a personal mode skill from your own Antigravity history, to use alongside `/poteto-mode`.
- [`/reflect`](../reflect/SKILL.md) after a session turns its lessons into skill edits you approve.
- `/poteto-mode write a skill for <workflow>` runs the authoring playbook. The eval playbook tests a skill change blind.
- Fix a misbehaving skill in its own PR, not inside the feature work where it went wrong.

See the upstream [make-it-yours guide](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/09-make-it-yours.md) for conceptual background.

## Reply

Lead with the answer. Give at most one example prompt in a code block, adapted from [`references/recipes.md`](references/recipes.md) when one fits, then the link to that file. Keep it short unless the user asked for the whole map.
