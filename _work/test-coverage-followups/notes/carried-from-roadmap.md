# Test coverage: open questions

Moved out of `ROADMAP.md` on 2026-12-17 so the roadmap could become a short index. The text below is unedited, so phrases like "this entry" or "in Later" refer to the roadmap as it was then. Rewrite or delete a section when its item is picked up.

## Two questions about the Test Coverage table

**Two questions the coverage spell leaves open**, both about the Test Coverage table rather than
about `/testify`, which is why neither belongs to the increment that raised them. The rest of that
increment's *Open Questions* stay in `_work/shipped/testify/spec.md`, because they only matter to
somebody working on that spell.

- **Five statuses may mean the Status column is doing two jobs.** A row now reads `Covered`, `Test
  failing`, `Not covered`, `Not covered (code-derived)`, or `Ruled out — <reason>`, which encodes two
  independent facts in one cell: whether a test exists, and what its last run established. Split into
  two columns and `Test failing` falls out of the pair rather than needing a name of its own —
  [ADR 0016](../../../adr/0016-coverage-status-names-an-observation.md) records why it got one anyway. **Not
  done in that increment** because it rewrites every coverage table in every consuming project, which
  is a migration rather than an edit. Worth deciding **before a sixth status is proposed**, because
  each one added makes the split more expensive and the column harder to read.
- **Nothing re-reads a coverage row, so every status is only as good as the last time something
  looked.** Three shapes of the same question:
    - A `Test failing` row **understates** once the work that would make it pass lands and nobody
      re-runs it.
    - A `Covered` row **overstates** the moment its test starts failing.
    - A `Ruled out` reason — "this toolkit ships no rendering layer" — stops being true the day
      something owns the render layer, and skipping that row forever is the failure mode the status
      was introduced to create.

  `/plan`'s final step and a re-run of `/testify` are both candidates
  for noticing, and neither is obliged. **The overstating direction costs more**, and whatever closes
  it has to answer the question audit mode deliberately dodged: **who may run a project's tests, and
  when.** A sweep that quietly executed a suite would be neither cheap nor read-only, and on a project
  whose tests create and delete real content it would mutate what it reports on. Cheaper partial
  answers exist and are not decided either — the audit reporting `Ruled out` rows separately as claims
  to re-check, or a reason carrying a date so it goes stale visibly.
