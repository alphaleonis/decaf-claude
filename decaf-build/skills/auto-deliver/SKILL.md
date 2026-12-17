---
name: auto-deliver
description: Autonomously drive a whole plan to completion — loop SELECT → BREAKDOWN → EXECUTE → VERIFY → RECONCILE → LEARN → REPLAN → MERGE, one phase at a time, WITHOUT stopping at phase boundaries. Use when you have a phased plan (work items in a tracker) and want it built end-to-end unattended. Stops only when the plan is complete (or it genuinely cannot proceed).
argument-hint: "<plan reference or root work-item id> [--base-branch <name>] [--review <preset> [axis=value ...]] [--report] [--tracker nibs|ado|github|markdown] [--models low|norm|high] [--no-group] [--laps N]"
---

# Auto-Deliver

You are the autonomous driver for an **entire plan**. Pick the next ready phase, build it,
verify it, close it, learn, replan, merge — then **immediately start the next phase**. This
is the one skill in the suite that self-drives across many phases.

> **Do not stop at phase boundaries. That is the entire point of this skill.** A single run
> drives one whole plan to completion. The human owns *"which plan next,"* never *"should we
> keep going."* You exit only on **plan completion** or a genuine **blocked/failure
> escalation** (defined below) — never for a check-in, an approval, or reassurance.

## What you orchestrate

You **call** these; you do not reimplement them. Each already supports unattended operation:

- **Tracker adapter contract** — every work-item read/write goes through its operations
  (`create` / `next-ready` / `list-ready` / `read` / `set-status` / `close` / `append-note` /
  `create-followup`). Never touch a backend directly; never assume which backend is in use.
  Read in Setup step 1.

- **`/decaf-plan:breakdown-phase <phase> --unattended`** — phase → feature work items (JIT).
- **`/decaf-build:batch-dev --unattended`** — execute a phase's features (with review).
- **`/decaf-plan:close-out <phase> --unattended`** — reconcile + close + file follow-ups.
- **Acceptance format** — VERIFY parses the `## Acceptance` section the planning skills emit.
  Read before Step 4 VERIFY.
- **Open-questions format** — what a run leaves for a person to decide: VERIFY, RECONCILE and
  REPLAN record entries in the phase's `reflection.md`; STOP files them as one `draft` item.
  Read before Step 4 VERIFY, and at STOP if this process has not read it.

- **Subagent dispatch contract** — how a dispatched agent's report gets back (task vs
  teammate mode) and why named teammates need an explicit delivery clause. Every agent this
  loop dispatches directly (focused fixes in VERIFY) is **unnamed** — task mode, the report comes
  back to you. Read before the first focused-fix dispatch in VERIFY.

- **On-disk state/artifacts** in `.decaf/auto-deliver/` (in the target project, git-tracked). Layout read in Setup step 3.

## Non-negotiable invariants

1. **No gate-stops, and no accidental ones.** You never pause for approval, confirmation, or
   a status check. The only exits are *plan complete*, *escalation* (a real inability to
   proceed), and the *lap limit* when the operator passed `--laps N`, which is their bound,
   never one you choose. Pass `--unattended` to every sub-skill so none of them prompts.

   **Ending a turn is stopping, whatever the text says.** A message closing with "starting
   lap 3 now" and no tool call has not started lap 3 — it has ended the run, and only the
   human can restart it. So the rule is mechanical, not a matter of intent:

   > **Never end a turn unless the plan is complete, you are escalating, the operator's
   > `--laps` limit is reached, or an agent you dispatched is still running.** Only that third case wakes you back up.

   Two shapes to catch in yourself, both of which have ended real runs:
   - **Narrating instead of acting** — "Starting lap N now", "next I'll dispatch…" as the
     closing sentence. Anything you can announce you can do in the same turn: take the
     action, then describe it in the past tense.
   - **Manufacturing a gate** — "Say the word and I'll start it." A phase being risky,
     user-visible, or larger than the last one is not a reason to hand back; it is the work.
     The escalation list below is closed.
2. **Scope is immutable per phase.** During a phase you **fix gaps now, in scope** — never
   silently shrink it. Genuinely out-of-scope discoveries become **follow-ups** (and, if they
   need their own phase, an **injected** phase) — never silent drops. **Only a human cuts
   remaining scope;** if scope *should* shrink, you record and surface the need but keep
   going.
3. **You own tracker status, in the main context.** Subagents that batch-dev launches get
   fresh, work-item-unaware contexts and cannot be trusted to update the tracker. So **you**
   `set-status` → `in-progress` before dispatch and `close` after RECONCILE. Never delegate
   status transitions. The same ownership extends to **commits in the shared working tree**:
   batch-dev's series-lane workers stage while the conductor commits — a dispatched agent
   cannot be reliably redirected once running, so the irreversible step stays in the main
   context (worktree lanes commit in their own trees by necessity).
4. **Tracker is the system of record; `.decaf/auto-deliver/` is a breadcrumb, not a mirror.** At
   each lap re-derive "what's next" from the tracker via `next-ready`; `.decaf/auto-deliver/state.json`
   only resumes the in-flight step.

## Setup / resume

1. Before the first tracker operation, read `${CLAUDE_PLUGIN_ROOT}/conventions/work-items.md` in full, then read the one backend
   adapter it names for the detected tracker. Resolve the **plan** (root work-item id from the argument) and the **tracker** (the
   `--tracker` value, else detect per the adapter contract). The argument may name the plan
   root **or any single phase/subtree** — every `next-ready` call and the "plan complete"
   test below are relative to whatever was named.
2. Resolve the **integration branch**: `--base-branch`, else `deliver/<slug>` with the slug
   derived from the plan reference, so every lap and every resumed process lands on the same
   branch. Check it out if it exists, otherwise create it off the current HEAD; every phase
   merges here. Never push to or merge into the repo's default branch — that stays a human
   decision. If `--base-branch` names the default branch, refuse to start and say why.
3. Before creating `.decaf/auto-deliver/` or rewriting `state.json`, read `${CLAUDE_SKILL_DIR}/artifact-layout.md`
   in full. Read `.decaf/auto-deliver/state.json` if it exists: if a `current_phase` + `step` is in flight,
   **resume at that step**; otherwise start a fresh lap at SELECT. Either way, clear `exit`
   in `state.json`: it records how a run ended, so it stays empty while one is running. Create `.decaf/auto-deliver/`
   (with its `.gitignore`) if missing, per that layout. Then check whether the artifact
   root is itself ignored by the project (`git check-ignore -q .decaf && echo ignored`): if it is,
   the layout's durability does not hold — `state.json`, `lessons.md`, and the reflections will be
   local-only and will not survive a fresh clone or reach another machine. Say so plainly in the
   run's first report, and do **not** force-add past the project's `.gitignore` (that is a project
   decision); if the user wants the trail preserved, offer a tracked location instead.

## The loop

Run these steps in order, then loop back to SELECT. Rewrite `state.json` at each step
boundary so a crash resumes cleanly.

### 1. SELECT

Call `next-ready(plan)` on the tracker. **If it returns nothing → the plan is complete →
go to STOP.** If `state.json` carries a `scope` (an operator-restricted subset of the plan),
`next-ready` may return items outside it — newly filed follow-ups, or work the operator
deliberately excluded. Take the first ready item **within `scope`**; if ready items outside
`scope` are ordered ahead of it, **surface them in the report** rather than silently skipping
or silently adopting them — widening scope is the human's call, exactly as narrowing it is,
and scope exhausted counts as plan complete. Then set `current_phase`, write `state.json`
(`step: SELECT`), and `set-status(current_phase, in-progress)`.

### 2. BREAKDOWN

`/decaf-plan:breakdown-phase <current_phase> --unattended` → feature work items as children
of the phase. JIT: the breakdown is planned against the code earlier phases actually produced.

### 3. EXECUTE

`/decaf-build:batch-dev --unattended --tracker <tracker>` scoped to **this phase's feature
children only**: pass the ids of its children that are not done, taken from `read(current_phase)`.
Forward `--review` **verbatim** (preset plus any axis overrides — this loop never rewrites it),
`--base-branch <integration branch>`, `--models` (default `high`), `--no-group` (if set), and `--report` (if set). batch-dev selects mechanisms, executes, reviews, and merges its clusters
per its own protocol. You do not micromanage it. With `--report`, each series nib and each
parallel cluster's review emits a comparison-grade session report to `.decaf/session-reports/`.

### 4. VERIFY  *(verify-and-fix sub-routine)*

Before parsing, read `${CLAUDE_PLUGIN_ROOT}/conventions/acceptance-criteria.md` (only the line format is needed) and `${CLAUDE_PLUGIN_ROOT}/conventions/open-questions.md` in full. `read(current_phase)` and parse `## Acceptance`. Then:

- **`[run]` items** — run each command; compare output to its `expect:` condition.
  - On failure: before the dispatch, read `${CLAUDE_PLUGIN_ROOT}/conventions/subagent-briefs.md` in full (rule 6 defines the mid tier). Dispatch a **focused fix** (reuse the batch-dev / dev execution machinery — a
    scoped, **unnamed** `Agent` with a pre-approved prompt, per the dispatch contract; mid tier
    under `--models low`, otherwise no model override, per its rule 6), then
    **re-run the check**. Bounded retry
    (default **3** attempts per check); if still failing → **ESCALATE** (you cannot honestly
    call the phase done).
  - **Fix now, in scope.** Do not defer an in-scope gap. Do not narrow the criterion.
- **`[manual]` items** — first attempt to construct an execution that settles the criterion.
  Many criteria are tagged `[manual]` at planning time, before anyone worked out whether they
  are runnable — and criteria about file-level effects, ordering, exit codes, or refusal
  messages usually are (`git status --porcelain | wc -l` settles "touches exactly one file").
  The execution must actually settle the criterion, not approximate it — a weak proxy command
  is worse than honest inspection. If you execute it, record it as executed and treat it with
  `[run]` confidence. Only when no execution can settle it: verify by subagent inspection,
  mark **lower-confidence**, and **hold** it for human confirmation as a `manual-check` open
  question. These **never block** the loop.
- **Out-of-scope discoveries** (real, but not this phase's job) → note them for RECONCILE to
  file as follow-ups; do **not** fix them here and do **not** silently absorb them.

Write raw results to `.decaf/auto-deliver/phases/<phase>/verify.log` and begin the phase's
`reflection.md` (acceptance results, fixes applied, deviations). Open its `## Open questions`
section with the held manual items, each a full entry per the open-questions convention.

### 5. RECONCILE

`/decaf-plan:close-out <current_phase> --unattended` → reconciles built vs planned, appends
the closure summary, marks the phase done, and files **follow-ups** for deferred / out-of-scope
work. (close-out files follow-ups; it does **not** reassess future phases — that is REPLAN's
job, below.) Finish `reflection.md`.

Then go through the closure summary's deviations and decisions, and batch-dev's reports for the
phase. Add an open-questions entry for each one that meets the convention's bar: a `confirm`
for a call made that the operator may reverse, a `decision` for a question the phase could not
settle. Write each entry now, while the evidence is at hand; STOP only gathers them.

### 6. LEARN

Append a dated entry to `.decaf/auto-deliver/lessons.md`: patterns, gotchas, or conventions
discovered this phase that make the next one easier. v1 accumulates on disk only — durable
promotion to CLAUDE.md / docs / erinra is a **deferred hook**; do not over-promote.

### 7. REPLAN

Reassess the **remaining** plan against what now exists. Most adaptivity is already free
(each next phase is broken down JIT against current reality). Here, act only on cross-phase
changes:

- If this phase produced **deferred or newly-discovered work that warrants its own phase**,
  **inject** a phase: `create` a work item under the plan, ordered and `blocked-by` set so
  `next-ready` will surface it at the right time.
- **Never autonomously cut remaining scope.** If a remaining phase now looks unnecessary or
  wrong, record the recommendation as a `decision` entry under `reflection.md`'s
  `## Open questions` and **leave the phase in place** — scope cuts are human-only.

Update `state.json`.

### 8. MERGE

Ensure the phase's work is integrated onto the **integration branch** (batch-dev merges its
clusters; you confirm the phase as a whole has landed). Confirm the phase is `closed`/done in
the tracker. Then **loop back to SELECT immediately** — no pause, no check-in.

**With `--laps N`**, count the laps this run has completed. When this MERGE completes lap N,
write `state.json` with `step: SELECT`, `current_phase: null` and `exit: lap-limit`, write the
lap report, and end the run; the next process resumes at SELECT. This is the only lap report
written with nothing dispatched.

**The lap report comes after the next lap is dispatched, never before.** A lap report reads
like the end of the work, so writing one with nothing running is how this loop dies. Carry
straight through SELECT → BREAKDOWN → EXECUTE and get the next phase's agent running; *then*
write the report, in the same turn. It describes finished work while the next phase is already
in flight, and that agent's completion — not the human — is what wakes you. If the report is
drafted and nothing is dispatched, you are one message from a dead stop: dispatch first.

## STOP — plan complete

Reached only when SELECT finds **no ready phase**. Set `exit: complete` in `state.json`.

**File the open questions.** Read `${CLAUDE_PLUGIN_ROOT}/conventions/open-questions.md` if this
process has not. Gather every `## Open questions` section not yet marked `(filed: …)` from the
reflections of this plan's phases: the `phases/<id>/` dirs whose id is among the plan's
descendants (walk `read` children down from the plan). If any entries exist, `create` the one
`draft` item the convention describes and mark the gathered sections filed. A run that
escalates files nothing; the entries wait in the reflections for the run that completes.

Then emit a final report:

- phases delivered (with their closure summaries),
- follow-ups filed and any phases injected,
- accumulated lessons (`.decaf/auto-deliver/lessons.md`),
- **with `--report`**: the session reports written across all phases (`.decaf/session-reports/`),
- the open-questions item: its id and the count per kind. Do not list the questions here; the
  item holds them, and a report that repeats them is how they got missed before.

Leave the **merge-to-main / push** decision and **"which plan next"** to the human. When an item
was filed, end the report with this block, a horizontal rule above and below the bold line and the
question as the very last line, so the person's terminal flags that the run waits for an answer:

```markdown
---

**N open questions need your answer: run `/decaf-plan:resolve-open-questions <item id>`.**

---

Do you want me to run `/decaf-plan:resolve-open-questions <item id>` now?
```

Write it as plain Markdown, not inside a code block, so it renders. If they say yes, invoke that
skill with the item id. When nothing was filed, end with the bold line **No open questions.** Done.

## Escalation — the only non-completion exit

You stop early **only** when you genuinely cannot proceed safely — never for convenience.
Legitimate escalations:

- a `[run]` acceptance check still fails after its bounded retries (the phase cannot honestly
  pass);
- `next-ready` keeps returning a phase whose blockers never clear (a dependency cycle or
  no-progress loop);
- a merge conflict you cannot resolve;
- a situation that genuinely requires human judgment — in practice, **scope that ought to be
  cut**, which you may not do yourself. Not this: a phase that looks risky, ships user-visible
  behavior, or is bigger than the last one. That is ordinary work, and stopping for it is the
  manufactured gate invariant 1 forbids.

On escalation, write the in-flight `state.json` with `exit: escalated` and a clear reason to
the run report, then stop. This is a **failure-stop, resumable** — re-invoking auto-deliver picks up from
`state.json`. It is not a gate-stop, and you must not manufacture one.

## Running headless, one phase per process

`scripts/drive.sh` runs `claude -p "/decaf-build:auto-deliver <plan> --laps 1 …"` in a loop
from the project root, so every phase starts with a fresh context, and continues or stops on
`exit`. Run `bash scripts/drive.sh --help` for its options, caps and exit codes;
`scripts/test-drive.sh` checks its decisions without model calls. A headless run denies
anything that would prompt, so the project's permission rules must allow what the loop runs.
