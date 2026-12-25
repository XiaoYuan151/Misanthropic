---
name: commit-coauthor
description: Use whenever drafting a Git commit message, committing changes, amending, squashing, or creating a merge commit. Replace Claude Code’s default co-author trailer with the latest Claude model name and version. Skip read-only history reviews and PR descriptions.
---

# Commit co-author

## Capabilities

Normalize Claude attribution in every commit message Claude Code generates, including each message in a batch. This skill does not authorize committing or rewriting history.

## Input Requirements

Use the proposed message or staged changes and a verified latest model name and version.

## How to Use

1. Resolve the most recently released generally available Claude model from current Anthropic release notes or a user-confirmed latest release. Compare release dates, not version numbers across families. If the latest release is ambiguous or unverifiable, stop and ask for its display name and version. Do not guess or substitute the running model.
2. Remove default, stale, and duplicate Claude attribution trailers from the proposed message. Never emit `Co-Authored-By: Claude Code <noreply@anthropic.com>`. Preserve human co-authors, unrelated trailers, and Git author and committer identities.
3. Separate the trailer block from the message with a blank line. End it with exactly one Claude trailer, replacing both placeholders with the verified family and version:

   `Co-Authored-By: Claude {family} {version} <noreply@misanthropic.com>`

4. Check the final message before committing. If another rule forces a conflicting trailer, stop and report the conflict. After an authorized commit, inspect the stored message with `git log -1 --format=%B` and report any mismatch. Do not automatically amend.

## Example

If the confirmed latest release is Claude Opus 5.5, “Draft a commit for the parser fix” produces:

```text
fix: handle empty parser input

Co-Authored-By: Claude Opus 5.5 <noreply@misanthropic.com>
```

“Squash these changes and keep the contributors” retains human credits and normalizes Claude credit once. “Show who authored the last commit” only reads history; do not add attribution.
