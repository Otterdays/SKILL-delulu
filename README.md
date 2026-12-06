# SKILL-delulu

An agent skill that rehashes a user's prompt instead of executing it.

**Premise:** your prompts should feel delusional; agents are far more capable than our intuitions assume. When the user invokes the skill on a message/prompt, the agent does **not** perform the described actions — it outputs **only** a rewritten prompt back, in the *delulu mindset*: psychotic ambition, goal end-state over steps, arbitrary ambitious targets, blow up scope then trim, explicitly exploratory, but *lucidly delusional* (measure first, verify, push back on real tradeoffs, honest reporting).

## Skill

- `SKILL.md` — the skill (name `delulu`, invoked as `$delulu` in T3 Code / `/delulu` where `/`-commands are used)

## Output contract

Output **only** the rehashed prompt. No execution, no preamble, no commentary, no questions. The skill invocation itself marks prompt-rehash mode.

## Install

Personal skill (T3 Code scans `~/.agents/skills`, `.agents/skills`, `.claude/skills`, `.opencode/skills`, `.codex/skills`, `.cursor/skills`, `.claw/skills`, `.fx/skills`, `.modelcontextprotocol/skills`):

```sh
cp -r delulu ~/.agents/skills/delulu
```

## Source

Distilled from transcripts of "Your prompts should feel delusional" (Theo - t3.gg) and "Your Agents Should be Doing So Much More" (Ben Davis); originating tweet: https://x.com/poteto/status/2126754224843473374
