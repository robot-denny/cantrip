# Cantrip

An agentic spellbook for cross-functional teams.

A *cantrip* is a minor spell cast at will, without preparation — and a Scots word for a small charm.

Cantrip packages a workflow as portable skills. It's a
toolkit that can be installed into any type of project. The workflow specifies no language or framework, so it works on any stack, on a new project or an existing one. Once installed, there are places to save and customize your project-specific details, so that Cantrip is able to adapt to how you want to work.

---

## The components

**A flexible spellbook, not a rigid ritual.** Weave a curated selection of slash commands into your
workflow. The ones that you should remember and use are referred to as spells. There's a natural, guided sequence you can follow to explore, plan, build, and document. Spells
suggest the next one in the flow but never cast automatically, so you can enter anywhere, stop
anywhere, and use one piece without requiring the rest.

**Living feature documentation, not rotting specs.** Most agent workflows aim at writing code
faster, and leave behind a hoard of up-front specification that quickly becomes outdated and is worth little after the work ships. This one separates the evergreen, living
documentation of *what the system does* — which stays true — from *what we are changing* — which is
temporal, and mainly useful at the time of implementation. See
[The artifacts](docs/concepts.md#the-artifacts-and-why-there-are-two-kinds).

**Review with guardrails.** There are three built-in reviewers. They only review the code that has changed (the diff). They put findings on one shared severity scale, with a referenced file and line as evidence. It's a means to continually improve
code quality, performance, and accessibility. See [Code review](docs/concepts.md#code-review-and-its-guardrails).

```
explore → spec → plan → implement-step → feature → code-review → commit-message
                                             ↑
                       retrofit (out-of-flow entry) ┘
```

---

## Quick start (Claude Code)
The quick start assumes you are using Claude Code, and is the most straightforward way to use Cantrip. If you use a different AI tool, such as Cursor, Codex or Copilot, see [installing.md](docs/installing.md#choose-your-install-option).

1. Branch
2. Run the installer
3. Cast `/setup`

All three steps take about five minutes.

**Branch first.** It's recommended to set up on a branch. If your project already has a command with the same name as one of these skills, the skill takes its place and your command can no longer be run. A previous version of a skill is overwritten. Neither gives a warning. On a branch, switching back restores your commands.

```
git checkout -b cantrip-install
```

Next, run one of the following code blocks from your project root.

Both code blocks below install the same thing. The only difference is how the shell sets a variable and
copies files, so pick the one for your OS and **copy the whole block** rather than one line at a time.

### macOS or Linux

```bash
# Stop the installer uploading your skill files. Set it once; it will continue to work for the duration of the terminal session.
export DISABLE_TELEMETRY=1

# 1. The core toolkit. Works on any project and assumes no stack.
npx skills add robot-denny/cantrip/skills/core --skill '*' --agent claude-code -y

# 2. A stack pack, only if one fits. Packs extend the core toolkit with skills for a specific technology. See the table below, and run one line per pack.
npx skills add robot-denny/cantrip/skills/umbraco-17 --skill '*' --agent claude-code -y

# 3. Register the three reviewers so /code-review runs them in parallel (as opposed to sequentially).
mkdir -p .claude/agents
cp -n .claude/skills/reviewer-discipline/agents/*.md .claude/agents/
```

### Windows, in PowerShell

```powershell
# Stop the installer uploading your skill files. Set it once; it will continue to work for the duration of the PowerShell session.
$env:DISABLE_TELEMETRY = "1"

# 1. The core toolkit. Works on any project and assumes no stack.
npx skills add robot-denny/cantrip/skills/core --skill '*' --agent claude-code -y

# 2. A stack pack, only if one fits. Packs extend the core toolkit with skills for a specific technology. See the table below, and run one line per pack.
npx skills add robot-denny/cantrip/skills/umbraco-17 --skill '*' --agent claude-code -y

# 3. Register the three reviewers so /code-review runs them in parallel (as opposed to sequentially).
New-Item -ItemType Directory -Force .claude\agents
Get-ChildItem .claude\skills\reviewer-discipline\agents\*.md |
  Where-Object { -not (Test-Path ".claude\agents\$($_.Name)") } |
  Copy-Item -Destination .claude\agents\
```

### Which packs to add

Packs are optional and independent. Take any combination, or none. Swap the pack name into step 2
and run that line once per pack.

| Pack | Add it when |
|---|---|
| `umbraco-17` | The project is an Umbraco 17 site |
| `umbraco-cloud` | The project runs Umbraco Deploy, on Cloud or on your own servers |
| `dotnet` | The project is C# or .NET, whether or not there is a CMS |
| `optimizely-12` | The project is an Optimizely CMS 12 site |

A pack you install but never use still costs a little context, so skip the ones that do not apply.
[What a reference costs](#packs--optional-add-on-references) has the numbers.

### Setup

Then cast `/setup` in Claude Code. Setup configures the toolkit for your project. It reads what it can from your repo, and writes the results into the `.agents/config/` folder: three files and a `reviewer-rules/` folder holding your paths, your existing commands, and your team's coding standards.

These files are yours to own and edit. They are committed, so what you fill in applies for your teammates too. You can re-run `/setup` or customize the config files at any time. [What you own](docs/concepts.md#what-you-own) explains what goes in each file.

Nothing is required to configure. A fresh install works before `/setup` runs.

For verifying the install, name collisions with commands you already have, and other install options, see [Installing in detail](docs/installing.md).

---

## The spellbook

Verbs are spells, cast with `/<name>`. They are invisible to the model and run only when you ask for
them by name.

| Spell | What it does |
|---|---|
| [/explore](skills/core/spellbook/explore/SKILL.md) | Interview-driven discovery *before* a decision. Widens the option space instead of narrowing it. |
| [/spec](skills/core/spellbook/spec/SKILL.md) | Turns an idea into a spec with acceptance criteria, draft BDD scenarios, and a work-type classification. |
| [/plan](skills/core/spellbook/plan/SKILL.md) | Turns a spec into TDD-first steps, each runnable in a fresh context, each with a paste-ready prompt. |
| [/implement-step](skills/core/spellbook/implement-step/SKILL.md) | Runs one plan step in an isolated context, then reports back. Give it a range, `1-3` or `3-`, and it runs those steps in order, one fresh context each. |
| [/feature](skills/core/spellbook/feature/SKILL.md) | Writes or updates a living behavioral doc. Also backfills one from code alone. |
| [/testify](skills/core/spellbook/testify/SKILL.md) | The other half of that doc: `/feature` records what a behavioral doc *claims*, this asks what nothing *proves*. Reports the scenarios no test covers, then writes and runs tests only for the rows you approve. `/testify audit` sweeps the whole project and writes nothing. |
| [/code-review](skills/core/spellbook/code-review/SKILL.md) | Three reviewers in parallel, merged into one report with an ordered action plan. |
| [/commit-message](skills/core/spellbook/commit-message/SKILL.md) | Proposes a message that explains *why*, following your project's own convention. |
| [/retrofit](skills/core/spellbook/retrofit/SKILL.md) | The easy button for a change that skipped the flow — reconciles intent against the diff, then proposes the missing tests and docs. |

**Nine workflow spells, by design.** We've deliberately limited the number of spells to cover the main areas of a typical workflow, rather than create spells for every possible use case. By limiting the number, the intent is to make them more memorable, so you can cast them as needed while you work. There are 9 in place now, with a total of 10 spell slots — so room for 1 more in the core toolkit. 

Stack packs can add more spells. The two spells below are also outside the normal workflow, and are only used to manage Cantrip.

| Spell | What it does |
|---|---|
| [/setup](skills/core/spellbook/setup/SKILL.md) | Configures the toolkit for a project. Run after installing, and again after adding a stack pack. |
| [/update-toolkit](skills/core/spellbook/update-toolkit/SKILL.md) | Updates the installed toolkit behind a git guard, because the bare installer silently overwrites local modifications. |

**Spells chain by suggestion, never invocation.** Every workflow spell ends with a `Next:` line; none of them
calls another. This is what keeps this a toolbox rather than a funnel.

---

## The references

There are plenty of other skills in the toolkit, but they are set up to be references for your AI model. The key here is that **you don't need to invoke them** — the model reaches for one when its description
matches the work in front of it. Reference skills can be told apart from spell skills by their naming convention. The name is typically a noun describing the knowledge they contain.

### Core reference skills — installed with the workflow

| Reference | What it knows |
|---|---|
| [workflow](skills/core/reference/workflow/SKILL.md) | The spine: how work flows from roadmap to feature to spec to plan, and the work-type classification deciding which durable artifacts a change earns |
| [bdd-principles](skills/core/reference/bdd-principles/SKILL.md) | What behavior to specify — Given/When/Then in business language, Example Mapping, specification by example |
| [tdd-principles](skills/core/reference/tdd-principles/SKILL.md) | What a test should *assert* — observable behavior over implementation artifacts, and what counts as a RED→GREEN signal in a project with no harness |
| [reviewer-discipline](skills/core/reference/reviewer-discipline/SKILL.md) | The contract every reviewer follows: scope, severity, evidence, and where two reviewers' domains abut |
| [security-review-rules](skills/core/reference/security-review-rules/SKILL.md) | The OWASP Top 10 categories a security review checks against, what each one looks like inside a change, and which two a change-scoped review cannot reach |
| [memory-discipline](skills/core/reference/memory-discipline/SKILL.md) | How an agent's persistent project memory should be written and calibrated, including recording its own false positives |
| [prose-discipline](skills/core/reference/prose-discipline/SKILL.md) | How toolkit prose should read for an audience that includes non-developers: plain language, sentence rhythm, the em-dash budget, and when magic vocabulary earns its place |
| [design-system-authoring](skills/core/reference/design-system-authoring/SKILL.md) | How to write your project's *own* design-system skill, so an agent conforms to your visual system instead of inventing a look |
| [test-content-principles](skills/core/reference/test-content-principles/SKILL.md) | Which variations of a component a QA test page shows, how a recipe records them, and what the project's builder owes a recipe. A pack's `/test-content` spell applies it, and its template is the starting point for a project's QA-owned rules file |

`design-system-authoring` is a skill for writing skills. Your visual conventions are your own, so instead of
shipping design rules you would have to fight, the toolkit walks you through writing down the rules
you already have.

### Packs — optional add-on references

Packs extend core and layer in references for a particular tech stack, so the model follows that platform's established
practices instead of averaging across everything it has read, or getting confused across versions. The packs today emerged from our own use, and cover Umbraco,
Optimizely and .NET. 

To learn more about stack packs, see
[ADR 0015](adr/0015-what-a-stack-pack-is-and-what-it-owes.md).

### `umbraco-17` pack

Version-pinned: the major is in the pack name, because Umbraco majors break — a new major can change
the options, the constraints, and what counts as good practice.

| Unit | Kind | What it does |
|---|---|---|
| [umbraco-17-starter-facts](skills/umbraco-17/reference/umbraco-17-starter-facts/SKILL.md) | reference | Verified platform facts that are easy to get wrong and **fail silently** — Management API shapes, unset-versus-false property behavior, AI and Search configuration traps |
| [umbraco-17-planning](skills/umbraco-17/reference/umbraco-17-planning/SKILL.md) | reference | How to inspect live backoffice schema before designing schema steps, and which authoritative extension skill to route each kind of work to |
| [umbraco-17-review-rules](skills/umbraco-17/reference/umbraco-17-review-rules/SKILL.md) | reference | CMS-specific review surfaces — rendering security, alias traps, per-request cost, editor-authored accessibility |
| [umbraco-17-feature-backfill](skills/umbraco-17/reference/umbraco-17-feature-backfill/SKILL.md) | reference | Reverse-engineering behavioral docs from Umbraco code when no spec exists |
| [umbraco-17-audit-patterns](skills/umbraco-17/reference/umbraco-17-audit-patterns/SKILL.md) | reference | Whether an existing Umbraco solution is idiomatic — composition, schema-as-code discipline, block and content-access patterns, decoupled-frontend readiness |
| [umbraco-17-guide-scaffolding](skills/umbraco-17/reference/umbraco-17-guide-scaffolding/SKILL.md) | reference | The document types an editor-facing guides section needs, the showcase element types a styleguide page is built from, which field the tooling may write and which stay a person's, and what the guide audit prints — **you create the document types; nothing here does it for you** |
| [umbraco-17-block-authoring](skills/umbraco-17/reference/umbraco-17-block-authoring/SKILL.md) | reference | The discipline one block is built under, whether planned or cast: the test that proves an element type exists before it is created, copying the closest existing block and what to do when there is none, palette choice as the project's decision, and the definition of done |
| [umbraco-17-guide-generator](skills/umbraco-17/reference/umbraco-17-guide-generator/SKILL.md) | reference | A blueprint for a backoffice dashboard that generates and refreshes editor guides as a port of `/guide`'s script: the commands and tests that keep the two equal, previews saved only as drafts, ignore and mark up to date, the model key as a per-environment secret, and who may use it — **you build the dashboard; the toolkit ships the design** |
| [umbraco-17-test-content-builder](skills/umbraco-17/reference/umbraco-17-test-content-builder/SKILL.md) | reference | Blueprint for the project-side builder that turns test-content recipes into QA test pages: its modules, the services each uses, and the stored value formats the backoffice accepts — **you build it once through `/spec` and `/plan`; nothing here builds it for you** |
| [/block](skills/umbraco-17/spellbook/block/SKILL.md) | spell | Creates a block through a test-first workflow — failing test, element type, view, palette membership |
| [/guide](skills/umbraco-17/spellbook/guide/SKILL.md) | spell | Writes editor-facing guide pages from the schema a component already declares, and audits which components have none. Can also mark a component as needing no guide, or mark a stale guide up to date. Reads schema from Deploy artifacts, uSync, or a live instance — **it proposes and never writes until you approve** |
| [/styleguide](skills/umbraco-17/spellbook/styleguide/SKILL.md) | spell | Writes a guide page whose showcase sections read the project's design tokens live, so the palette and type scale it shows stay current without a regeneration — **it stops unless a design system is already in place (a token layer a rendered page can read, and an existing view to take conventions from), and names the remedy for whichever half is missing** |
| [/umbraco-edit](skills/umbraco-17/spellbook/umbraco-edit/SKILL.md) | spell | Edits content through the Management API from outside the backoffice |
| [/test-content](skills/umbraco-17/spellbook/test-content/SKILL.md) | spell | Writes or refreshes the test-content recipe for one block or page type, asking about every gray area, and checks it with the builder's validator. **It writes the recipe only; the project's builder builds the pages** |

**Before the first `/guide` cast on a project with no guides section**, the four document types and
two templates it needs have to exist — the pack documents that schema and deliberately does not
create it. [docs/runbooks/umbraco-17-guides-section.md](docs/runbooks/umbraco-17-guides-section.md)
walks a person through it.

### `umbraco-cloud` pack

Versionless: Umbraco Deploy behaves the same across CMS majors, so releases are annotated per feature
instead. Deploy is also licensed on its own, so this pack applies to a self-hosted install that runs
it — **it is not Cloud-only despite the name.**

| Unit | Kind | What it does |
|---|---|---|
| [umbraco-deploy-facts](skills/umbraco-cloud/reference/umbraco-deploy-facts/SKILL.md) | reference | How `.uda` artifacts are written and read, why files and an environment's database drift apart, which dashboard control genuinely imports, and the API calls that clear stuck entries |
| [/check-uda](skills/umbraco-cloud/spellbook/check-uda/SKILL.md) | spell | Finds Deploy schema conflicts and drift before they reach a commit |

### `optimizely-12` pack

Version-pinned, like `umbraco-17`: Optimizely CMS majors break, so a CMS 13 project gets an
`optimizely-13` pack rather than a branch inside this one.

| Unit | Kind | What it does |
|---|---|---|
| [optimizely-12-test-content-builder](skills/optimizely-12/reference/optimizely-12-test-content-builder/SKILL.md) | reference | Blueprint for the project-side builder that turns test-content recipes into QA test pages: its modules, the CMS 12 APIs each uses, blocks kept in each test page's own assets folder, and the publishing side effects a build meets — **you build it once through `/spec` and `/plan`; nothing here builds it for you** |
| [/test-content](skills/optimizely-12/spellbook/test-content/SKILL.md) | spell | Writes or refreshes the test-content recipe for one block or page type, read from its content type class, and checks it with the builder's validator. **It writes the recipe only; the project's builder builds the pages** |

### `dotnet` pack

Versionless: .NET and C# majors add rather than break, so each newer form says when it arrived.

| Unit | Kind | What it does |
|---|---|---|
| [dotnet-conventions](skills/dotnet/reference/dotnet-conventions/SKILL.md) | reference | Writing C# — naming, async and cancellation, structured logging, serialization, nullability, and which style questions belong to your project rather than the toolkit |
| [dotnet-review-rules](skills/dotnet/reference/dotnet-review-rules/SKILL.md) | reference | Reviewing a C# diff, on the same severity scale every reviewer uses |
| [codebase-audit](skills/dotnet/reference/codebase-audit/SKILL.md) | reference | A five-pillar written assessment of a .NET codebase — hygiene, separation, documentation, resilience, refactorability — staged to its lifecycle and framework-neutral, with an optional head-to-head against a second repo |

**What a reference costs.** Its *description* sits in context from the moment you install it; only
its *body* loads when triggered. So an installed reference you never use is cheap rather than free.
Each description costs roughly 100 to 150 tokens, which puts the three `dotnet` units at about 420
and the whole toolkit in the low thousands. That's the reason packs are meant to be opt-in.

---

## How it works

The reasoning behind the toolkit's shape — the two kinds of document and why, how review is guarded,
and how core, packs, and your project layer together — is in **[docs/concepts.md](docs/concepts.md)**.

What your project looks like once installed, and what this repository looks like from the inside,
is in **[docs/layout.md](docs/layout.md)**.

---

## Installing in detail

[Quick start](#quick-start-claude-code) covers a first install on a project. **[docs/installing.md](docs/installing.md)**
covers the rest: verifying what landed, installation options, installing for other AI tools, name
collisions with commands you already have, and making future updates.

---

## Recommended companions for the `umbraco-17` pack

The pack **routes** backoffice-extension and testing work to two external skill sets rather than
duplicating what they already cover. They are **recommended, not required** — the pack works without
them, but is improved if you connect them.

| Skill set | What the pack routes to it |
|---|---|
| `umbraco-cms-backoffice-skills` | Dashboards, property editors, workspaces, trees, the context API, entry points, entity actions, block editor views |
| `umbraco-cms-backoffice-testing-skills` | End-to-end and integration test setup for backoffice extensions |

Both come from one Claude Code plugin marketplace, `umbraco/Umbraco-CMS-Backoffice-Skills`, added with
`/plugin` rather than `npx skills`:

```json
"enabledPlugins": {
  "umbraco-cms-backoffice-skills@umbraco-backoffice-marketplace": true,
  "umbraco-cms-backoffice-testing-skills@umbraco-backoffice-marketplace": true
}
```

**Enable them in the project's `.claude/settings.json`, not only in your user settings.** Both work for
you; only the committed one works for your teammates. A user-level enablement is the classic
works-on-my-machine gap — your plans get the extension guidance and theirs do not. `/setup`
reports which are enabled and where from.

**Not using Claude Code?** The same two skill sets install through the Skills CLI instead, with a
per-tool `-a` flag. Umbraco documents the commands for Cursor, GitHub Copilot and Windsurf in
[Backoffice Skills](https://docs.umbraco.com/umbraco-in-ai/agent-skills/backoffice-skills). That flag
matters there for the same reason the install option matters here: without it, the skills are
symlinked into every agent directory the CLI can find.

---

## Acknowledgments

Two units here are adaptations of skills published by
**[Matt Pocock](https://github.com/mattpocock/skills)** (MIT):

| This toolkit | Adapted from |
|---|---|
| [tdd-principles](skills/core/reference/tdd-principles/SKILL.md) | the `tdd` skill — what a good test asserts, tautological tests, vertical slicing |
| [/explore](skills/core/spellbook/explore/SKILL.md) | the `grill-me` skill — one question at a time, walking the decision tree branch by branch, looking before asking |

Both were re-expressed and extended rather than copied, and what was deliberately *not* carried over is
recorded with the reasoning in [ADR 0013](adr/0013-attribution-for-adapted-external-work.md). Credit is
given here because it is owed as courtesy, and because a borrowed rule is easier to re-check when you
know it was borrowed.

## License

MIT — see [LICENSE](LICENSE). Install it, vendor it, edit your copy, ship it in client work.

Copyright is held by Diagram; the repository is personally administered. The MIT grant is the same
either way — see [ADR 0007](adr/0007-repository-ownership.md) if you are curious why they differ.

## Contributing

This repo is public but used for commercial projects. Content harvested from client work is scrubbed
of client-identifying information **before** it is committed — see [AGENTS.md](AGENTS.md).
`scripts/check-contract.sh` enforces that plus the layer contract. Enable it as a pre-commit hook once
per clone with `git config core.hooksPath .githooks`.

Decisions are recorded as ADRs in [adr/](adr/); user-visible changes go in
[CHANGELOG.md](CHANGELOG.md). What is planned next is in [ROADMAP.md](ROADMAP.md).
