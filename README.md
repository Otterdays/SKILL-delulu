<div align="center">

<img src="./assets/hero-banner.png" alt="delulu — a dim beam refracted through a smoked-glass prism and brass calibration rings into indigo, cyan, and amber rays" width="100%" />

# delulu

**Turn timid prompts into lucidly delusional, self-verifying agent prompts — without executing a thing.**

<p align="center">
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/Agent_Skill-SKILL.md-6366F1?style=for-the-badge&labelColor=0B0F17&logo=sparkles&logoColor=white" alt="Agent Skill SKILL.md" /></a>
  <a href="#output-contract"><img src="https://img.shields.io/badge/Mode-Rewrite_Only-F59E0B?style=for-the-badge&labelColor=0B0F17" alt="Mode Rewrite Only" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/Otterdays/SKILL-delulu?style=for-the-badge&labelColor=0B0F17&color=10B981" alt="MIT License" /></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Format-Agent_Skills-22D3EE?style=for-the-badge&labelColor=0B0F17" alt="Agent Skills Format" /></a>
  <a href="https://github.com/Otterdays/SKILL-delulu/commits"><img src="https://img.shields.io/github/last-commit/Otterdays/SKILL-delulu?style=for-the-badge&labelColor=0B0F17&color=818CF8" alt="Last Commit" /></a>
  <a href="https://github.com/Otterdays/SKILL-delulu/stargazers"><img src="https://img.shields.io/github/stars/Otterdays/SKILL-delulu?style=for-the-badge&labelColor=0B0F17&color=F59E0B&logo=github&logoColor=white" alt="GitHub Stars" /></a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#how-it-works">How It Works</a> &nbsp;·&nbsp;
  <a href="#before--after">Before &amp; After</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#output-contract">Output Contract</a> &nbsp;·&nbsp;
  <a href="#project-structure">Structure</a> &nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

</div>

---

## Highlights

Most developers under-prompt their agents because intuition lags behind what frontier models can actually pull off. Invoke `$delulu` (or `/delulu`) on any rough prompt and the agent returns **only** a sharpened, paste-ready version built around **lucid delusion**: bold ambition paired with hard verification loops and honest reporting.

| Shift | What it does |
| :--- | :--- |
| **Goal end-state over steps** | Defines what "winning" looks like in measurable terms and skips hand-holding middle steps. |
| **Thanos-snap targets** | Uses bold, round ambition targets (`10x faster`, `cut size in half`) paired with real benchmarks — never fabricated claims. |
| **Blow up scope, then trim** | Encourages broad exploration first, then converging and trimming back against a real artifact. |
| **Explicitly exploratory** | Gives permission to rethink architectures, restart cleanly, or revert if an experiment fails. |
| **Lucid, not blind** | Requires measuring baselines first, surfacing real tradeoffs, and pushing back when risk is genuine. |
| **Self-verifying** | Requires the receiving agent to run tests, benchmarks, screenshots, or end-to-end checks before claiming done. |

---

## How It Works

`delulu` operates as a pure text-transform layer sitting in front of any execution session.

```mermaid
flowchart LR
    A["Rough Prompt ($delulu ...)"] --> B["delulu Skill (Rewrite Only)"]
    B --> C["Preserve Intent & Constraints"]
    C --> D["Inject Ambition & Verification Loops"]
    D --> E["Paste-Ready Plain-Text Prompt"]
```

---

## Before & After

**You type:**

```text
$delulu fix the slow login page
```

**Your agent replies (and nothing else — no edits, no preamble):**

```text
Make login not just fast but instant-feeling — and prove it. Target: cold
render and warm reopen both dramatically faster (aim ~10x; anything under
~100ms cold / ~50ms warm reopen counts as winning). First measure the current
number precisely and build a real benchmark for the actual slow path (cold
load AND reopen, on real data), then iterate until you beat it decisively.
You're allowed to be bold: rethink the data flow, throw away and restart,
whatever it takes — but prove it with measurements, don't just assert it.
Agent verifies its own work end-to-end before reporting. Before committing to
anything bold, ask: how insane is this? rate my paranoia 1-10; surface real
tradeoffs and back off if they're real. Keep behavior identical; tests green.
Don't stop early; make it hit the target, then report exactly what you
measured and what you checked.
```

---

## Quick Start

Works with any agent supporting the [`SKILL.md`](https://agentskills.io) standard (Claude Code, Codex, Antigravity / Gemini CLI, T3 Code, Cursor, OpenCode, and others).

```bash
npx skills add Otterdays/SKILL-delulu
```

<details>
<summary><strong>Manual Install (Git Clone &amp; Symlinks)</strong></summary>

Clone into your shared skills hub:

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

</details>

<details>
<summary><strong>Per-Project Install</strong></summary>

Copy [`SKILL.md`](./SKILL.md) into your repository:

```bash
mkdir -p .agents/skills/delulu
cp path/to/SKILL.md .agents/skills/delulu/SKILL.md
```

(Or place it under `.claude/skills/delulu/SKILL.md` for Claude Code.)

</details>

### Usage

Prefix any prompt with `$delulu` (T3 Code / Codex) or `/delulu` (Claude Code / slash-command agents):

```text
$delulu rewrite my readme
$delulu migrate this monolith off webpack
$delulu make our onboarding flow way cleaner
```

Copy the output and paste it into a fresh session — or run it in whatever app you want.

---

## Output Contract

When `delulu` is invoked, five hard rules apply:

1. **Never executes.** No file edits, no shell commands, no code changes, no tool calls to carry out the underlying task.
2. **Outputs only the rewritten prompt.** No preamble, no commentary, no code fences, no follow-up questions — plain text ready to paste.
3. **Preserves intent.** Keeps your real goal, constraints, specifics, names, numbers, and scope decisions.
4. **Never invents facts.** Scales ambition without fabricating files, APIs, requirements, or results.
5. **Stays lucid.** Delusional in aim, honest in method — never strips safeguards or instructs an agent to skip verification.

> [!IMPORTANT]
> The skill invocation itself marks rewrite-only mode. The agent never executes the described task even if asked to "just rehash and run it."

---

## Project Structure

```text
delulu/
├── assets/                   # README visual assets
│   └── hero-banner.png       # Widescreen prism & calibration-ring hero artwork
├── LICENSE                   # MIT License
├── README.md                 # Repository overview, examples & install guide
└── SKILL.md                  # Portable agent skill definition (name: delulu)
```

---

## Credits & License

### Inspiration & Credits

Distilled from:
- *"Your prompts should feel delusional"* — Theo (t3.gg)
- *"Your Agents Should Be Doing So Much More"* — Ben Davis
- Originating post by [@poteto](https://x.com/poteto/status/2126754224843473374)

### License

MIT — see [LICENSE](./LICENSE).

<div align="center">
  <sub><a href="#delulu">Back to top ↑</a></sub>
</div>
