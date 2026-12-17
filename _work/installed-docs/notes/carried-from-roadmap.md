# Docs for installed projects

Moved out of `ROADMAP.md` on 2026-12-17 so the roadmap could become a short index. The text below is unedited, so phrases like "this entry" or "in Later" refer to the roadmap as it was then. Rewrite or delete a section when its item is picked up.

## An installed project receives no human-facing docs

**An installed project receives no human-facing documentation at all.** Installs are subpath-scoped,
so only `skills/` ships — `README.md`, `docs/`, `adr/`, and `LICENSE` never reach a consumer
(`docs/layout.md` states this, and it is correct). What a consumer gets is `SKILL.md` per unit plus
the assets those units load. Those files carry roughly 7,800 lines of real detail, but they are
written in second person to an agent, and nothing in an installed project tells a person they are
readable at all.

**The 2026-09-01 README split narrowed this by exactly nothing**, which is worth stating plainly: it
moved prose from one unshipped file to another and linked the catalog to the units. That helps
somebody evaluating the toolkit on GitHub and does nothing for somebody who already installed it —
the population that has committed to it. Options, none costed: ship a short per-unit README beside
each `SKILL.md` (they would vendor, but 32 hand-written files is the maintenance the split was trying
to avoid); ship one orientation file per pack; have `/setup` write a pointer into the consuming
project; or decide the installed surface is deliberately agent-only and say so where a consumer will
read it. **Deciding is cheap and is the actual blocker** — the fix follows from whichever answer.

**Narrowed 2026-09-02, not closed.** [ADR 0017](../../../adr/0017-when-a-gap-earns-a-runbook.md) takes a fifth
option for the *content* question: a human-facing runbook per genuine wall, earned by a three-part
test, rather than a file per unit or per pack. The first one exists
(`docs/runbooks/umbraco-17-guides-section.md`). What stays open is **delivery** — runbooks live outside
`skills/`, so nothing carries them into a consuming project and the pilot copies by hand. The
remaining options are unchanged; the difference is that there is now something to deliver.

## A moved unit breaks an install

**A moved unit breaks an install silently.** Renaming `architecture-audit` to `codebase-audit` and
moving it to another pack left every existing lockfile pinning a path that no longer resolves, and
neither the installer nor `/update-toolkit` tells a move apart from a deletion. Today's remedy is a
manual reinstall from the new pack, which nobody is told to run. Worth deciding whether the fix is a
migration note per release, a redirect the checker understands, or an accepted cost of vendoring —
left open in `_work/shipped/pack-boundaries-and-succession/spec.md`.
