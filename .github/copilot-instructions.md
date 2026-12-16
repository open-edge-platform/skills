# Copilot Instructions

Index of external-facing agent skills for Open Edge Platform products. This repo
does not author skills; it syncs them from product repos listed in
`skills-config.json`.

This file is the single source of truth for agent guidance in this repo.
`AGENTS.md`, `CLAUDE.md`, and `.cursor/rules/repo.mdc` only point here.

## Layout

- `skills-config.json`: single source of truth for which skills to sync
  (product, repo, ref, path, skill names). Validated by `skills-config.schema.json`.
- `.agents/skills/`: synced skills. Generated; do not edit by hand.
- `README.md`: the table between `<!-- BEGIN SKILLS INDEX -->` and
  `<!-- END SKILLS INDEX -->` is generated; do not edit by hand.
- `scripts/update_skills_index.py`: sync and README index generator.
- `scripts/generate_skill_compliance_report.py`: compliance report (CI output).
- `tools/run_multi_cli_eval.py`: multi-CLI skill eval runner (see `tools/README.md`).
- `template/SKILL.md`, `SKILLS_GUIDE.md`, `spec/`: skill authoring references.
- `docs/user-guide/`: user documentation.

## Commands

```bash
python3 -m pip install -r requirements.txt   # check-jsonschema
npm ci                                       # skills CLI (Node >= 22)

check-jsonschema --schemafile skills-config.schema.json skills-config.json
python3 scripts/update_skills_index.py --dry-run
python3 scripts/update_skills_index.py --check-only   # verify configured sources exist
python3 scripts/update_skills_index.py --no-install   # rebuild README index only
```

CI runs the sync daily (`.github/workflows/update-skills-index.yml`) and opens a PR.

## Conventions

- To add, remove, or relocate a skill, edit `skills-config.json` only, then run
  the schema check and `--check-only`. Skill content changes belong in the
  upstream product repo, not here.
- Pin `ref` deliberately (`main` or a release branch); each `(repo, ref)` is cloned once per sync.
- Commits use Conventional Commits and must be signed off (`git commit -s`).
- PR descriptions follow `.github/PULL_REQUEST_TEMPLATE.md`.
- Python 3.12 for scripts; `skills-lock.json` and `skill-compliance-report.md`
  are git-ignored outputs.
- Never commit secrets or confidential information.
