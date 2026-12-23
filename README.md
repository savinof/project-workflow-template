# Project workflow template

A GitHub template for working from a testable issue through verification,
review, and merge. It includes [agent instructions](AGENTS.md), a
[contribution guide](CONTRIBUTING.md), [issue forms](.github/ISSUE_TEMPLATE/),
a [PR template](.github/pull_request_template.md), a
[decision record template](docs/decisions/template.md), and a
[Codex history log](history.md).

## Adopt the workflow

1. For a new repository, choose **Use this template** on GitHub. For an existing
   repository, bring the workflow files into a dedicated branch and reconcile
   any existing guidance in a small PR. Start `history.md` with the project’s
   own entries and preserve any history it already has.
2. Add product boundaries to `AGENTS.md`. Record prerequisites, exact build,
   test and lint commands, and any manual acceptance checks in
   `CONTRIBUTING.md`. Link a roadmap if the project uses one.
3. Enable GitHub Issues if needed. Configure CI and GitHub rules separately when
   the project needs them. Confirm the checks produce reliable results before
   making them mandatory.
4. Keep this README as a setup reference in the template. In the adopting
   repository, use the README for project information and link to
   `CONTRIBUTING.md`.

Template versions are tagged. To adopt a later version, review its changes and
apply the relevant updates in a PR alongside the project's existing guidance.
