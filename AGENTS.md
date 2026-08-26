# AGENTS.md

## Cursor Cloud specific instructions

This repository ("The Agency") is a curated collection of AI agent persona
definitions written as Markdown files, organized into division directories
(`engineering/`, `security/`, `design/`, `marketing/`, ...). There is **no
compiled application, package manager, or dependency lockfile** — the
"application" is a set of Bash + Python scripts under `scripts/` that validate,
convert, and install those Markdown agents.

### Toolchain
- All required tools are already present in the base image: `bash` (5.2+),
  `python3` (3.12), `jq`, and `git`. There is nothing to `npm install` /
  `pip install`.
- `pwsh` (PowerShell) is **not** installed. It is only needed for the optional
  i18n helper `scripts/i18n/localize-agents-zh.ps1`; every CI check and the
  core convert/install/lint flow run without it.

### Lint / test (mirrors CI in `.github/workflows/`)
Run these from the repo root; each exits non-zero on failure:
- `./scripts/lint-agents.sh` — validates agent frontmatter/structure (errors
  fail; "WARN" lines for missing recommended sections are non-fatal and
  expected across the roster).
- `./scripts/check-divisions.sh` — `divisions.json` vs. dirs/scripts.
- `./scripts/check-tools.sh` — `tools.json` vs. `install.sh`/`convert.sh`.
- `python3 scripts/check-hermes-plugin.py` — validates generated Hermes plugin.
- `./scripts/check-runbooks.sh` — runbook rosters reference real agent slugs.
- `./scripts/check-agent-originality.sh <file.md>` — near-duplicate detection
  (CI runs this only on changed agent files).

### Build / run (the "application")
- Build: `./scripts/convert.sh` regenerates tool-specific output under
  `integrations/<tool>/`. This generated output is **gitignored and must never
  be committed** (only each `integrations/<tool>/README.md` is tracked).
- Run/install: `./scripts/install.sh` copies converted agents into a tool's
  config dir. Use `--no-interactive` in headless/cloud sessions (the wizard
  only shows on a TTY). Examples:
  - `./scripts/install.sh --no-interactive --dry-run` — print the plan only.
  - `./scripts/install.sh --tool claude-code --division engineering --no-interactive`
  - `install.sh` auto-runs `convert.sh` when `integrations/` is missing/stale.

### Gotchas
- Scripts must be executable (`chmod +x scripts/*.sh`); CI also chmods them
  before running.
- Line endings are enforced as LF (see `.gitattributes`); the linter rejects
  CRLF files.
- `strategy/` and `integrations/` are **not** agent divisions — do not add them
  to `AGENT_DIRS` in `lint-agents.sh`/`convert.sh` or to `divisions.json`.
