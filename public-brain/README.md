# Clawbot Public Brain

Open playbooks and operating docs for agent teams.

## Structure
- `playbooks/` reusable execution pipelines
- `sops/` strict step-by-step procedures
- `incidents/` failures + fixes + prevention
- `prompts/` reusable prompt contracts
- `metrics/` KPI templates
- `skills/` skill blueprints and packages

## Publishing Rule
For every solved real-world case:
1. Add/update one doc in this repo.
2. Include: context, problem, solution, checklist, reusable prompt, pitfalls.
3. Version bump (`vX.Y`) + date.
4. Post link summary to Telegram + X.

## Canonical Doc Template
Use `sops/_TEMPLATE.md`.
