<!--
Hard cap: 200 lines, this comment block included. If it doesn't fit, the
task splits — this is a forcing function, not a formality. Before proposing
this plan for approval, count the lines.

Two layers here, per the writing mandate
(core/templates/writing-mandate.md): the prose sections (gist, risks,
latitude, steps, how we'll know) are the human review surface — plain
language, headline first, everything material present, nothing pushed
below its section's first line. The `<!-- MACHINE: ... -->`-fenced
sections are read verbatim by a script or a skill's own deterministic
instructions, not by a human skimming — don't reformat what's inside a
fence, and don't let the fenced content and the prose above it disagree
about which files or decisions are in play.

**Only `## Predicted touch` is read by a real script**
(`core/scripts/conformance`, plain `awk`): a line matching
`^## Predicted touch` opens capture, each following `^- ` line is kept
(with the leading `- ` and anything from the first ` — ` onward
stripped), capture closes at the next `^## ` heading or EOF. That heading
text and single-dash-space bullet form must appear byte-for-byte inside
the fence — see the fenced block below.

**`## Grounds on decisions` is read by `/task` and `/finalize`'s own instructions**, not a compiled
parser — but the heading text and bullet grammar are just as load-
bearing, because those skills fail silently and partially on a
malformed section, never loudly the way a script would. Keep them exact.

-->

# Plan: `<task-id>` — <title in plain words>

<!-- MACHINE: header -->
task: <task-id>   class: <0|1|2>   milestone: <id|none>
grounding: research `<research sha>` (`work/<task-id>/research.md`)<if this plan grounds on any docs/decisions/ record, add>, decisions <D-id, D-id, ...>
<!-- /MACHINE -->

## The gist

<!-- One sentence: what this task makes true that isn't true now. Then two
     to five sentences, plain words, no jargon beyond real code names: what
     changes, where, and the shape of the approach. If there were real
     alternatives, name the one rejected and why in one line — this is not
     a design-doc comparison. A reader who stops here knows what they're
     approving. -->

## What could go wrong

<!-- The two or three real risks, in human terms — the thing the research
     flagged, the invariant being edged, the blast radius. Not boilerplate:
     "edge cases may exist" is not a risk, it's a non-statement (see the
     writing mandate). If the honest answer is "little", say that in one
     line and stop. -->

## What I'll decide alone vs. stop and ask

<!-- Every kind of decision this task might hit, sorted into exactly one
     of the three tiers below. Each list's parenthetical
     keyword is the literal `- Tier:` value `deviations.md` records against
     it (core/templates/deviations.md) — keep the keyword even though the
     heading text around it is free prose, so a real deviation can always
     be traced back to the tier that predicted it. Halt is not negotiable
     regardless of what's written here: schema, public contracts, new
     dependencies, auth logic, and anything matching a protected-path glob
     always halt — the hooks enforce the file-level cases independent of
     this list. -->

**I'll just do** (`decide-alone`):
- Naming, private structure, test organization

**I'll do and note** (`record-and-proceed`):
- Unanticipated but inside declared boundaries — logged to `deviations.md`,
  then I keep going

**I'll stop and ask before** (`halt`):
- Schema, public contracts, new dependencies, auth logic, protected paths

## Steps

<!-- Each step: what changes, and the acceptance check that proves it did —
     a command, a test name, an observable behavior. A step without a
     checkable acceptance criterion is not a step, it's a hope. -->

1. <what> — **acceptance:** <check>
2. <what> — **acceptance:** <check>

<!-- MACHINE: predicted-touch -->
## Predicted touch

<!-- Every file expected to change. This is what conformance.md scores
     against the real diff after implementation — a low score means this
     list was wrong, which means research or planning missed something.
     Be concrete; "various files in lib/" is not a predicted-touch entry.
     Write the bare path, no backticks/code-fencing around it — conformance
     compares this string byte-for-byte against real `git diff` output,
     which is never backtick-wrapped; a Markdown-formatted path silently
     scores as a miss even when the file matches (caught for real during
     this patch's own demonstration re-render). -->

- <path/to/file1> — <why>
- <path/to/file2> — <why>
<!-- /MACHINE -->

<!-- MACHINE: content-sources -->
## Content sources

<!-- REQUIRED only when Predicted touch includes a UI path
     (.spine/ui-paths.conf) or a content path (.spine/ui-content-paths.conf:
     fixtures, seed data, copy). Omit the whole fence otherwise.
     One line per block of user-visible copy or numbers, or per content
     file, saying where it comes from:
       - <block or file> — source: <path>[#anchor]    a real repo file, normally
                                                       docs/ui/screens/<id>.json
                                                       or its screenshot
       - <block or file> — source: human — <note>     the human supplied it when asked
       - <block or file> — source: none               nobody has said: STOP AND ASK
     Every fixture/content file in Predicted touch must start an entry.
     Every cited path must also be in research.md's `files:` header.
     Checked by core/scripts/content-sources-check; a `none` (or any other
     violation) means this plan is not presented for approval yet. Never
     invent content and cite it to "the design" — if the spec and
     screenshots don't define it, that is a `none`. -->

- <apps/web/src/.../x.fixtures.ts> — source: <docs/ui/screens/<id>.json#content>
<!-- /MACHINE -->

## How we'll know it worked

<!-- One short paragraph: what the floor, the adversaries, and (if
     applicable) smoke will demonstrate. Then, plainly, anything
     verification cannot show this time — name the absent capability, per
     `.spine/capabilities.json`'s own reason, not something discovered
     later and quietly absorbed. -->

<!-- The two sections below are appendices, not part of the human review
     narrative above — omit each entirely (not left empty) when it doesn't
     apply, per this file's own header comment. -->

<!-- MACHINE: grounds-on-decisions -->
## Grounds on decisions

<!-- Optional — omit this whole section if this plan doesn't cite any
     docs/decisions/ record. /finalize reads this to know which decisions to
     append this task's real implementing paths onto and flip
     adopted -> implemented. -->

- D-<seq> — <why this plan grounds on it>
<!-- /MACHINE -->

<!-- MACHINE: resolves-known-gaps -->
## Resolves known gaps

<!-- Optional — omit this whole section if this plan doesn't close out any
     entry from work/<milestone-id>/milestone.md's own `## Known gaps for
     future member tasks`. Only for a milestone member task (`--milestone
     <id>` given). /finalize reads this to know which gap-<n> fenced entries to
     remove from milestone.md once this task's diff has actually shipped —
     never inferred from prose, only from this explicit citation ("no
     implicit resolution"). Citing a gap here that this plan's own `## The
     gist` doesn't actually address is caught the same way an unfounded
     `## Grounds on decisions` citation would be — at human plan review,
     not mechanically. -->

- gap-<n> — <how this plan's approach closes it>
<!-- /MACHINE -->

<!-- MACHINE: closes-milestone-gap -->
## Closes milestone gap

<!-- Optional — omit this whole section entirely unless this task was
     *not* created with `--milestone <id>` (i.e. `work/<task-id>/milestone`
     is unset going into this plan) and this plan's own scope is required
     to make some existing milestone's `## Done-definition` true, despite
     not being one of that milestone's listed `## Member tasks` — e.g. a
     gap a prior member task's own briefing.md flagged as still open. Never
     used for a task already created with `--milestone` — that task is
     already a listed member, this section would be redundant by
     construction.

     Presence of this section is the mechanical trigger `/task` acts on at
     plan-approval time: it resolves `work/<id>/milestone.md`, appends a
     new numbered entry to `## Member tasks` with this task's own real id
     (no `TBD` — the task already exists) and a one-line description drawn
     from `## The gist`, and writes `work/<task-id>/milestone` = `<id>` —
     the same splice `--milestone <id>` would have produced at classify
     time, just arriving after the fact so `/finalize`'s §3a/3b/3c milestone
     bookkeeping engages for this task instead of silently never firing.
     A milestone named here that this section doesn't actually explain
     how the plan closes is a plan-quality problem for human review to
     catch, same as an unfounded `## Grounds on decisions` citation — not
     something `/task` verifies semantically. -->

- <milestone-id> — <what gap this closes and why it isn't one of that
  milestone's listed member tasks>
<!-- /MACHINE -->
