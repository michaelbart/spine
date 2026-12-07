---
name: design
description: The design stage — a facilitated, interactive session that turns a confirmed charter into foundational decisions, a walking-skeleton milestone, and a reviewed stopping point before any feature code exists. Run after /bootstrap on greenfield; may also run on brownfield to make implicit architecture explicit (not exercised by this build). An optional --handoff feeds it an external design document — a product spec as extra grounding on a first run, or a supplementary design delivery to reconcile against decisions that already exist.
disable-model-invocation: true
argument-hint: [--project <path>] [--handoff <path>]
---

**Output rule:** the `<!-- touchpoint:... -->` lines in this skill are lint markers; never print them. Show the human only the `>` lines between them.

You are running `/design` against `--project <path>` from `$ARGUMENTS`
(default: current directory), plus an optional `--handoff <path>` (an
external design document — what it means depends on whether decisions
already exist, §0 below). Scripts at
`${CLAUDE_SKILL_DIR}/../../scripts/<name>`, templates at
`${CLAUDE_SKILL_DIR}/../../templates/<name>`, agents `falsifier`/`security`
in design mode (`core/agents/falsifier.md`/`security.md` §"Design-mode
mandate"). Hand `${CLAUDE_SKILL_DIR}/../../...` to the shell verbatim,
`../../` included — do **not** lexically collapse it to `.claude/`;
`.claude/skills/design` is a symlink into the spine core checkout, and
collapsing the text yields a nonexistent `.claude/scripts/...` path.

**This is a facilitated conversation, not a batch generation.** The human
is present for every foundational category below — you propose, they
decide. Do not write a decision record the human hasn't actually confirmed
just because a plausible answer occurred to you; that is exactly the
"eager architect" failure mode (more decisions reads as more thorough, it
isn't) this skill exists to avoid.

## 0. Preflight

`.spine/capabilities.json` and `docs/charter.md` must both already exist
(from `/bootstrap`) — if either is missing, stop and say so; `/design`
is not an install mechanism. If `docs/charter.md` still reads `DRAFT`, tell
the human plainly that grounding decisions on an unconfirmed charter means
those decisions may need revisiting the moment the charter is — ask
whether to pause here and confirm the charter first (recommended) or
proceed anyway with that risk stated. Don't silently proceed as if the
charter were final.

If `docs/decisions/D-*.md` already exist, this is a resumed or re-run
design session, not a first one — say so, show what's already decided, and
treat each category below as "confirm or revise," not a cold re-interview.

**`--handoff <path>` branches on this same check.** If given and
`docs/decisions/D-*.md` do **not** yet exist, this is a first run with
extra grounding — read the handoff now alongside the charter, per §1's own
note, and continue through §§1–8 exactly as below. If given and decisions
**do** already exist, skip §§1–4 and §7 entirely — go to **"Handoff
re-entry mode"** below instead, then converge at §5. (`--handoff` with no
prior decisions and no charter yet is the one combination that can't
happen — `/design` still requires `docs/charter.md` above regardless.)

**If `--handoff` was *not* given, check for `docs/product-spec.md` before
proceeding without one.** `/bootstrap`'s own install note tells engineers
to save a product spec or design handoff there; if it exists, this session
almost certainly should be grounded on it. Ask plainly: *"`docs/
product-spec.md` exists — use it as this session's `--handoff` grounding?"*
On yes, proceed exactly as `--handoff docs/product-spec.md` would (first
run or re-entry mode, per the branch above — whichever this actually is).
On no, proceed without it, but say so explicitly rather than silently
dropping a real document that was sitting right there — the same
never-silent standard the rest of this skill holds itself to. **If
`docs/product-spec.md` doesn't exist at all**, mention `/prompts
product-spec` as a way to generate one in a separate session before
continuing ungrounded — the human may still choose to proceed without one,
but say the option exists rather than silently assuming they already know
it does. Skip this whole check if `--handoff` was already given (nothing
to ask, it's already grounded).

## 1. Walk the six foundational categories

**(Skip this section through §4 entirely in handoff re-entry mode — see
"Handoff re-entry mode" below, then resume at §5.)**

**When `--handoff <path>` was given on a first run:** read `${CLAUDE_SKILL_DIR}/reference/handoff-intake.md` and follow it exactly before continuing.

For each of **state-management, persistence, module-boundaries,
error-handling, auth-model, repo-topology** (the same fixed six
`core/scripts/design-gate` checks — don't invent a seventh or rename one):
propose a concrete answer grounded in the charter (cite the charter line
it follows from), let the human confirm, revise, or defer it. A category
doesn't have to produce a decision — deferring it to `docs/decisions/
DEFERRED.md` (§3) is a legitimate, first-class outcome, not a fallback for
running out of time.

**When a category's answer turns on a visual or behavioral question that discussion cannot settle:** read `${CLAUDE_SKILL_DIR}/reference/prototype-escalation.md` and follow it exactly before continuing.

For each confirmed category, write `docs/decisions/D-<n>-<kebab-slug>.md`
from `${CLAUDE_SKILL_DIR}/../../templates/decision.md` (next id: one more
than the highest existing `docs/decisions/D-<n>-*.md`, or `1` if none
exist). Fill every required field: `Status: proposed` (never `adopted`
yet — that only happens after design review, §5), `Category` (exactly one
of the six), `Source: design session`, `Scope` (real globs — this is what
class escalation and future rules will consume, don't leave it vague),
`Alternatives rejected` with real reasons (required here, unlike the
`/finalize`-distilled path — if you can't name a real alternative that was
actually weighed, the category probably wasn't decided yet, just asserted).

## 2. Capability planning

The stack is itself a design decision by this point (repo-topology,
possibly module-boundaries, already answered §1) — finalize
`.spine/capabilities.json`'s planned statuses now, regardless of what
`/bootstrap`'s own Layer 3 left them as:

- **`typecheck`, `lint`, `secret-scan`, `dep-diff`** — these don't need
  real application behavior to check, only a real stack and structure,
  which §1 just confirmed. If any of the four is not already `implemented`
  (bootstrap may have left it `not-applicable` when there was nothing
  concrete to point at yet), generate its real adapter now
  (`core/ADAPTER-CONTRACT.md §2–4`) and run
  `${CLAUDE_SKILL_DIR}/../../scripts/adapter-conformance --all --project <project>`
  — do not mark it `implemented` unless conformance passes.
- **Every other capability** (`test`, `test-changed`, `clone-scan`,
  `callers`, `mutate`, `smoke-seed`, `smoke-run`, `smoke-golden`,
  `migrate-rehearse`) — mark `unavailable` with reason exactly `"no code
  yet — skeleton target"` unless a real reason from `/bootstrap` already
  says something more specific (an unavailable tool for this stack, not
  just "no code yet") — don't overwrite a real, specific reason with the
  generic skeleton-target one. These are milestone 0's job to flip, not
  this skill's.

## 3. `docs/decisions/DEFERRED.md`

For every foundational category from §1 that didn't produce a decision,
write an entry from `${CLAUDE_SKILL_DIR}/../../templates/DEFERRED.md`:
`Category` (exact match), `Item` (what's actually left open), `Trigger` (a
concrete, checkable event — "first task needing X decides this," never
"decide later"). **An empty file here, with every category already
decided in §1, is the correct outcome sometimes — don't manufacture a
deferred item to look thorough.** Conversely, a category with neither a
decision nor a real entry here fails the stopping rule (§6) by
construction; that's deliberate, not a bug to work around.

## 4. Milestone 0 — the walking skeleton

Write `work/M0/milestone.md` from
`${CLAUDE_SKILL_DIR}/../../templates/milestone.md`: the thinnest possible
end-to-end path through the topology just decided — real persistence, real
auth if the auth-model decision implies one, nothing else. Member tasks
listed as `TBD` (real task IDs get filled in once `/task --milestone M0`
creates them, §8's handoff, not here). **Capability targets table**:
`test`, `smoke-seed`, `smoke-run`, `smoke-golden`, each with its current
planned status from §2 (`unavailable (no code yet — skeleton target)` for
all four, typically, at this point) — the done-definition names these four
reaching `implemented` as what "done" means; don't write a done-definition
that's vaguer than that. Keep the `smoke-run` row's planned status starting
with `unavailable`, and `.spine/capabilities.json`'s `smoke-run` reason
containing "skeleton target" (§2 already writes it): `floor`'s M0 bootstrap
waiver of the Class 2 smoke hard gate (`core/ADAPTER-CONTRACT.md` §3.8) keys
on exactly those two declarations, and without them M0's first Class 2 task
cannot pass the floor before smoke exists.

## Handoff re-entry mode

**When `--handoff <path>` was given and `docs/decisions/D-*.md` already existed at §0:** read `${CLAUDE_SKILL_DIR}/reference/handoff-reentry-mode.md` and follow it exactly before continuing.

## 5. Design review

Run both adversaries in design mode, fresh `Agent` calls
(`subagent_type: falsifier` / `subagent_type: security`), delegation
message pointing at `docs/charter.md` and every `docs/decisions/D-*.md`
currently `proposed` — explicitly tell each agent "you are running in
design mode" (per their own frontmatter, this is not inferred). Write each
raw reply verbatim to `work/design/artifacts/<agent>-verdict-raw.json`
(handoff re-entry mode: the suffixed path named there instead), then:

```
${CLAUDE_SKILL_DIR}/../../scripts/verdict-filter \
  work/design/artifacts/<agent>-verdict-raw.json \
  --out work/design/artifacts/<agent>-verdict.json --project <project>
```

Write `work/design/design-review.md` (same spirit as `verify.md` — quotes
the filtered files, doesn't paraphrase them): each adversary's `attacked`
list, each kept verdict, the kept/dropped counts. **Count dropped verdicts
explicitly here** — a verdict `verdict-filter` dropped for citing a
decision id that doesn't resolve, or a quote that doesn't match, is itself
worth one line (it means an adversary's evidence discipline slipped, worth
noticing even though the verdict itself never reaches the human).

## 6. Resolve findings — the human's call, every time

For each kept verdict: present it to the human — but the verdict's own
claim/evidence text alone is not enough to present. A human triaging a
stream of these is not re-reading the whole charter and design-review.md
in parallel to reconstruct why a given finding matters; that
reconstruction is your job, not theirs. Every finding you present must
include, inline, in addition to the verdict itself:

- **Which charter guarantee is actually at stake** — the specific
  non-negotiable/hard-constraint line this finding threatens, quoted or
  closely paraphrased, not just "see docs/charter.md."
- **What breaks in practice if this stays as-is** — one concrete sentence:
  a specific user action or scenario and its bad outcome, not a repeat of
  the verdict's own abstract claim.

Present each finding with `AskUserQuestion`, in this form (per `core/templates/human-touchpoint.md`); the two bullets above are its
`Need to know`:

<!-- touchpoint:start -->
> **Deciding:** whether to change the design or keep it as is, for <the concern in plain words>. It's yours because the design review can flag a risk but only you decide whether it's worth changing the design.
> **Need to know:** The charter promises <the guarantee at stake>. If the design stays as it is, <one concrete scenario and its bad outcome>.
> **Recommend:** <Revise | Keep as designed> — <one-line reason>
> 1. **Revise the decision** — next: I write a replacement decision and mark the old one superseded; cost: <time>; undo: yes, records are append-only
> 2. **Keep it as designed** — next: I record your reason in the design review notes and move on; cost: the risk stays; undo: yes, you can revise later
> **Safe to ignore:** the reviewers' internal labels; they're in `design-review.md` if you want them.
<!-- touchpoint:end -->

Group related kept verdicts (e.g. a paired citation from the same
scenario, or two adversaries independently flagging the same gap from
different angles) into one presented finding rather than asking about
each verdict line in isolation — the human is resolving *findings*, and a
finding that took four verdict entries to state fully is still one
decision for them to make.

Two outcomes, both real, neither silent:

- **Revise** — amend the cited decision (supersede it — append-only, per
  `docs/decisions/decision.md`'s own lifecycle rules; never edit an
  existing record's content in place) or add/adjust a `DEFERRED.md` entry
  if the finding reveals the category wasn't actually decidable yet.
- **Recorded override** — the human disagrees with the verdict and wants
  to proceed as designed anyway. Do not force a revision. Append a
  `## Design review overrides` section to `work/design/design-review.md`
  (or this pass's own suffixed path, in handoff re-entry mode — see
  "Handoff re-entry mode" above) quoting the verdict and the human's
  stated reason — this is the same
  trust model `/finalize --bypass` already uses (loud, recorded, never
  silent), applied one tier earlier.

Only after every kept verdict has one of these two outcomes: flip every
`docs/decisions/D-*.md` still at `proposed` (that wasn't superseded during
revision) to `- Status: adopted`. This is the one and only place `/design`
flips that status — a `proposed` decision that never went through design
review must never become `adopted` by any other path.

## 7. Stopping rule

**(Handoff re-entry mode uses its own completion check instead — see
"Handoff re-entry mode" above. Don't run `design-gate` in that mode.)**

```
${CLAUDE_SKILL_DIR}/../../scripts/design-gate --project <project>
```

If it fails: fix the specific thing it names (an uncovered category, an
unplanned capability, milestone 0's capability-targets table, or too many
adopted decisions — the last one means splitting a decision that's really
several, or genuinely deferring some of it) and re-run. **Do not hand off
while this fails** — this is the mechanical version of "the skeleton-skip
anti-pattern must be impossible, not discouraged."

## 7.5. Write the design summary

Write `docs/design-summary.md` from
`${CLAUDE_SKILL_DIR}/../../templates/design-summary.md` — a plain-prose
walkthrough of the charter's shape plus every adopted decision, written
for a human engineer skimming once before their first milestone task, not
for grep or citation resolution. This is genuinely a different document
from `docs/decisions/D-*.md`: those are precise and machine-consumable
(decision-hash, verdict-filter citations); this one exists because a
human doesn't read eight of those start-to-end to get the gestalt of what
was decided. Don't paraphrase a decision's full record into this file —
one short paragraph per adopted decision (what it means practically, not
its Context/Alternatives-rejected text) ending in a `(see D-<n>)` pointer
back to the real record. Skip a foundational category entirely here if it
has no adopted decision, only a `DEFERRED.md` entry — list those under
this file's own "Open questions" section instead of padding the main
walkthrough. Regenerate this file (never hand-patch it) if a later
decision supersedes one it summarizes.

## 7.6. Regenerate the decision index

```
${CLAUDE_SKILL_DIR}/../../scripts/decision-index --project <project>
```

Every `D-*.md` this stage wrote or flipped to `adopted` in §6 must be
reflected in `docs/decisions/INDEX.md` before it's committed alongside
them — never let the index ship a stage behind the store it's supposed to
summarize. Mechanical, no review needed; see the script's own header for
why this is a triage aid, never a citation target.

## 8. Commit and hand off

**(Handoff re-entry mode uses its own commit and hand-off text instead —
see "Handoff re-entry mode" above. What follows is for a first run,
`--handoff`-grounded or not.)**

**When this run was `--handoff`-grounded:** read `${CLAUDE_SKILL_DIR}/reference/handoff-intake.md` and follow it exactly before continuing.

One commit — same untrailered, setup-shaped precedent `/bootstrap`'s own
install commit already uses (this is design-stage setup, not a task; there
is no `Spine-Task:` id to attach yet):

```
git add -A -- docs/charter.md docs/design-summary.md docs/decisions/ \
  work/M0/ work/design/ .spine/capabilities.json .spine/adapters/ \
  .spine/handoff-consumed-sha
git commit -m "spine: design stage — <n> decisions adopted, milestone 0 defined"
```

(`git add -A` already picks up `.spine/handoff-consumed-sha` if it was
just written; it's named explicitly here only for clarity, same as every
other path already listed.)

Tell the human: how many decisions were adopted (and the cap they're
against, from `design-gate`'s own output), what's in `DEFERRED.md` and
each item's trigger, point at `docs/design-summary.md` as the one-page
read before diving into decision records, and that
`/task <description> --milestone M0` is the next real command — the first
member task of the walking skeleton. This is a non-recurring event (new
touchpoints must not become recurring ones) — `/design` runs once per
project (or once per brownfield
adoption pass, not exercised by this build), never per task.
