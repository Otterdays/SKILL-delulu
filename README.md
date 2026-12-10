# delulu

> **Turn timid prompts into lucidly delusional, self-verifying agent prompts — without executing a thing.**

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-blueviolet)](./SKILL.md)
[![Mode](https://img.shields.io/badge/Mode-Rewrite_Only-orange)](#output-contract)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**`delulu`** is a portable AI coding-agent skill ([`SKILL.md`](./SKILL.md)) that rehashes your prompt instead of running it.

Most developers under-prompt their agents because our intuitions lag behind what frontier models can actually pull off. Invoke `$delulu` (or `/delulu`) on any rough prompt and the agent hands back **only** a sharpened, paste-ready version built around **lucid delusion**: psychotic ambition paired with hard verification loops and honest reporting.

---

## Before & After

**You type:**
```text
$delulu fix the slow login page
```

**Your agent replies (and nothing else — no edits, no preamble):**
> Make login not just fast but instant-feeling — and prove it. Target: cold render and warm reopen both dramatically faster (aim ~10x; anything under ~100ms cold / ~50ms warm reopen counts as winning). First measure the current number precisely and build a real benchmark for the actual slow path (cold load AND reopen, on real data), then iterate until you beat it decisively. You're allowed to be bold: rethink the data flow, throw away and restart, whatever it takes — but prove it with measurements, don't just assert it. Agent verifies its own work end-to-end before reporting. Before committing to anything bold, ask: how insane is this? rate my paranoia 1–10; surface real tradeoffs and back off if they're real. Keep behavior identical; tests green. Don't stop early; make it hit the target, then report exactly what you measured and what you checked.

---

## The Delulu Mindset

Every rewritten prompt injects six core shifts while preserving your real constraints and voice:

| Shift | What it does |
|---|---|
| **Goal end-state over steps** | Defines what "winning" looks like in measurable terms and skips hand-holding middle steps. |
| **Thanos-snap targets** | Uses bold, round ambition targets (`10x faster`, `cut size in half`) paired with real benchmarks — never fabricated claims. |
| **Blow up scope, then trim** | Encourages broad exploration first, then converging and trimming against a real artifact. |
| **Explicitly exploratory** | Gives permission to rethink architectures, restart cleanly, or revert if an experiment fails. |
| **Lucid, not blind** | Requires measuring baselines first, surfacing real tradeoffs, and pushing back when something is genuinely risky. |
| **Self-verifying** | Requires the receiving agent to run tests, benchmarks, screenshots, or end-to-end checks before claiming done. |

---

## Output Contract

When `delulu` is invoked:

1. **Never executes.** No file edits, no shell commands, no tool calls to carry out the task.
2. **Outputs only the rewritten prompt.** No preamble, no commentary, no code fences, no follow-up questions — ready to paste into any agent or app.
3. **Preserves intent & truth.** Scales ambition without inventing files, APIs, or facts, and never strips safety constraints.

---

## Install

Works with any agent supporting the [`SKILL.md`](https://agentskills.io) format (Claude Code, Codex, Antigravity / Gemini CLI, T3 Code, Cursor, OpenCode, etc.).

### Option 1 — Cross-agent CLI (`skills`)
```bash
npx skills add Otterdays/SKILL-delulu
```

### Option 2 — Manual Install (Personal / Global)
Clone and copy into your shared skills hub (or directly into your agent's skills folder):

```bash
git clone https://github.com/Otterdays/SKILL-delulu.git ~/.agents/skills/delulu
```

Optional symlinks for agents that read their own directory:

```bash
# Claude Code
ln -s ~/.agents/skills/delulu ~/.claude/skills/delulu

# Codex
ln -s ~/.agents/skills/delulu ~/.codex/skills/delulu

# Gemini CLI / Antigravity
ln -s ~/.agents/skills/delulu ~/.gemini/config/skills/delulu
```

### Option 3 — Per-Project
Copy [`SKILL.md`](./SKILL.md) to `<your-repo>/.agents/skills/delulu/SKILL.md` (or `.claude/skills/delulu/SKILL.md`).

---

## Usage

Prefix any prompt with `$delulu` (T3 Code / Codex) or `/delulu` (Claude Code / slash-command agents):

```text
$delulu rewrite my readme
$delulu migrate this monolith off webpack
$delulu make our onboarding flow way cleaner
```

Copy the output and paste it into a fresh session — or run it in whatever app you want.

---

## For Agents

- **Entrypoint:** [`SKILL.md`](./SKILL.md) (`name: delulu`)
- **Behavior:** Pure text transform. Do not execute the user's underlying task when this skill is triggered; emit only the rewritten prompt string.

---

## Inspiration & Credits

Distilled from:
- *"Your prompts should feel delusional"* — Theo (t3.gg)
- *"Your Agents Should be Doing So Much More"* — Ben Davis
- Originating post by [@poteto](https://x.com/poteto/status/2126754224843473374)

## License

MIT — see [LICENSE](./LICENSE).
