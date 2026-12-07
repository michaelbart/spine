<!--
Referenced by /task's plan-writing step (core/skills/task/SKILL.md §3),
/finalize's briefing-writing step (core/skills/finalize/SKILL.md §4),
core/templates/plan.md, and core/templates/pr-description.md — edit here
when this needs to change, not in any of them; one place, referenced
everywhere else, never duplicated prose.
For the moments spine stops and asks the human, or reports at the end of a
phase, see core/templates/human-touchpoint.md instead.
-->

# Writing mandate — plan.md and briefing.md prose

1. **Bottom line first.** A reader who stops after a section's first
   sentence already has its real content, not a lead-in to it.
2. **Plain language.** Real code identifiers, file names, and command
   names are fine; jargon standing in for an explanation is not.
3. **Write for the least-context reader on the team** — a briefing is read
   by an engineer who wasn't in the task.
4. **Never bury a surprise below its section's first line.** If it's worth
   knowing and it's three sentences deep, move it to the first sentence.
5. **No stock phrases.** "Edge cases may exist," "further testing
   recommended," and their relatives say nothing. Name the real risk, or
   say "little" and stop.
6. **Prose and machine-fenced sections must agree.** Don't let "the gist"
   describe a different set of files or decisions than `## Predicted
   touch` or `## Grounds on decisions` actually lists.
7. **Two floors are hard rules, not style**, in the briefing: adversary
   findings never compress below count + max severity + one-line gist +
   pointer; overrides and bypasses are never omitted or folded together
   when real.
