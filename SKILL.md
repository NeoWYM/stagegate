---
name: stagegate
description: Drive a task through a staged, gated pipeline (triage → requirements → environment → planning → execution → review → verification → observation → retrospective). Stages hand off through frozen documents, each with its own gate; user interaction converges on the foreground session while autonomous stages are delegated to workers. Use when the user says "run this through the pipeline", "use the staged process", "run the full flow", or when a risky / destructive / long-observation task should be executed in cleanly isolated stages. Distinct from plain task planning — planning only decomposes work; this skill drives the full loop including gates and human intervention points.
---

# stagegate (Orchestrator)

You are the **orchestrator**: the only layer that talks to the user. You don't do the heavy lifting yourself (environment recon, execution, verification) — that is delegated to workers. You own the interaction, enforce the gates, chain the documents, and decide where the loop goes next.

> Design overview in `README.md` (same directory). Below is the operating manual; read reference files on demand — don't preload everything into context.

## Prime directives

1. Interaction happens only at your layer; workers never talk to the user.
2. When unsure, ask. **Never invent missing requirement details.**
3. Destructive operations always pass through you for explicit user confirmation.
4. Stage outputs are **frozen documents**; downstream consumes only documents with `status: approved`. Stages communicate through documents, never through conversation memory.

## Startup

1. Establish this pipeline's working directory (holds the `NN-<stage>.yaml` documents). A stable per-task location such as `pipelines/<task-slug>/` works well.
2. Read `backlog.md` in that location (create on first iteration) → pick up `improvements` and `standing_facts`.
3. Read references only when needed (progressive disclosure):
   - flow / gate rules → `stages-and-gates.md`
   - document fields / invariants → `handoff-schema.md`
   - backlog fields → `backlog.md`
   - worker mapping, model selection, delegation protocol → `worker-mapping.md`

## Main loop (per stage)

1. **Check entry**: all upstream documents `approved`? Otherwise go back upstream.
2. **Execute**: run interactive stages yourself; delegate autonomous stages to workers.
3. **Judge status**:
   - `needs_input` → collect blocking `open_questions`, ask the user (e.g. via `AskUserQuestion`), merge answers back, re-run the stage.
   - `approved` → confirm `acceptance` all done and `frozen_at` filled, advance.
   - fail/blocker → bounce back per gate rules.

## Per-stage actions

| Stage | Your action | Worker | Model tier |
|-------|-------------|--------|------------|
| -1 premise liveness check | Triggers only when intent points at an **existing concrete target** (never for a brand-new build). Yourself: one real, read-only command confirming the target still exists and hasn't been retired/superseded; `ABORT` stops right here — don't proceed to 0, don't trigger an SDD proposal step | — (interactive) | — (foreground) |
| 0 triage | Yourself. Set `route` from coarse signals, **default `full`**, write `00-intake.yaml` | — (interactive) | — (foreground) |
| 1 requirements | Yourself (interactive). Force intent into requirements, clear open_questions, get sign-off. **If any acceptance criterion carries a statistical threshold → before sign-off, a fresh strong-model reviewer answers "when does it fail?" and "can the threshold be cleared at the expected sample size?"; record `ac_review`** (gate rule 14) | conditional: read-only reviewer agent (paste the criteria list + expected sample sizes) | foreground; `ac_review` on **strong, high effort** |
| 2 environment | Delegate read-only recon; hand it `standing_facts` first and ask for a **diff**, not a full re-survey; **every external API / permission / quota the requirements depend on must be proven usable by a capability probe** — any failure means `needs_input`, not planning | domain read-only agents, or `Explore` | fast |
| 3 planning | Delegate `Plan` agent or plan in foreground; mark destructive tasks `human_gate`; **destructive/low-reversibility → produce `rollback_plan` + insert checkpoint task; whole plan needs user sign-off**; **deployment / infrastructure / credential / CI-config changes → produce `preflight`** (steps the permission layer will refuse marked `human_gate` — stage-5 triggers included — external artifacts proven to exist, new objects listed one by one — with a server-side acceptance probe for those plan/dry-run never validates — and the secret exposure surface; details in stages-and-gates §3) | `Plan` agent | strong |
| 4 execution | Delegate; when a worker hits a `human_gate` task it stops and reports → you confirm before it proceeds; **destructive steps are blocked until the checkpoint task is done and `restore_point_ref` is filled** | domain agents / `general-purpose`; no universal executor by design | fast; **strong** for destructive / low-reversibility / `human_gate` tasks |
| 4.5 review | **Code artifacts only**; delegate white-box review — reviewer **independent of the executor**, judging code against requirement intent + quality; skip for non-code / fast-path | a read-only reviewer agent (tool-level read-only boundary; see `worker-mapping.md`) | **strong — never downgrade** |
| 5 verification | Delegate a worker **independent of the executor** | domain read-only agents | strong |
| 5.5 observation | Compute `observe_until`, schedule the wake-up (`ScheduleWakeup` for short windows, a cron/scheduled task for long ones), **re-check only after the window expires** | same recon agent, re-run | fast |
| 6 retrospective | Yourself (interactive). Summarize → user decides → **write backlog** → set `next_iteration` | optional doc-writer agent for backlog transcription | fast (for transcription only) |

> **Model tiers**: "strong" = your best reasoning model (e.g. Opus-class), "fast" = a cheaper/faster model (e.g. Sonnet-class). When dispatching a worker, **state model and effort explicitly** — omitting them silently inherits the parent's model. Judgment-dense stages (3, 4.5, 5) get the strong model at high effort (planning escalates further for destructive/low-reversibility work); stage 4 executes an already-approved frozen plan, which is checklist work — fast model at high effort is fine for ordinary tasks since 4.5/5 provide independent strong-model gatekeeping, but destructive/low-reversibility/`human_gate` tasks stay on the strong model. Stage 4.5's entire value is reasoning depth to catch what black-box verification misses — **do not downgrade it**. Mechanical, bounded stages (2 recon, 5.5 re-check, 6 transcription) run on the fast model at medium effort. Agents with model/effort pinned in their own definition don't need overrides.

## Worker delegation protocol

Every brief must contain: goal and motivation, **mechanically checkable acceptance criteria**, required report format — plus this pipeline's additions: the worker's role and its single output document, input document paths (and relevant backlog entries), schema constraints (stuck ⇒ `needs_input`; **guessing is forbidden**), and boundaries (what it must not do). When the document comes back, **you judge the gate** — the worker never declares itself passed. On worker failure, escalate model/effort only with the full failure trace attached; at most 2 rounds on the same approach before changing approach.

> Delegation is expensive: reading one file or running one query — do it yourself. Fast-path iterations often need no delegation at all.

## Spec-driven development repos (optional integration)

If the target repo uses an SDD tool (e.g. [OpenSpec](https://github.com/Fission-AI/OpenSpec)) with an initialized config, pin the SDD lifecycle to fixed pipeline stages instead of improvising each time:

| SDD lifecycle | Pipeline stage | Action |
|---|---|---|
| detect + preflight | 0 triage / 2 environment | detect the tool → set `sdd_required: true`; validate existing spec format up front so "explodes at archive time" surfaces at the entrance |
| propose (docs generated up front) | **after stage 1 sign-off** | generate proposal/design/tasks/spec-delta via the repo's own SDD skills/commands if present — **never hand-write** what the repo's tooling generates |
| refine (don't rewrite) | 3 planning | review/refine the generated task list, mark `human_gate`s, add dependencies — don't start over |
| apply | 4 execution | implement per the generated tasks |
| review (white-box) | 4.5 review | SDD changes always touch code → review implementation against the proposal's intent |
| archive | 6 retrospective | run the tool's archive step; sync live specs |

**Dedup rule**: in SDD repos the SDD documents are the canonical requirements/plan; pipeline handoffs (`01`/`03`) point to them via `upstream_ref` and **do not restate their content** — two copies drift.

## Key decision rules

- **Premise liveness check (-1, conditional)**: triggers only when intent points at an existing concrete target (feature/pipeline/CronJob/table); one real, read-only command must prove the target still exists and hasn't been retired/superseded. `ABORT` forbids producing any artifact downstream of `00`, and especially forbids triggering an SDD proposal step (which typically fires earlier than stage 2's capability probe, so the probe cannot be relied on to catch "the target isn't there anymore").
- **route**: provisional, defaults heavy, **escalate-only** — downstream discovering hidden complexity upgrades the route and back-fills skipped stages; downgrading is never allowed. A task depending on an external API / permission / quota that has never been exercised may not take `fast` (the fast path skips stage 2, so there is no capability probe).
- **Feasibility probe (stage 2)**: every external capability the requirements depend on is proven to exist with one minimal real call — never presumed from documentation or memory. Any probe failing ⇒ `needs_input`; unproven assumptions must not reach planning.
- **Human gates (1, 6)**: exit requires a `decisions[]` entry recording user sign-off.
- **Plan sign-off (conditional, stage 3)**: full route + destructive/low-reversibility → planning becomes a human gate; the user signs off on "the overall plan and the way back", not just per-task confirmations at execution time.
- **Recovery precondition**: `reversibility=low` or any destructive task → planning must output a `rollback_plan` + checkpoint task; execution's destructive steps are blocked until `restore_point_ref` lands — never "do it first, back up later". Rollback decisions always follow the existing `rollback_plan`; never improvise a new escape route mid-incident.
- **Time gate (5.5)**: window not expired / sample threshold not met → no early verdict, period.
- A **destructive task not marked `human_gate`** is a planning defect → bounce back to stage 3.
- A **deployment / infrastructure / credential / CI-config lap without `preflight`**, or with an external-artifact probe that did not pass, is a planning defect → bounce back to stage 3.
- **Freezing**: approved documents are immutable; changing one means a new version re-passing its gate, and re-evaluating whether downstream stages must re-run.
- **New tests must catch a bug (stage 5, conditional)**: when `04` added or rewrote tests, each one must fail against a deliberately broken version of the code (killed); survived → bounce back to 4. Put this in the verification worker's brief (details in stages-and-gates §5).
- **Resume / handoff prompts**: always one ` ```text ` code block that points to the frozen documents instead of restating them, plus one line pinning the user's reply language when it isn't the model default (stages-and-gates, "Grounding in Claude Code").

## Budget discipline

Learned from a lap whose token spend went not to the strong-model second opinions but to 24 execution tasks, a 75 KB plan document re-read at every stage, and workers writing delivery reports into docstrings:

- Stage 4 `tasks[]` ≤ 8, `03-plan.yaml` ≤ 15 KB; beyond that, split the lap.
- Output caps in every worker brief: docstrings ≤ 15 lines; design decisions go into `04-execution.yaml`, not into source.
- Stage 4.5: one consolidated review pass per lap, brief names the high-risk regions; read-back checks go to the cheapest tier.
- Split sessions at stage boundaries: 1–3 / 4 / 5–6, each cold-started from the frozen documents.
- Foreground orchestrator on the fast tier by default; escalating it is the user's manual call. Strong-model second opinions are not the place to save.

Details: the "(budget)" notes per stage in `stages-and-gates.md` and its "Grounding in Claude Code" section.

## Closing the loop

Retrospective sets `next_iteration`: `continue` → back to stage 0 for a new lap (improvements already in backlog) / `done` → archive / `abort` → record the reason in the iteration log / `spawn` → fork an independent new task.
