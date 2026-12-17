# Roadmap

What is planned for Cantrip itself, from major changes to minor fixes. Projects that install
Cantrip keep their own roadmap.

**How this file works**

- One entry is a title, one sentence, and a link to where the detail lives. Anything longer goes in
  the linked file.
- **Now** is what we are working on or will start next. **Next** is planned. **Later** is worth
  doing but not scheduled.
- When an item ships, delete it. Shipped work is recorded in [CHANGELOG.md](CHANGELOG.md) and
  `_work/shipped/`, and decisions are recorded in [adr/](adr/).
- Follow-up work on a single feature lives in the Increments section of its doc in `_features/`.
  The list at the end of this file says which docs have open items.
- Feedback from people using Cantrip is collected on the team's field notes page. Each note either
  becomes an entry here or is deleted.

---

## Now

- **Fewer code comments from `/implement-step`.** Steps add many comments, which bloat the code and
  go out of date, when feature docs and tests already record the intent. No spec yet.
- **Spell names that collide with built-in commands.** `/plan` and `/code-review` replace Claude
  Code's commands of the same name, and people cannot always tell which one ran. The fix depends on
  how Cantrip is packaged (plugin, vendored copy, or both), so the two are decided together.
  Detail: [discovery](_work/cantrip-tuning/discovery.md), Branch 1.
- **Test and support other AI tools.** Cantrip has only been used with Claude Code, so test it with
  Codex and Google's tools and fix what breaks. A plugin works only in Claude Code, so this also
  limits the packaging choice above. No spec yet.
- **Tune the skills for current models.** Many skills were written in early and mid 2026: trim the
  four that are over 500 lines, remove material current models already know, and measure the result
  against plain Claude. Detail: [discovery](_work/cantrip-tuning/discovery.md) and
  [skill size notes](_work/cantrip-tuning/notes/skill-size.md).
- **New version packs: `umbraco-18`, `umbraco-19`, `optimizely-13`.** One pack per major version,
  per [ADR 0015](adr/0015-what-a-stack-pack-is-and-what-it-owes.md). `optimizely-13` needs a CMS 13
  project to check against, per [ADR 0020](adr/0020-test-content-recipes-and-builders.md). No spec
  yet.
- **A drift and cleanup check.** A spell or hook that finds outdated configs, stray branches,
  feature docs that no longer match the code, and work that was never archived, then offers to fix
  them. Working name `/reconcile`. A new workflow spell would take the last of the ten slots. No
  spec yet.

---

## Next

- **Approval and certificate checks for Live operations in `umbraco-cloud`.** `/check-uda` and the
  Deploy remediation steps send requests to a Live environment with no approval step, and with TLS
  certificate checks turned off. Detail: [discovery](_work/cantrip-tuning/discovery.md), Branch 4.
- **Reviewers cannot load the skills they cite.** The three reviewer agents have no way to load
  `security-review-rules` or `reviewer-discipline`, so preload both.
  Detail: [discovery](_work/cantrip-tuning/discovery.md), Branch 1 of the unexplored list.
- **Updates skip changed sidecar files.** `skills update` does not deliver a file that sits beside
  an unchanged `SKILL.md`, so two shipped units are out of date in installed projects.
  Detail: [notes](_work/sidecar-delivery/notes/carried-from-roadmap.md).
- **A pack-authoring skill.** A reference that walks someone through ADR 0015's rules when they add
  a pack, which the new version packs above would use first.
  Detail: [notes](_work/pack-authoring/notes/carried-from-roadmap.md).
- **Bring test-content generation into the workflow.** QA asked for `/test-content` to be suggested
  at the right point, so it is not a separate thing to remember.
  Detail: [_features/test-content.md](_features/test-content.md).
- **Make the next step clearer after implementation.** People overlook `/feature update` and the
  cleanup at the end, and choosing each next spell by hand makes the flow feel slow.
  Detail: [discovery](_work/cantrip-tuning/discovery.md), Branch 3 of the unexplored list.
- **`/spec` checks the current branch and asks for a ticket number.** It currently assumes the last
  branch it saw, and starts without a ticket number when none is given. No spec yet.
- **Docs for installed projects.** An install delivers skill files only, so decide whether
  human-facing docs and runbooks should reach an installed project, and how.
  Detail: [notes](_work/installed-docs/notes/carried-from-roadmap.md).
- **Contract gate fixes.** Check 10 misses two common phrasings, the gate cannot be tested against
  fixtures, check 1 is slow, and four pack-discipline checks are still run by hand.
  Detail: [notes](_work/contract-gate/notes/carried-from-roadmap.md).

---

## Later

- **A contributor path for packs.** A template, a checklist or a conformance script, so people
  outside this repo can write a pack and check it before proposing it.
  Detail: [notes](_work/pack-authoring/notes/carried-from-roadmap.md).
- **Hooks for rules that are only written down.** Rules such as "never auto-commit" and "never
  hand-edit schema files" are enforced by prose alone. Whether hooks can ship depends on packaging.
  Detail: [discovery](_work/cantrip-tuning/discovery.md), Branch 4.
- **Scripts in place of logic written as prose.** Plan parsing in `/implement-step`, the existence
  checks in `/testify audit`, and a shared command line for `guidelib`.
  Detail: [discovery](_work/cantrip-tuning/discovery.md), Branch 4.
- **Re-verify the Umbraco 17 starter facts on a schedule.** Every verification date is July 2026 or
  earlier. Detail: [discovery](_work/cantrip-tuning/discovery.md), Branch 4.
- **Review severity rules.** Decide whether Blocker should cover data loss, and what a reviewer
  running alone does with a finding that belongs to another reviewer.
  Detail: [discovery](_work/cantrip-tuning/discovery.md), open questions.
- **Decide how strict `/implement-step` arguments should be.** It used to accept "the next step"
  and now asks for the exact form. No spec yet.
- **Check whether generated tests should all run every time.** Feedback is that some tests only
  need to run once. No spec yet.
- **Fill in the two thin feature docs.** `_features/dotnet-guidance.md` and
  `_features/code-review.md` are thin by design, and `/feature` can backfill them from code.
- **One rule for committing evidence files.** Two past pieces of work answered this differently.
  Detail: `_work/shipped/review-failure-modes/spec.md`.

---

## Follow-ups tracked per feature

These feature docs have open items in their Increments section:

- [_features/editor-guides.md](_features/editor-guides.md): guides and the styleguide
- [_features/test-coverage.md](_features/test-coverage.md): the Test Coverage table
- [_features/code-review.md](_features/code-review.md): the security reference and the OWASP table
- [_features/test-content.md](_features/test-content.md): builders and the recipe format
- [_features/plan-execution.md](_features/plan-execution.md): long plans
- [_features/install-verification.md](_features/install-verification.md): slot content and moved units
