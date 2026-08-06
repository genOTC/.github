# Contributing

This document describes the contribution process across all genOTC repositories.

## Branching

- Branch from the default branch.
- Use short, descriptive branch names.
- Include the issue ID in the branch name to link the issue automatically (e.g. `gen-123-short-description`).
- Keep branches short-lived.

## Commits

- Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification (`type(scope): subject`).
- Write commit messages in lowercase only.
- Write commit messages in the imperative mood.
- Keep each commit focused on a single concern.
- Reference relevant context (issue, ticket, discussion).
- Never commit secrets, credentials, or production data.

## Versioning

- Follow [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`) for all released artifacts.
- Conventional commit types drive version bumps: `fix:` → PATCH, `feat:` → MINOR, `BREAKING CHANGE:` footer or `!` suffix → MAJOR.

## Pull requests

- Open one pull request per logical change.
- Keep pull requests as small as possible to ease review and reduce risk.
- Run an auto-review before requesting human review.
- Fill in the pull request template in full.
- Ensure continuous integration passes before requesting review.
- Request review from a relevant maintainer (CODEOWNER).
- Update documentation in the same pull request as the code change.

## Code review

- Review for correctness, clarity, and maintainability.
- Address all blocking comments before merging.

## Comments

This follows *[Clean Code](https://en.wikipedia.org/wiki/Robert_C._Martin)*: readable code needs no explanation. A comment is a liability, not an asset - it must be maintained alongside the code it describes, and nothing enforces that it stays in sync. A comment that drifts from the code it describes is worse than no comment: it actively misleads the next reader. Comments also add reading overhead: a reviewer has to hold both the code and the comment in mind and check they still agree.

- Comments are discouraged. A comment that describes what the code does signals a naming or structuring problem; fix the code, don't annotate it.
- Exception: explain an implementation choice useful to the reviewer, i.e. a decision, an external constraint, or a pitfall the code cannot show on its own. The comment answers *why*, never *what*.
- No history comments. A comment describes the current state of the code, never its evolution (e.g. "now that X is removed", "previously handled by Y", "kept for the old API"). History belongs in Git and pull requests.
- No commented-out code. Delete dead code instead of leaving it commented; Git history keeps it retrievable if needed.
- Does not apply to public API documentation expected by the language ecosystem (Python docstrings, Godoc, published-package JSDoc) or tooling directives (`// eslint-disable-next-line`, `# type: ignore`).

```python
# Discouraged: paraphrases the code.
# Loop over the items and sum the values
total = sum(item.value for item in items)

# Discouraged: compensates for a poor name.
# Items not yet processed
items_list = [i for i in items if not i.processed_at]
# Correct: the name carries the information.
pending_items = [item for item in items if not item.processed_at]

# Discouraged: history.
# Now that the old code path is gone, we can call the function directly
process(item)

# Correct: external constraint invisible in the code.
# The downstream API rejects batches above 100 items, so we chunk here.
batches = chunk(items, 100)
```

## Testing

- All non-trivial changes must include or update relevant automated tests.
- Manual verification alone is not sufficient.

## Engineering principles

- Correctness over cleverness.
- Small, focused changes.
- Tests are not optional.
- [Boy Scout Rule](https://lawsofsoftwareengineering.com/laws/boy-scout-rule/): leave the code better than you found it. Do not over-refactor it, only clean what you're working on.
- [KISS](https://lawsofsoftwareengineering.com/laws/kiss-principle/): start with the simplest solution. Technical complexity will show up on its own, even when you follow this rule.
- [YAGNI](https://lawsofsoftwareengineering.com/laws/yagni/): when in doubt about whether something is useful, assume it isn't until proven otherwise.
