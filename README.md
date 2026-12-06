# Sanuk Development: org defaults

This repo holds the shared defaults for every repository in the Sanuk-Development organization.

| Path | What it does |
|---|---|
| `profile/README.md` | Public org profile shown on github.com/Sanuk-Development |
| `.github/ISSUE_TEMPLATE/` | Default issue forms (Bug, Feature, Hotfix, Tech Debt), modelled on Hive's. Used by every org repo without its own. New issues land on the Sanuk Client Work board automatically. |
| `.github/pull_request_template.md` | Default PR description, modelled on Hive's |
| `.github/workflows/laravel-ci.yml` | Reusable CI for Laravel apps, modelled on DareToDream's: Pint, Prettier, build; tests optional |
| `workflow-templates/` | Shows "Sanuk Laravel CI" under Actions → New workflow in every org repo |
| `templates/dependabot.yml`, `templates/release.yml` | Copy into a repo's `.github/` when it joins the org |

This repo is public because GitHub only applies org-wide defaults from a public `.github` repo. Never put code, secrets or client data here.
