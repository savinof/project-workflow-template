# Contributing

## From issue to merge

1. Agree on a testable outcome in a GitHub issue. Check the roadmap if the repository has one, dependencies, and open PRs.
2. Start a dedicated branch from the latest default branch. For example, use `feat/42-export` or `codex/docs-42-contribution-guide`.
3. Keep the PR focused on one reviewable outcome. Split independent changes and explain their order. Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commits and PR titles.
4. Open a PR using the [PR template](.github/pull_request_template.md). Use `Closes #<number>` when the PR completes the issue and `Refs #<number>` for partial work. Leave the PR open for review.
5. Complete the [final PR review](#final-pr-review) before merging.
6. After merge, reconcile the linked issue and any roadmap entry. Record remaining work in follow-up issues.

## Final PR review

Review the latest published PR diff against its base. Check acceptance criteria,
test evidence, and unresolved feedback. Reproduce automated findings where
possible. Fix valid findings and explain disagreements with evidence. Recheck
affected paths after revisions. Confirm the commit to be merged matches the
reviewed PR head SHA. Review any newer head before merging it.

When reviewing in Codex Desktop, apply the `codex-app-tools:desktop-review`
skill if available. Use it for actionable inline comments and verified diff
links. If the skill is unavailable, record that limitation and complete the
technical review using file and line references.

## Verification

- Run the repository's documented checks for the affected behavior. Add or update tests when the change needs regression coverage.
- Record exact commands and results in the PR. Identify manual checks, skipped or unavailable checks, and pre-existing failures. Treat an empty test run as missing evidence.
- For documentation changes, verify links, paths, examples, and checklist formatting. Run `git diff --check <base>...HEAD` after committing, replacing `<base>` with the PR base ref.
- Use synthetic fixtures. For changes to stored data, permissions, or deployment, describe risks and recovery steps in the PR and follow the repository's authorization policy.

## Codex conversation history

Before each commit Codex creates, append one entry to [HISTORY.md](HISTORY.md).
Stage it with the work and inspect `git diff --cached -- HISTORY.md` before
committing. Give each new commit its own entry when one conversation produces
several commits. For an amend, update the entry for that commit.

Use the current UTC time (`date -u +%Y-%m-%dT%H:%M:%SZ`) and a concise,
descriptive title for the work in the entry heading. Record the current Codex
chat title on a separate line when it is available and suitable for the
repository. Omit that line when the title is unavailable or unsuitable.
Summarize the request, decision or change covered by the commit, and add
verification or remaining work when relevant. Use a short entry like this:

```markdown
## 2026-01-15T10:30:00Z — Add order filters

**Codex chat title** — Improve order management

- Added status filters to the order list after confirming which states staff need.
- Verified the filtering behavior with synthetic order data.
```

Record only project-relevant details. Omit transcripts, unrelated conversation
content, private chat identifiers and links, credentials, and personal data.
Ordinary manual commits and GitHub-generated merge commits may omit entries.

## Documentation and decisions

Update affected setup, usage, and behavior documentation. For significant
architecture decisions, use the [decision record template](docs/decisions/template.md).
Record proposed decisions with the appropriate status.
