# claude-ship

`/autoship` — a Claude Code skill that turns the current session's discussion
into shipped code in one autonomous run:

spec → plan → adversarial plan review → Workflow implementation →
multi-lens review + fixes → lint/format/tests → docs sync → commit → push

Explicit trigger only: `/autoship`, or an order to ship the task under
discussion ("autoship it", "autoship this", "ship it", "ship this", or a
`/ship` or `/autoship` written as its own word anywhere except the very
start of the message). It never fires from generic "implement this"
phrasing, a question, a mention, a quotation or pasted text, a negation,
past tense or an order for later. In a herdr spoke, an order relayed by
the hub counts only if it says the user asked; no other relayed order
counts, and a subagent never starts it. An unclear order gets a one-line
question instead of a start. `SKILL.md` hard rule 1 is the full rule.

## Name

The skill was called `/ship`. Claude Code now has a built-in `/ship`
command (commit, push, pull request, watch; Claude Code 2.1.330 or later),
and where it is available Claude Code does not load a personal skill named
`ship`, so this pipeline is `autoship`. The two are unrelated: you start
the built-in by typing `/ship` at the very start of a message, and its
documentation says it starts only from a line you type. To rule out any
other path, switch the built-in off (its documentation says how).

## Layout

- `SKILL.md` — the pipeline contract (hard rules, Stages −1…8, Never list)
- `references/resume.md` — Stage −1 resume dispatch detail, read only when
  a plan for the topic already exists
- `plans/` — this skill's own implementation plan + `TIMELINE.md` ledger
- `docs/superpowers/specs/` — design spec

## Install

Clone (or symlink) into Claude Code's personal skills directory:

```bash
git clone git@github.com:ZH-L1N/claude-ship.git ~/.claude/skills/autoship
```

## Companions

- [adversarial-plan-review](https://github.com/ZH-L1N/adversarial-plan-review)
  — the Stage 3 reviewer loop; /autoship drives it in orchestrated mode. Its
  scripts need `uv run --no-project --with openai python …`.
- [claude-time-sense](https://github.com/ZH-L1N/claude-time-sense) — the
  `plans/TIMELINE.md` ledger grammar Stage 7 stamps on every ship.
