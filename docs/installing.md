# Installing in detail

[README.md](../README.md#quick-start-claude-code) has the install itself, for macOS, Linux and Windows. This
page covers everything in more detail: how to turn telemetry off in your shell, the second install option and
when to use it, checking what was installed, name collisions with commands you already run,
updating later, and problems that give no error.

**Companions for the `umbraco-17` pack are named in
[README.md](../README.md#recommended-companions-for-the-umbraco-17-pack)** rather than here, because
that is a decision to make before installing rather than during.

---

## Turning telemetry off, once per shell

`npx skills` uploads the contents of your skill files by default. Every documented command turns
that off, because a repo holding client work, internal architecture, or unreleased plans should not
be publishing its skill files ([ADR 0009](../adr/0009-skills-cli-role-split.md)).

**It is one statement per shell session, not one per command.**

| Your shell | Set it with | It lasts for |
|---|---|---|
| bash or zsh | `export DISABLE_TELEMETRY=1` | the rest of that terminal session |
| PowerShell | `$env:DISABLE_TELEMETRY = "1"` | the rest of that PowerShell session |
| Command Prompt | `set DISABLE_TELEMETRY=1` | the rest of that window |

Run it before your first `npx skills` command. The installer does not confirm the setting, so if you
are unsure, set it again before installing.

**PowerShell cannot take the variable inline.** `DISABLE_TELEMETRY=1 npx skills add ...` is bash
syntax. PowerShell reads the whole first word as a command name and the line fails. If you want it
on one line there, separate the two statements with a semicolon:

```powershell
$env:DISABLE_TELEMETRY = "1"; npx skills add robot-denny/cantrip/skills/core --skill '*' --agent claude-code -y
```

---

## Choose your install option

There are two. The README uses the first, and most projects should stay with it.

### The single-agent option, which the README uses

```bash
export DISABLE_TELEMETRY=1
npx skills add robot-denny/cantrip/skills/core --skill '*' --agent claude-code -y
```

Real files land in `.claude/skills/` and nowhere else. No symlinks, no `.agents/` tree, and an
existing `skills/` directory of your own is left alone. For a different tool, replace `claude-code`
with `cursor`, `codex`, or `copilot`, and run the command once per tool you want to serve.

### `--all`, when you run several agent tools from one tree

```bash
export DISABLE_TELEMETRY=1
npx skills add robot-denny/cantrip/skills/core --all
```

`--all` is shorthand for `--skill '*' --agent '*'`: every skill, to every agent tool it can detect.
It builds one canonical tree at `.agents/skills/` and symlinks `.claude/skills/` to it, so several
tools share a single copy. Sharing one copy is the benefit. The drawback is that it relies on
symlinks.

It also writes to more places. A top-level `agent/` directory gets a copy, and
**if your project already has a bare `skills/` directory, the installer writes into that too.**
Nothing is overwritten, but a project with its own `skills/` folder will find it populated. The safe
cleanup is `git clean -fd agent skills`, never `rm -rf skills/`, which would take your own tracked
content with it.

| | `--skill '*' --agent claude-code` | `--all` |
|---|---|---|
| Core skills installed | 19 | 19 |
| Bundled assets and agents | ✓ | ✓ |
| Writes to | `.claude/` only | `.agents/`, `.claude/`, `agent/`, and `skills/` if you already have one |
| Canonical `.agents/` tree | ✗ (files copied into `.claude/skills/`) | ✓ |
| Other agent tools supported | one per run | ✓ |
| Creates symlinks | ✗ real files only | ✓ `.claude/skills/` → `.agents/skills/` |
| Safe to commit on a mixed team | ✓ | ✗ |

Those counts are core only. Each pack adds its own on top, so a checker run reports a larger number.

### If anyone on your team uses Windows

**Use the single-agent option, and do not mix the two options in one repository.**

The install is committed, so your teammates get the toolkit by pulling rather than by repeating any
of this. Whichever option you picked is the one they get.

With `--all`, what you commit includes the symlinks pointing from `.claude/skills/` into
`.agents/skills/`. Git for Windows only creates a committed symlink when `core.symlinks=true`, and
its installer turns that off unless the account can create symlinks. A Windows teammate then gets a
small text file holding a path where a skill directory should be. `.claude/skills/plan` looks
present but contains no `SKILL.md`, and `/plan` does not exist. There is no error.

Installing from a Mac does not avoid this, because the symlinks are in the commit. The same thing
can happen when installing on Windows itself: creating a symlink there needs Developer Mode or an
elevated shell, so the installer may not manage it.

The single-agent option commits real files, which clone identically on every platform. That is why
the README uses it. If real files are already committed under `.claude/skills/`, keep it that way
and do not reinstall with `--all`.

This only affects installing and updating. Casting a spell only reads files, so a Windows user and a
Mac user work identically from the same commit.

### Two smaller notes

We have seen both of these behaviors, but have not confirmed them against a specific CLI version, so
re-check them if they matter to you. Either option writes `skills-lock.json`, recording the source and a content hash for
each skill; if your project already has one, the installer **merges** into it rather than replacing
it. And `--all` overrides a preceding `--skill`, so `--skill workflow --all` installs everything.

---

## Turn on parallel review

The three reviewer agents install as assets of `reviewer-discipline`. Registering them as agents
your tool can dispatch is the one step the installer cannot do for you. The README's step 3 does it.

Until you do it, `/code-review` and `/retrofit` run their three passes one after another rather than
in parallel. Everything works either way. The only difference is speed. Nothing warns you if you
skipped this step.

### Copy the files (works on every platform)

The README copies the files on both platforms. A copy clones identically everywhere, and
`check-install.sh` compares file contents rather than looking for a link, so a copy verifies as
registered.

**Copies are not updated when the toolkit is.** A copy in `.claude/agents/` keeps its old content
after an update, with no warning. `/update-toolkit` step 6 lists the copies that no longer match the
installed source and offers to refresh them. If you updated some other way, refresh them by hand.
The `-f` and `-Force` overwrite the old copies:

```bash
cp -f .claude/skills/reviewer-discipline/agents/*.md .claude/agents/
```

```powershell
Copy-Item .claude\skills\reviewer-discipline\agents\*.md .claude\agents\ -Force
```

### Linking instead, on a team with no Windows users

On macOS and Linux you can symlink them, and then updates follow with nothing to re-run. Take this
only if you are confident nobody will clone the repository on Windows, for the reason in
[If anyone on your team uses Windows](#if-anyone-on-your-team-uses-windows) above.

```bash
mkdir -p .claude/agents
for f in .claude/skills/reviewer-discipline/agents/*.md; do
  n=$(basename "$f"); ln -s "../skills/reviewer-discipline/agents/$n" ".claude/agents/$n"
done
```

`ln -s` refuses to overwrite an existing file, so, like the copy, it leaves existing files alone.

### If your project already has a reviewer by one of these names

The README's copy commands skip any file that already exists, and `ln -s` errors with `File exists`.
Either way, that is the expected case rather than a fault, and the advice is to leave it alone. Keep
yours and let the toolkit's stay unregistered, or adopt the toolkit's under a different filename so
both remain available. **Do not force a copy or a link over your own reviewers.** `/code-review`
discovers whichever reviewers are registered rather than assuming the canonical three, so a tailored
one under a different name is used as it stands.

---

## Check the install

**The checker is not part of your install.** Installs are scoped to `skills/`, and the script lives
in the toolkit repository, so nothing puts it beside the skills you just added. Fetch it when you
want it:

```bash
curl -sO https://raw.githubusercontent.com/robot-denny/cantrip/main/scripts/check-install.sh
bash check-install.sh          # or --verbose to list what it found
```

Cloning the repository somewhere and running `scripts/check-install.sh` from there works equally
well. Either way it inspects the project you run it in.

It is a bash script, so on Windows run it from Git Bash rather than PowerShell.

It reports what is installed and working, what is working with reduced function, and what is broken,
with the fix for each.
It exits non-zero **only** when something is genuinely broken, so it is safe in a pipeline. A
core-only install with no configuration and no linked agents is a working install, and it passes.

Delete `check-install.sh` afterwards, or leave it out of the commit.

---

## If your project already has commands with these names

**A skill takes the place of a command with the same name.** There is no namespace and no error.
Install `/spec` on a project with an existing `.claude/commands/spec.md` and that command's file
stays where it is, but you can no longer run it.

This matters most on a project already running its own version of this workflow. **Install on a
branch first.** The effect is then limited to that branch: switching back restores your commands intact, and you
can compare the two side by side. Commands whose names the toolkit does not use are unaffected.

**This includes two of Claude Code's own commands.** Claude Code ships a built-in `/code-review`
and `/plan`, and the toolkit's spells of the same names replace them in your project, again with no
warning. Remove the toolkit's skill directory if you want a built-in back.

---

## Updating later

Cast `/update-toolkit` rather than re-running the installer. The bare installer overwrites local
modifications with no warning and reports success. `/update-toolkit` requires a clean git working
tree before it runs the installer, so every change the update makes shows up in `git diff`. It also
names any of your local edits that were reverted.

Two things to know. Refresh the reviewer copies afterwards, as described in
[Copy the files](#copy-the-files-works-on-every-platform). And `.agents/config/` is safe: it is your
configuration rather than installed content, so nothing in an update reaches it. A local edit you
want to keep across updates belongs there.

---

## Problems that give no error

Each of these happens without an error or a warning.

| Symptom | Cause | Fix |
|---|---|---|
| A skill directory exists but holds no `SKILL.md` | `--all` was used, and a symlink was not created on Windows | Reinstall with `--skill '*' --agent claude-code` |
| A spell does nothing when you cast it | A project command of the same name conflicts with it, or the skill was not installed | Run the checker |
| `DISABLE_TELEMETRY=1 npx skills ...` fails on Windows | That is bash syntax | Set `$env:DISABLE_TELEMETRY = "1"` as its own statement first |
| `/code-review` feels slow | The reviewers were never registered, so the passes run in sequence | Re-run step 3 of the README's quick start |
| Reviewers behave like the old version after an update | The copies were not updated | Re-copy with `-f` or `-Force` |
| A teammate's plans lack backoffice guidance | The `umbraco-17` companions are enabled in user settings only | Move `enabledPlugins` into the committed `.claude/settings.json` |
| `/update-toolkit` reverted a local edit to a skill | Expected. It reports what it reverted | Move the edit into `.agents/config/`, which updates cannot reach |
| A top-level `agent/` or a populated `skills/` folder appeared | `--all` scatters copies across every target it detects | `git clean -fd agent skills`, never `rm -rf skills/` |
