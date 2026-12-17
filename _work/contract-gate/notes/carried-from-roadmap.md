# Contract gate fixes

Moved out of `ROADMAP.md` on 2026-12-17 so the roadmap could become a short index. The text below is unedited, so phrases like "this entry" or "in Later" refer to the roadmap as it was then. Rewrite or delete a section when its item is picked up.

## Pack-discipline checks done by hand

**Structural gate checks for pack discipline.** Four of the `dotnet` increment's real findings were
caught by greps run by hand — a pack restating core's reasoning instead of citing it, naming a
sibling pack's file path, duplicating its own project-owned list across two units, drifting off the
shared severity scale. Each is deterministic and cheap, and each currently depends on a reviewer
happening to think of it. As checks they run on every commit and cost nothing per additional pack.
A fifth candidate arrived with the uSync rung: no shipped file should route to a live API for schema
without first naming the on-disk formats. It was not built as a one-off, because the guides work was
about to grow the ladder a fourth rung and would have forced the check to be rewritten — that rung
shipped on 2026-08-29, so the reason for waiting has expired and the check is now buildable against a
settled ladder. Check 9 is not a substitute
for it, and the rung proved so: the first fix was applied to the four gated fallbacks and missed an
ungated prose paragraph eighteen lines from one of them, which review caught and no gate would
have.

## Check 10 misses two phrasings

**Check 10 is narrower than it reads, in two places.** *Exemplar instructions handle having no
exemplar* is the forcing function ADR 0006's principle needs, and its own comment says why it exists:
"a principle without a forcing function gets applied when the author happens to remember." Two
patterns in it under-match, both found and verified while writing `/testify` on 2026-09-01:

- `ABSENCE_PAT` groups `there is no` inside an `if (...)` alternation, so it only matches after a
  literal *if*. A clause reading "**there is no** existing test to be closest to" — the natural way to
  write it — does not satisfy the check, and the instruction it guards is reported as unguarded.
- `EXEMPLAR_PAT` matches `follow it exactly` and not `following it exactly`, so the same instruction
  in a participial sentence is not seen at all. That is the worse of the two: an under-matching
  *trigger* passes silently, where an under-matching *absence clause* at least fails loudly.

Both are a few characters of regex, but they belong to their own increment rather than to whatever
work notices them next: the fix is to a **gate**, so it needs its own negative tests — a bare "there
is no…" clause now accepted, a participial exemplar instruction now caught, and the existing passes
and failures unchanged — and a gate quietly loosened in passing is how a forcing function stops
forcing anything.

## A root argument, so checks can be fixture-tested

**Let the contract gate take a root argument, so its checks become fixture-testable.** Raised
2026-09-08 while adding the two OWASP checks, and kept out of that increment because the fix needs
its own negative tests.

`scripts/check-contract.sh` runs `cd "$(dirname "$0")/.."` unconditionally. `tests/run.sh` works by
executing a subject inside a case directory, so a contract check pointed at a fixture re-scans the
real repo instead and every case passes for the wrong reason. That is why the suite covers
`check-install.sh` and not the gate, and why a new check is verified by hand and written up in a
validation log. Two increments have now done it that way.

The cost is paid twice over. Hand verification is slow enough that a check with four rules gets
tested on three, which is exactly how the category-table check shipped promising a non-empty
guidance cell it never tested for. And the gate is the file most likely to be edited by someone
copying an existing check, with nothing to catch a copy that stopped firing. Accepting a root
argument would make the existing fixture harness reach it. Note that the harness itself would then
need a case proving a check *fails* on a broken fixture, or the new suite inherits the same defect
it exists to fix.

## Check 1 is slow

**Check 1 greps file by file, and it is two thirds of the commit gate.** The scrub check spawns two
or three `grep` processes per scanned file, so its cost tracks file *count* rather than content — one
batched `grep` over the same list finished in under 0.01s. At 787 files the full gate is ≈9.4s and
still growing linearly with every fixture tree an increment ships. Figures, and the projection that
came in 3x low, in [docs/measurements.md](../../../docs/measurements.md#the-commit-gate--scriptscheck-contractsh).

Filed rather than fixed in passing: this is the gate that keeps a public repo scrubbed, and rewriting
how it collects hits deserves its own change with its own negative tests — an exemption still
honored, a planted token still caught in both the `git ls-files` and `find` branches.
