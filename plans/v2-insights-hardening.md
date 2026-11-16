# /ship v2 — insights hardening

**Status: implemented 2026-11-12 17:32** (drafted 2026-11-12 15:55, revised after Codex pane review 16:50, approved 17:05)

Source: `/insights` report of 2026-11-12 (40 sessions), a read-only audit with a
skeptic pass, and an independent Codex review
(`~/.local/state/herdr-orch/skillplans-1112a/result.md`). Sibling plans:
`~/.claude/skills/adversarial-plan-review/plans/v2.2-insights-hardening.md` and
`~/Documents/GitHub/herdr-setup/plans/policy-0.4.0-insights-hardening.md`.

Implement after the `adversarial-plan-review` plan: changes 1 and 8 depend on it.

## Goal

Close the confirmed gaps without adding stages, questions or gates. All edits are
wording in `SKILL.md` and `references/resume.md`, plus one stale note in the design
spec.

## Decided (Zehui, 2026-11-12)

- `/ship` keeps ending at `git push`. On-target verification is a separate ask.
- Fable stays allowed, with an Opus fallback on spend-limit errors.

## Success criteria

- Every edit below is present at the named location.
- Stage 3 rules match `adversarial-plan-review` `loop_state.evaluate_exit` field for
  field (checked by reading both and by a probe of `evaluate_exit`).
- Human check: the next real `/ship` run prints the scope line and the per-criterion
  report.

## Changes

### 1. Stage 3 exit contract (must)

`adversarial-plan-review` gained two stop signals on 2026-08-16 that `/ship` still
maps to "proceed".

- Stage 3 prose (lines 105-110): "`no_exit` → the inner loop continues; nothing below
  applies until a terminal exit. At a terminal exit, STOP on any of: `open_highs`
  non-empty; any `(item_id, severity)` pair in `unvalidated_accepts` whose severity is
  `high`; `accounting_incomplete` true. This holds whatever `reason.value` says
  (incomplete accounting can arrive with approved/resolved). Non-high soft-blocks
  proceed only after the inner skill has persisted them and promoted the exit to
  `resolved_with_deferrals`. An unknown reason is a failure. Open questions are never
  auto-deferred."
- Table row 1: "approved / resolved / resolved-with-deferrals / planner-locked, AND
  none of the three stop conditions | proceed".
- Table row 2: "ceiling-hit, cost-capped, unknown reason, or any terminal exit with a
  stop condition | STOP — report the inner skill's open-highs and unvalidated-accepts
  lists verbatim (and 'spend unknown' for accounting); do not implement".
- Stage 8 "Adversarial review" bullet: add "deferrals split into deferred findings vs
  'validation skipped — edit never reviewed'" and "reviewer used (pane or transport,
  and any switch, flagged when same-vendor)". Stage 0 records the reviewer the shared
  selection returns.

Depends on the inner skill printing the full decision (its plan, change A7).

### 2. Success criteria reported one by one (must)

- Stage 2 step 3, replace the last sentence: "Small tasks: fold Goal / Why / Success
  criteria into this header. Success criteria (spec and plan header alike) = one line
  per thing the user asked for, in the user's own words for scope nouns and every hard
  number or named target (counts, sizes, limits, which device or part)."
- Stage 5 step 1, plan-conformance lens: append "and against each Success criteria
  line".
- Stage 8: keep "Verification: commands run + results" and add "Success criteria: one
  line each, with the evidence actually observed (which check, on what target, what
  result) or `unverified: <why>; check: <what to look at and how>`. A different
  device, mocked data or a successful build is not evidence for the named target.
  Criteria that need a person's judgment (look, feel) are reported unverified. If
  pushing this branch triggers a deploy (a CI workflow on push), say so."

Reporting only; the run still pushes. (Codex cut the earlier `test`/`eyes` tags and
the blanket "real target means unverified" rule: a criterion exercised directly on the
named target counts as verified.)

### 3. Model tiers and one narrow retry (should)

- Stage 4 Models bullet: append "Fable unavailable (spend limit / credit error) →
  rerun that agent once on Opus at high effort, starting from its partial output, and
  log the substitution."
- Stage 4 step 4: "Any errored agent → hard failure, STOP, except that one
  Fable spend/credit failure is retried once on Opus/high; if the retry fails → STOP.
  A permission denial is not a spend error." Applies to `/ship`'s in-process Workflow
  agents only (herdr spokes follow POLICY §4).
- Stage 5 step 1: append "Correctness, security and plan-conformance lenses on Opus;
  test-coverage and simplification on Sonnet; each skeptic runs on the same model as
  the lens whose finding it checks."
- Stage 5 step 3: "fix agents (Opus; Fable for the gnarly ones, same fallback)".
- Stage 8: add "Models used (and any Fable→Opus substitutions)".

### 4. Side-effect boundary (should)

- Agent prompt list (Stage 4 step 2, reused for Stage 5/6 fix agents): "Without
  explicit user authorization for this task, never deploy, flash or ssh-push to a
  device, restart services, command actuator/motor motion, or sweep live hardware.
  Check what a verification command actually does before running it; 'local script'
  is not proof of no external effect. A task that can only be verified that way →
  report it as a deviation. After collecting results, stop the temporary test/probe
  processes this run started, by their own handles; never kill unrelated or
  user-requested persistent processes."
- Never list: "Never deploy, push to a device, restart services, or command physical
  motion unless the user explicitly authorized it for this task — /ship ends at
  `git push` (if that push triggers a CI deploy, Stage 8 says so)."

### 5. Scope echo in the announce line (should)

"**Announce at start** (after the cold-invocation question, if any): 'Shipping:
<topic> on <branch>. Scope: <one line in the user's words, with every hard number and
named target>.' plus ' Out: <discussed but excluded>.' only when something was
explicitly excluded. Do not wait for a reply; continue straight into Stage −1."

### 6. Hub-relayed trigger; spokes never brief panes (must)

- Append to hard rule 1 and mirror in the frontmatter description: "In a herdr spoke,
  a /ship or 'ship it' that arrives via a hub message or brief (including one typed
  into this pane by the hub) counts only if it states that the user asked to ship
  this task; a brief that only says implement / commit / finish is not a trigger
  (same rule as pr-loop)."
- Stage 3: "Only a hub may use a herdr pane reviewer. A spoke running /ship uses the
  headless reviewer (spokes never brief other spokes, POLICY §1)."

### 7. Evidence must describe the tree that is pushed (should)

Two small holes found by the Codex review, both instances of verification-by-proxy:

- Stage 7 (lines 224-225): after a successful rebase, re-run the Stage 6 verification
  commands on the rebased tree before pushing; the report cites that run.
- `references/resume.md:37-41` and Stage 5 (lines 174-177): the terminal
  `review-loop:` marker records the reviewed `git rev-parse HEAD` plus a
  `git diff` hash. On resume, a marker that does not match the current tree → re-enter
  Stage 5. No other resume changes.

### 8. Named plan and pane reviewer hand-off (should)

- Stage −1 / Stage 2 (lines 39-42, 86-88): when the user names a plan file, that file
  is the plan identity through Stage −1, Stage 3, the report and the sidecars; do not
  derive a different `<version>-<slug>` or pick the highest version.
- Stage 0 (lines 54-61) and Stage 3 (lines 100-103): reviewer selection comes from
  `adversarial-plan-review` (explicit pane → configured standing reviewer → headless
  detection). A working pane reviewer satisfies preflight even with no headless
  transport. Pass the plan file and the selected reviewer to the inner skill.

### 9. Housekeeping (could)

- Stage 4 line 126: "Load the `workflow-authoring` skill once before writing the
  first script (Stage 4 or 5)." (Codex could not find this skill on disk; it is a
  Claude Code built-in, listed in this session, so the clause stays.)
- `docs/superpowers/specs/2026-08-02-ship-design.md:155-157`: delete the stale "not a
  git repo" note.

## Not changing

- Review rounds and the multi-lens review (credited for the best runs).
- Fish shell, MCP-after-compaction, mkdir: not `/ship` concerns.
- Sleep protection: resume already covers it.
- "Ship it" on a dirty tree: no evidence it has bitten.

## Verification

Read the edited Stage 3 against `loop_state.py:685-837`; probe `evaluate_exit` for the
three stop conditions and for `no_exit`; one small real `/ship` in a scratch repo to
confirm the announce line, the rebase re-verify and the Stage 8 report. Then TIMELINE
line, commit, push to `ZH-L1N/claude-ship`.

## Implementation notes

- Change 5: Stage 2's cold-invocation sentence now says the question is asked before
  the announce line, so it agrees with "after the cold-invocation question".
- Change 1: the prose says "whatever `reason` says" (the printed JSON key), not
  `reason.value`. Added "(`needs_soft_block` still true at a terminal exit → STOP)"
  so an unpromoted soft-block, such as a `planner_locked` exit with only open
  questions, cannot match table row 1.
- Change 3: the scope note "in-process Workflow agents only; herdr spokes follow
  POLICY §4" is left out of SKILL.md, because every Stage 4 agent is a Workflow agent.
- Change 7: if the post-rebase re-verify is red, the commit stays local and is
  reported. The marker hash is a concrete command that covers untracked files and
  excludes `plans/` and `.scratch/`. A bare `git diff` hash misses new files, and
  including `plans/` would hash the log the marker is written into.
- Change 8: Stage 0 names the standing reviewer as the `ADVERSARIAL_PANE_REVIEWER`
  tab label (decision of 17:05). The inner skill's reviewer-selection rule and its
  "Pane reviewer (herdr)" section are referred to by name. They had not landed in
  that repo's SKILL.md when this was written.
- Named plan vs `references/resume.md` (review finding): resume.md stays unchanged
  ("No other resume changes"). Stage −1 in SKILL.md now overrides it for a named
  plan: a path not directly under `plans/` or a stem with no hyphen → STOP and
  report (so the inner skill's A1 ask never fires, hard rule 2); stamped implemented
  and pushed → STOP "already shipped; name a new plan"; no size call in the header →
  run Stage 1 and log it.
- Change 5 (review finding): the cold question now runs before Stage −1, so the
  announce line and Stage 2 say a run Stage −1 resolves to a resume is never cold
  and takes Scope from the plan's Success criteria.
- Change 1 (review finding): Stage 3 decides from the final decision, i.e. the JSON
  line printed again after the inner skill's orchestrated
  `escalate_to_resolved_with_deferrals`, or the step-7 line when no promotion ran.
  The step-7 line alone says `ceiling_hit` / `needs_soft_block: true` for a
  deferrable-medium exit and would STOP it. This needs the inner skill's A7 to also
  print `exit_decision_summary(promoted)` after the promotion in orchestrated mode.
- SKILL.md is above the ~300 target. Most of the growth is the quoted wording of
  changes 1, 2 and 4.

## Post-review fixes (2026-11-15)

Second-pass Codex review of `57c72bc`; findings 1 and 5 apply to this repo.

- Finding 1 (open questions could vanish from the exit contract): Stage 3 now
  reads `open_questions` from the final decision JSON (shared contract with
  adversarial-plan-review's `exit_decision_summary`); non-empty or missing → STOP
  at a terminal exit, and the STOP row reports that list verbatim (four stop
  conditions).
- Finding 5 (exhausted fix budget bypassed the review-hash guard): resume.md's
  Stage 5 side-effect and SKILL.md Stage 5 go to Stage 6 at 0 remaining rounds
  only when the last `review-loop:` marker matches the current tree; otherwise
  STOP and report the exhausted budget. The round count is never reset.
