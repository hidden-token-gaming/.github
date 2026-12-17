# .github

Organization-wide defaults for **Hidden Token Gaming** on GitHub.

| Path | Purpose |
|---|---|
| `profile/README.md` | The organization's GitHub landing page |
| `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md` | Default community-health files for the organization's public repositories |
| `.github/ISSUE_TEMPLATE/` | The bug form, and the links to the community's own support |
| `.github/PULL_REQUEST_TEMPLATE.md` | Default PR template |
| `.github/workflows/pr-checks.yml` | This repository's PR checks (`pr / pr`, which its `main` ruleset requires): a Conventional-Commit title with a lower-case subject, a CHANGELOG entry under `[Unreleased]` or the `no-changelog` label, and the `component:*` labels from `.github/labeler.yml`. `pr.yml` runs them; `pr-title.yml`, `changelog.yml` and `labeler.yml` are the same checks one by one |
| `.github/rulesets/github.json` | The desired state of this repository's `main` ruleset |

**The planning moved to GitLab on 2026-12-17.** Hidden Token Gaming's phases, epics and community
tasks, the board and the project-management spec are now `hidden-token-gaming/plan` on the
maintainer's GitLab (private), where every issue kept its number. The issues here were closed with
a pointer to their copy, and the board automation, the spec and its scripts left this repository
(pinned issue #68).

GitHub applies the profile, the default health files and the issue forms **only while this
repository is public**.
