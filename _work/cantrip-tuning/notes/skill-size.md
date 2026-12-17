# Skill size

Moved out of `ROADMAP.md` on 2026-12-17 so the roadmap could become a short index. The text below is unedited, so phrases like "this entry" or "in Later" refer to the roadmap as it was then. Rewrite or delete a section when its item is picked up.

## The guide scaffolding reference

**The guide scaffolding reference is the largest reference in any pack, and the seam is known.** 736
lines (remeasured 2026-11-28, up from 623), 2.4x the next largest reference in its pack, and its
frontmatter trigger widened with it — a schema-only
task now pays for the audit's report format as well. The seam is `## The audit's report shape`,
roughly 110 lines that document report output rather than schema. **Held rather than split**, because
that section already says it is a candidate for extraction to the technology-agnostic layer, and
splitting it into a second `umbraco-17` unit first means a unit name, two registry entries and a docs
pass — then moving it again. Answer the core-extraction question and this falls out of it; split it
sooner if a consumer reports the load cost first. Sizes in
[docs/measurements.md](../../../docs/measurements.md#the-guide-scaffolding-reference).

## Spells that fork on a mode

**A mode-forked spell serves two modes from one load unit, and the seam is known.** Two instances
now — `/guide` in a pack, `/testify` in core — so this is a question about the shape rather than about
either file: whether a spell that hard-forks on its argument should be two units by rule. An audit
cast of `/guide` loads the whole file to use just under half of it; `/testify` wastes proportionally
less. The seam in both is the mode boundary the file already dispatches on. Sizes in
[docs/measurements.md](../../../docs/measurements.md#mode-forked-spells).

**Held, and two of the three reasons still stand.** *Spent:* the count argument for `/guide` — its
pack reached four spells on 2026-09-01 for unrelated reasons, so splitting would make five rather than
break three. *Standing:* splitting costs a name, two registry entries, and a README and changelog
pass; and the load cost is paid only by someone who cast the spell on purpose, since
`disable-model-invocation: true` means nobody else pays anything.

**The count argument does not transfer to `/testify`, and there it is worse.** A pack has no stated
ceiling; core does — ADR 0010 sets ten and the spellbook stands one short of it. Audit mode is a
deliberately-cast, side-effectful action, so it could not ship as a Reference-posture unit: splitting
it means a **tenth workflow spell**, spending the last slot under the ceiling on a mode that already
has a home. Weigh that before the line counts.

**Revisit when either spell's audit mode next grows** — that is the trigger, not the line count on
its own. If a third instance appears, stop revisiting and write the rule.

**That trigger fired on 2026-11-24.** The guide-generator parity work grew `/guide`'s audit mode
from 124 lines to 138 and added two more modes, ignore and mark-current, taking the file to 906
lines. `/guide` now forks five ways rather than two. The revisit itself has not happened yet. Sizes
in [docs/measurements.md](../../../docs/measurements.md#mode-forked-spells).
