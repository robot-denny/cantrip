# Editor guides and styleguide: open questions

Moved out of `ROADMAP.md` on 2026-12-17 so the roadmap could become a short index. The text below is unedited, so phrases like "this entry" or "in Later" refer to the roadmap as it was then. Rewrite or delete a section when its item is picked up.

## Two questions the guides work left open

**Two questions the guides increment left open**, both stated the same way in
`_work/shipped/editor-facing-guides/spec.md` under *Still open*, and repeated here because neither belongs
to the increment that raised them. The spec's bullet on the second one carried a half that has
since closed — whether the report shape survived the inventory determiner, which it did — and was
corrected on 2026-08-29 rather than left to disagree with this entry. That bullet moved again on
2026-09-01 when the second caller arrived; **this entry is the current statement of it**, and the
archived spec is a snapshot of the question as it was raised.

- **Which format-version values a schema adapter accepts.** Where a version lives and how refusal
  works are settled and verified in both on-disk formats — one stamps a version per artifact and so
  skips per file, the other declares one per export and so gates the whole read. The **accepted set
  itself** is the open part: the evidence base is three projects, all on one CMS major, two of them
  on one host, which is narrow for a claim about portability. It widens by meeting a project that
  refuses, and the refusal names the version it found, so the cost of being wrong is a report rather
  than a silent misread. Both sets sit in `guidelib/__init__.py`, one place, with a comment recording
  how narrow the evidence is.
- **Whether the audit's report shape belongs in core.** The shape shipped and survived contact with
  the inventory determiner, which was the open half — the determiner's count and rule went into the
  report header, ahead of the findings, so a wrong determiner is visible before a hundred guides are
  proposed. It is written as a self-contained section of `umbraco-17-guide-scaffolding` naming no
  CMS, no serialization format and no file, so extraction is a move rather than a rewrite. What
  stayed open was whether a second caller would ever arrive, and the planned test spell was the named
  candidate. **It arrived on 2026-09-01**: `/testify audit` sweeps every capability doc, ranks them by
  how much of each nothing proves, and reports drift in both directions. So the question is no longer
  whether a second caller exists — it is whether the two are the same shape. That increment
  **deliberately did not answer it**, writing its report independently so convergence could be judged
  from two real shapes rather than predicted from one; both now exist, and the next move is to read
  them side by side and either extract the common section to core or record that they only looked
  alike. **Answer this and the scaffolding reference's size entry in Later falls out of it** — the
  same section is the seam both questions point at.

## Two questions the styleguide work left open

**Two questions the styleguide increment left open**, neither of which belongs to the increment
that raised them.

- **Whether a project's showcase view can report a token it cannot resolve.** A token gets retired
  and the swatch reading it renders blank, which reads as a design decision rather than as a
  reference to something that no longer exists. It is **stated as a constraint in
  `umbraco-17-guide-scaffolding` → *The showcase element types* and enforced nowhere**, because this
  pack ships no markup — the same shape as the index's render-as-text-never-as-markup constraint
  beside it. Its scenario lands uncovered on purpose. What would close it is something that owns the
  render layer, which is the same thing the caching entry in Later is waiting for. Related but
  distinct: the **literal-versus-token drift check** already sitting on
  `_features/editor-guides.md`'s Increments list finds a value written where a token belongs, in
  project code rather than in a showcase view. Neither needs the other.
- **How a page presents a set of themes.** A project with several themes is under-served by a
  showcase that renders one and implies there are no others, and the presentation — one section per
  theme, a switcher, a single representative with the set named alongside — depends on how the
  project themes things. **Deliberately deferred to the generating agent**, which asks and decides
  from the project's own mechanism, because a rule written from the one worked example available
  would be fitted to it. The schema half is settled and needs nothing: a showcase element stores a
  name, so re-theming a region is the project's own CSS re-pointing what that name means. **Revisit
  when more worked examples exist across projects** — if they converge this becomes a rule, and if
  they do not the deferral was right. Recorded in `_work/shipped/styleguide/spec.md` and in the spell.

## Review of a styleguide generated on a client project

**A styleguide generated on a client project renders the system correctly and explains none of
it.** Reviewed 2026-10-05. The page did what the increment promised: every swatch and specimen reads
its token live, the element specimens render through the editor's own stylesheet using the styles
editors can pick, and heading tags sit beside heading styles. What it did not do is serve anyone but
a developer who already knows the token names. Editors, designers, marketing and QA, at the agency
and on the client side, each arrive with a question the page cannot answer. The gaps split by who
owns the fix.

**The spell's to close:**

- **The purpose sentence is left empty.** The guide page already has the field and the index reuses
  it, but `/styleguide` never proposes one. So the page opens on a grid of swatches with no
  statement of what it is, that it reads the live stylesheet and therefore outranks a design file or
  a PDF, or who to ask about a change. The spell should draft it at the ask, like any other approved
  write.
- **Every caption is empty, and nothing says so.** The caption is optional so a scaffolded page can
  be saved, which is right, but the run never asked for one either, and a reader cannot tell `-tint`
  from `-light` from `-signature`. The grouping step is where a person is already saying what tokens
  are for, so it should ask for captions on the role tokens there, and the closing report should
  count the ones left empty. The reference currently says nothing is reported when a caption is
  empty, so this is a decision to reverse, not a fix.
- **Role tokens and the raw palette arrive as one list.** The page put `--color-text-primary` and
  `--color-surface-card` under the same heading as the gray ramp. The script already reports
  `aliasOf`, which is the signal: a token that aliases another is a role. The grouping proposal
  should lead with the roles as the names to write, and put the ramps beneath them as the underlying
  palette.
- **The unclassified set never reached the page.** Spacing, radii, shadows, font families, weights
  and breakpoints were reported and then dropped, because no showcase type holds them. Either a
  fourth type (a token name rendered with its computed value) or a stated decision that they stay off
  an editor-facing page.
- **Element specimens speak developer.** Their labels come from token and class names. A specimen
  should carry the name an editor sees in the style menu, and its caption the one-line rule for
  using it: a real heading for a new section, a heading style for size alone.

**The reference's to state**, as requirements on a project's view, enforced nowhere, the same shape
as the unresolved-token rule in *The showcase element types*:

- **A swatch shows its resolved value.** A view can print what the browser computes at render time
  without storing anything, so *a showcase element stores a name, never a value* still holds.
  Designers checking against a design file, marketing building assets off the site and QA checking a
  rendered color all need the hex. A contrast ratio against the page's text and surface colors would
  answer the accessibility question on the same swatch. A type specimen wants the same: computed
  size, line height and family.
- **A specimen can show the classes behind it.** Developers and QA need to know the notice is
  `alert-brand`, not only what it looks like.
- **Sections are linkable.** The view generated ids like `styleguide-1`, so nobody can send a link to
  the colors. Ids taken from the heading, plus a short jump list, are what make the page a shared
  reference.

**It is also the second worked example the themes question above is waiting for.** The project
carries four brand themes. The page showed role tokens under one of them and bare ramps for the
other three, so nobody can see what `--color-brand-primary` becomes under any other brand. What this
page needed was the role tokens rendered once per theme.

**Not toolkit work:** the missing form fields, interaction states and buttons on a dark background
are content choices on that one page, and nothing in the spell prevents them.

## A first-run branch for /guide

**One question the runbook increment leaves open, and the pilot answers it.**
[ADR 0017](../../../adr/0017-when-a-gap-earns-a-runbook.md) deferred rather than rejected a **first-run branch
in `/guide`** that would create a guides section's four document types under a scoped approval. The
precedent exists — `/styleguide` already creates element types and a palette that way — and the
`## Editor guides` fallback now names the state that would trigger it.

- **The case for it is correctness, not time.** Building four document types by hand is twenty
  minutes once per project, which would not pay for a branch in the largest spell in the pack. What
  would pay for it is that the all-optional rule and the exact aliases are the two things people get
  wrong, and **neither fails at the point of the mistake** — a mandatory `guideSource` surfaces weeks
  later as a run that dies halfway. That is ADR 0017's part 3, and a machine cannot forget to untick
  *mandatory*.
- **The shape to build is the narrow one: create the schema, and leave the node and the key to a
  person.** Recording the key is what would make this dangerous, because **the absent key is
  currently the guard** — it is what stops `/guide` writing anything, and it is load-bearing well
  beyond its stated job. A branch that records it hands back a section whose templates are still
  empty, and guides written into it render blank while the audit counts them as present: a stop
  traded for a silent failure, which is the trade the ADR exists to refuse. Leaving the key to a
  person keeps it as the *I have seen this render* signal. A precondition checking that templates are
  non-empty was considered and is worse — non-empty is not the property being guarded, and a check
  that cannot express its property is [ADR 0006](../../../adr/0006-no-unguarded-preconditions.md)'s lesson
  repeating.
- **It cannot live in `SKILL.md`.** `/guide` was measured at 564 lines when it was the largest unit
  in any pack, and an `--audit` cast already loads the whole file to use just under half of it. A
  branch that fires **once in a project's lifetime** is dead weight on every later cast, and the
  script cannot hold it either — `scripts/guide.py` has no CMS connection and no approval to act on,
  by design. So it belongs in an asset the spell loads only on that branch, which is the same
  reasoning that kept the setup sequence out of the reference.
- **What it does not fix.** A project with no blocks and no page templates has nothing for guide
  templates to be copied from, so it would create four document types and land on the same stop one
  step later. Greenfield-with-no-exemplars stays a stop, correctly.
- **The pilot answers whether to build it at all, and the question is specific: did anyone mark a
  field mandatory?** If nobody does — if the runbook carries people through Phase 1 without incident
  — the silent-failure case evaporates and this stays deferred permanently. **Expect the runbook to
  shrink if it ships**: automating the schema retires ADR 0017's part 2 for that half, so two-thirds
  of `docs/runbooks/umbraco-17-guides-section.md` would stop earning its place. That is the test
  working, not a cost.

## A token-import rule for design-system-authoring

**A conformance rule for `design-system-authoring`: an editor-facing stylesheet imports the token
layer, it never mirrors its values.** Raised 2026-08-31 while specifying the styleguide, and noted
here rather than folded into that increment because it applies to every project rather than to the
ones running a styleguide.

The shape is the one that skill already teaches — *name what breaks and when*, not "use tokens".
A CMS commonly loads the rich-text editor's stylesheet into an isolated frame that cannot see the
site's own, so a token declared for the site resolves to nothing there and the values get pasted in
and kept in step by hand. Measured on the demo project: two hardcoded hex values mirroring two
declared tokens, and three comments saying to keep them in sync. **That is a choice, not a
constraint** — a stylesheet that declares or imports the token layer itself reads the tokens
normally — which is exactly what makes it a rule worth stating rather than a limitation to accept.

It pairs with the drift check on `_features/editor-guides.md`'s Increments list: the rule says what
must be true, and that check finds where it is not. Neither needs the other to ship.

## Caching a derived guides index

**Nothing tells a project to cache a derived guides index.** `umbraco-17-review-rules` already treats
a stable, expensive, frequently-rendered listing with no caching as a finding in its own right, and a
guides index derived at render time is exactly that shape. The scaffolding reference scopes what the
index may resolve per guide — the fix for the over-fetch — but says nothing about caching, on the
grounds that it ships no template and caching sits a layer below a schema reference. That reasoning
holds only until something ships that owns the render layer; whatever does, owes the caching sentence.
