# Discovery: Tuning Cantrip after the toolkit audit

_Discovery input for `/spec`, produced by `/explore` on 2026-11-28. Scope: heavyweight._

> **Status: paused partway through Phase 2.** The framing is complete. Options have been laid out
> for the first branch, packaging, but no decision has been made on it. The other branches have not
> been explored yet. Resume with `/explore cantrip-tuning` before running `/spec`.
>
> Source audit: "Cantrip Toolkit Audit", 4 November 2026, published as a private page at
> https://claude.ai/artifact/V2aVXvVSK8uHwmTtJQ9uod. Line counts updated after the 28 November pull.

## Problem framing

**Who is affected**
- The maintainer.
- A few current users: the maintainer's own projects, a colleague's personal project, a client
  redesign site (installed as a demo and not updated since), and a site in active development that
  is updated alongside Cantrip.
- An incoming team at the same organization, starting an Optimizely upgrade.
- People who saw Cantrip at a conference talk. Probably not using it yet.

**Worth keeping**
- Users only need to remember a handful of spells, and knowledge loads behind the scenes when
  needed.
- A human approves each gate.
- The quality layers: tests, reviews, feature docs and conventions.
- Range shortcuts such as `implement-step 1-5`.
- The custom `/plan` and `/code-review`. Users are satisfied with both.

**Observed pain**
- The workflow can feel slow. Running it end to end, or a plan with 10 or more steps that stops
  between steps, makes people feel like they are orchestrating rather than building. Chunked
  `implement-step` helped. Users accept the trade, because they get tests, reviews and quality
  layers they could not otherwise produce in the same time.
- Users invoke the next spell by hand even though about 9 times in 10 they would just continue,
  for example code-review, then fixing the findings, then committing. Keeping the human in the loop
  is deliberate, but it adds to the feeling of slowness.
- The maintainer's hardest problem is how skills relate to each other: when one should invoke or
  reference another, and how to avoid redundant or conflicting instructions.
- One team on one project never updated the toolkit.

**Assumed or unknown**
- How much redundancy there is, how many tokens it costs, how much context each task pulls in, and
  what this does to performance. These came to light through the audit rather than being felt
  directly ("you don't know what you don't know").
- Nobody noticed that Cantrip's `/code-review` and `/plan` had replaced the built-in commands. The
  cost of that shadowing is real but has gone unnoticed.

**Problem in one sentence:** Cantrip's promise is that a few spells deliver better results than
plain Claude while the rest works behind the scenes, but it shadows built-in commands, carries
redundancy and token cost nobody has measured, and its skills' relationships are hard to keep
coherent as it grows.

**Scope:** tuning what exists. No major new version.

## Outcomes sought
- **Success:** a team that adopts Cantrip gains the structure it produces (tests, feature docs,
  conventions) and judges its output (plans, code, docs, guides, reviews) to be of higher quality
  than plain Claude given ad-hoc instructions.
- **Failure:** the team avoids Cantrip and delegates to Claude ad hoc, feeling it gets results that
  are just as good.
- **Already agreed with high confidence:**
  - Resolve the naming conflicts. Cantrip's reviewers should co-exist with the built-in ones, so
    users never have to choose between them.
  - Welcome anything that improves scalability, maintainability or performance.

## Options considered

### Branch 1: packaging and installation (open)

The other branches depend on this one. It decides collisions, how reviewers are installed, whether
hooks can ship, and how skills reference each other. ADR 0008 rejected a read-only plugin because it
"forecloses tailoring before the seams are known". It also expected that a plugin wrapper could be
added later, once the seams had settled, and that both models could ship from one repository. The
L2 slots in `.agents/config/` now provide those seams.

- **A. A plugin replaces the vendored copy.** Spells become `/cantrip:plan` and so on, enabled in
  the project's committed `.claude/settings.json`.
  - Fit: fixes the collisions for good, and agents and hooks ship with the plugin. It removes the
    reviewer `cp` step, most of `/update-toolkit`, and the validator's blind spot for symlinks.
  - Worse at: it works only in Claude Code, so ADR 0009's cross-agent support is lost. Toolkit
    files are no longer visible in the repo. Names are longer to type.
  - **Facilitator's lean.**
- **B. Keep vendoring and rename the two colliding spells.**
  - Fit: the smallest change.
  - Worse at: a future built-in can collide again, reviewers are still copied, nothing changes for
    hooks, and current users' habits break.
- **C. Ship both a plugin and vendoring**, as ADR 0008 anticipated.
  - Fit: serves teams that need a vendored copy.
  - Worse at: two install paths to build, document and test. That is the maintenance cost the
    maintainer most wants to avoid.
- **D. Keep vendoring and prefix every spell**, for example `cantrip-plan`.
  - Fit: collisions are gone for good.
  - Worse at: it imitates a namespace without any of the plugin's benefits.

**The question that decides between A and C:** does anyone use Cantrip with a tool other than
Claude Code, or edit the vendored files in their project? This needs an answer for current users,
the incoming team and conference attendees.

### Branches not yet explored, in planned order
1. **Skill relationships and knowledge loading.** `skills:` preload on the reviewers, which fixes
   the defect where reviewers cannot load `security-review-rules`. Also deduplication, such as the
   triple-declared `## Models` slot, and when a skill should reference another versus invoke it.
2. **Measurement.** `claude plugin eval` cases with a no-plugin arm, built from the review fixtures
   and the `dotnet-review-rules` evals. This is how the success test above becomes observable.
3. **Flow friction versus keeping a human in the loop.** Making it cheaper to continue to the next
   spell without removing the approval gates.
4. **Trimming, scripts, hooks, safety and freshness.**
   - Skills over 500 lines: `guide` (906), `testify` (755), `umbraco-17-guide-scaffolding` (736),
     `styleguide` (607).
   - Plan parsing in `implement-step`, and a shared `guidelib` command line.
   - Hooks for rules that are enforced only in prose today.
   - An approval gate and TLS on Live operations against Umbraco Cloud.
   - Starter facts verified in July 2026 or earlier.
   - The `/test-content` skills added on 28 November, which are mirrored at the same lengths
     across the Umbraco 17 and Optimizely 12 packs.

## Trade-offs & second-order effects
- Not yet probed (Phase 3). One effect already noted: whichever packaging option is chosen sets
  whether hooks, agent preload and namespaced names are available to every later branch.

## Direction
- None chosen yet. Packaging has a lean towards A, pending the deciding question above.

## Open questions for /spec
- The answer to the packaging question.
- How existing installs migrate if the packaging changes, including the stale client-site install.
- Whether the Blocker definition should cover data loss. The audit's reviewer comparison rated a
  catalog wipe Major.
- How a reviewer running alone should handle findings that the contract assigns to a sibling
  reviewer. The audit's comparison missed a timeout finding because of this.
