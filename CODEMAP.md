# CODEMAP

A public, provider-neutral hackathon prep kit: a sprint playbook, reusable agent skills, templates and dated event briefs. The only code is `scripts/install-codex-skills.sh`. There are no tests or CI. Checked by `python check_codemap.py`.

## Layout

| Dir | Purpose |
| --- | --- |
| `docs/` | Playbook (`docs/PLAYBOOK.md`), setup (`docs/SETUP.md`), event-day strategy, safe use |
| `skills/` | Skill sources (one SKILL.md per folder) |
| `events/` | Dated event briefs, prep checklists, source ledgers |
| `templates/` | Planning and submission templates |
| `scripts/` | `scripts/install-codex-skills.sh` copies `skills/` into the ignored .agents/skills folder |

`.claude/skills/` is the tracked Claude Code mirror of `skills/`; keep the two in sync.

## Features

| Feature | Code | Entry point | Tests | Verify |
| --- | --- | --- | --- | --- |
| Sprint playbook | `docs/PLAYBOOK.md`, `docs/EVENT_DAY_STRATEGY.md` | `README.md` | none | links resolve |
| Agent skills | `skills/`, `.claude/skills/` | `skills/scope-to-demo/SKILL.md` and siblings | none | `diff -r skills .claude/skills` prints nothing |
| Codex skill install | `scripts/install-codex-skills.sh` | `bash scripts/install-codex-skills.sh` | none | .agents/skills populated |
| Event briefs | `events/` | `events/nebius-build-week-berlin-2026/README.md` and siblings | none | each brief has a sources.md or dated sources |
| Templates | `templates/` | `templates/project-brief.md` | none | none |

## Where to fix X

| Bug class | Look here first |
| --- | --- |
| Skill differs between Claude and Codex | `skills/` (source), then mirror to `.claude/skills/` |
| Event fact outdated | that event's sources.md, then its README.md |
| Setup step wrong | `docs/SETUP.md` |

## Commands

| Task | Command |
| --- | --- |
| Install Codex skills | `bash scripts/install-codex-skills.sh` |
| Codemap | `python check_codemap.py` |
