# blend

A Claude Code, Codex and Grok Build plugin with one skill: a
project-setup checklist. It runs only when you ask for it; nothing is
injected into your sessions. Packaged as a plugin marketplace.

## Skill

| Skill               | What it does |
| ------------------- | ------------ |
| blend:project-setup | A checklist run against the current repo: vulnerability gate in CI (SBOM, OSV-Scanner, KEV/EPSS policy), Dependabot or Renovate, required checks, secret scanning, SAST, workflow hygiene, code and data licenses, third-party notices, privacy, SECURITY.md and repo basics. Reports present/missing first, then adds only what you pick. Use it on every new project. |

## Structure

```
.claude-plugin/marketplace.json     # Claude Code marketplace catalog
.agents/plugins/marketplace.json   # Codex marketplace catalog
.github/workflows/ci.yml            # CI: the skill checks and shellcheck
.github/dependabot.yml              # weekly GitHub Actions updates
LICENSE                             # MIT
SECURITY.md                         # how to report a vulnerability
.gitignore                          # local settings
plugins/blend/                      # the "blend" plugin
├── .claude-plugin/plugin.json
├── .codex-plugin/plugin.json
└── skills/
    └── project-setup/SKILL.md
tests/check-skills.sh               # line budgets, no stale references
```

## Usage

### Codex

From this checkout, install the local marketplace and plugin:

```bash
codex plugin marketplace add .
codex plugin add blend@blend
```

To install from GitHub instead, replace `.` with `sstoehrm/blend` in the
marketplace command. Start a new session after installation, then ask for
**Blend's project-setup skill**. Select the Blend entry if another plugin
exposes the same name.

#### Updating

First check which source Codex uses for Blend:

```bash
codex plugin marketplace list --json
```

Find the `blend` entry and check `marketplaceSource.sourceType`: `local`
means a checkout on disk; `git` means a Git-backed marketplace managed by
Codex. Both install a **cached copy** of the plugin. Editing or pulling
the source alone does not refresh that installed copy.

**Local checkout** (`codex plugin marketplace add .`): update the checkout
shown in `marketplaceSource.source`, then reinstall from it. For the latest
merged changes, run in that checkout:

```bash
git switch main
git pull --ff-only
codex plugin add blend@blend
```

During local development, keep your working branch and run only the last
command to install its current files. `marketplace upgrade` does not pull
or update a local checkout.

**Git-backed marketplace** (`codex plugin marketplace add sstoehrm/blend`):
refresh Codex's marketplace snapshot, then reinstall the plugin:

```bash
codex plugin marketplace upgrade blend
codex plugin add blend@blend
```

If the marketplace was installed with a pinned ref, the refresh follows
that ref; it does not switch to `main`.

Check the installed version, then start a **new Codex thread/session**:

```bash
codex plugin list --marketplace blend
```

An existing conversation keeps its previously loaded skill instructions.
Keep versions in both plugin manifests in sync when releasing changes.

These commands were checked against Codex CLI `0.153.4`. Its
[installer](https://github.com/openai/codex/blob/rust-v0.153.4/codex-rs/core-plugins/src/store.rs)
replaces the cached plugin on `plugin add`, including when the version is
unchanged.

Codex packaging follows the official
[plugin documentation](https://developers.openai.com/codex/plugins/build).

### Grok Build

Grok Build reads blend's Claude Code manifest as is. Install it from
GitHub:

```bash
grok plugin install sstoehrm/blend#plugins/blend --trust
```

Or add the repo as a marketplace (`grok plugin marketplace add
sstoehrm/blend`) and install blend from `/plugins`. Update with
`grok plugin update blend`. If blend is installed in Claude Code, Grok
also picks that copy up.

Versions before 0.13.0 wrote `~/.grok/rules/blend.md`, which Grok loads in
every session. Updating doesn't remove it; delete it by hand.

### Claude Code

Add the marketplace and install the plugin:

```bash
claude plugin marketplace add sstoehrm/blend
claude plugin install blend@blend --scope user
```

Or in a Claude Code session:

```
/plugin marketplace add sstoehrm/blend
/plugin install blend@blend
```

The marketplace tracks GitHub, so picking up skill edits means publishing
them first — and bumping the version in both plugin manifests,
since the installed plugin only re-fetches on a version change:

```bash
git push                                # publish the edits (version bumped)
claude plugin marketplace update blend  # refresh the catalog
claude plugin update blend@blend        # re-fetch the installed plugin
```

Skills register at session start — restart the session after updating.

## Adding a skill

Create `plugins/blend/skills/<skill-name>/SKILL.md`:

```markdown
---
name: skill-name
description: Use when <triggering conditions — not a workflow summary>.
---

Instructions shared by Claude Code, Codex and Grok Build.
```

Add it to the line budgets and skill set in `tests/check-skills.sh`.
Validate before committing:

```bash
sh tests/check-skills.sh
claude plugin validate .
```

## License

MIT (`LICENSE`) for the whole repo, skill text included.

blend collects no data.
