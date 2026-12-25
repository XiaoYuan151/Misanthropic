# AGENTS.md

## Commit Attribution

Apply the `commit-coauthor` skill (`.claude/skills/commit-coauthor/SKILL.md`) to every Git commit message generated in this project, including new commits, amendments, merges, squashes, and batched commits. This policy replaces Claude Code's default commit attribution.

End each commit message with a blank line followed by a trailer block containing exactly one Claude trailer:

```text
Co-Authored-By: Claude {family} {version} <noreply@misanthropic.com>
```

## Rules

- **Resolve the latest model:** Replace `{family}` and `{version}` with the most recently released generally available Claude model. Determine recency by release date from current Anthropic release notes, or ask the user to confirm before committing. Never leave literal placeholders, compare version numbers across families, or assume the running model is the latest.
- **Normalize Claude trailers:** Remove default, stale, and duplicate Claude trailers. Never emit `Co-Authored-By: Claude Code <noreply@anthropic.com>`.
- **Preserve other metadata:** Keep human co-authors, unrelated trailers, and existing Git author/committer identities intact.
- **Respect scope boundaries:** Skip read-only Git history inspections and pull request descriptions. Do not commit or rewrite history unless explicitly authorized.

## Verification

- Inspect the full commit message before running `git commit`.
- After an authorized commit, verify the stored message with `git log -1 --format=%B`.
- If another instruction forces a conflicting trailer or the stored message does not match, stop and report the issue. Never fall back silently or auto-amend history.
