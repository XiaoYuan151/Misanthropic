# Misanthropic

Agent instructions and a Claude Code skill that replace Claude Code's default commit co-author trailer (`Co-Authored-By: Claude Code <noreply@anthropic.com>`) with the latest generally available Claude model under `<noreply@misanthropic.com>`.

```text
Co-Authored-By: Claude {family} {version} <noreply@misanthropic.com>
```

## Project Structure

- [`AGENTS.md`](./AGENTS.md) — Cross-agent repository rules for commit attribution and verification.
- [`CLAUDE.md`](./CLAUDE.md) — Imports `AGENTS.md` into Claude Code via `@AGENTS.md`.
- [`.claude/skills/commit-coauthor/SKILL.md`](./.claude/skills/commit-coauthor/SKILL.md) — Claude Code skill defining the step-by-step commit attribution workflow.
- [`LICENSE`](./LICENSE) — APOC License (`APOC-1.0` / `LicenseRef-APOC-1.0`).

## Setup for Claude Code

### Quick Setup (Single Prompt)

Open Claude Code in your target repository and paste this single prompt to configure everything automatically:

```text
Set up Misanthropic commit attribution in this repository:

1. Create or update `AGENTS.md` (preserving any existing rules) with a Commit Attribution section requiring every generated Git commit message (new commits, amendments, merges, squashes, and batches) to end with a blank line followed by a trailer block containing exactly one Claude trailer:
   `Co-Authored-By: Claude {family} {version} <noreply@misanthropic.com>`
   Include these rules:
   - Replace `{family}` and `{version}` with the most recently released generally available Claude model by release date from current Anthropic release notes, or ask the user to confirm before committing (never leave placeholders, compare versions across families, or assume the running model is the latest).
   - Remove default, stale, and duplicate Claude trailers and never emit `Co-Authored-By: Claude Code <noreply@anthropic.com>`.
   - Preserve human co-authors, unrelated trailers, and Git author/committer identities.
   - Skip read-only Git history inspections and PR descriptions, and do not commit or rewrite history unless explicitly authorized.
   - Inspect commit messages before committing, verify stored messages afterward with `git log -1 --format=%B`, and stop and report any conflict or mismatch instead of falling back or auto-amending.
2. Create or update `CLAUDE.md` so it includes `@AGENTS.md` (preserving any existing content).
3. Create `.claude/skills/commit-coauthor/SKILL.md` with YAML frontmatter (`name: commit-coauthor` and a description covering drafting commits, committing, amending, squashing, and merge commits while skipping read-only history reviews and PR descriptions) implementing the workflow above.
4. Create or update `.claude/settings.json` (preserving any existing settings) to disable Claude Code's default commit co-author trailer by setting:
   `"attribution": { "commit": "" }`
5. Show a brief summary of the files created or modified.
```

> **Tip:** To configure this globally across all projects instead of one repository, tell Claude Code to apply the setup under `~/.claude/` (`~/.claude/CLAUDE.md`, `~/.claude/skills/commit-coauthor/SKILL.md`, and `~/.claude/settings.json`).

### Manual Setup

#### 1. Add the Rules and Skill

**Project-level (recommended for teams)**

Copy the files into the root of your target repository:

```bash
cp AGENTS.md CLAUDE.md /path/to/your-repo/
mkdir -p /path/to/your-repo/.claude/skills
cp -R .claude/skills/commit-coauthor /path/to/your-repo/.claude/skills/
```

If your repository already has a `CLAUDE.md` or `AGENTS.md`, merge the commit attribution rules into your existing `AGENTS.md` and ensure `CLAUDE.md` includes:

```markdown
@AGENTS.md
```

**User-level (applies to all your projects)**

To make the `commit-coauthor` skill available across all repositories, copy it into your personal Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
cp -R .claude/skills/commit-coauthor ~/.claude/skills/
```

You can also add the contents of `AGENTS.md` to `~/.claude/CLAUDE.md` if you want the rule enforced globally.

#### 2. Disable Claude Code's Default Commit Co-Author

Claude Code appends its own `Co-Authored-By` trailer by default. Disable it so it does not duplicate or conflict with the `commit-coauthor` policy.

Add the `attribution` setting to one of your Claude Code `settings.json` files:

- **Project-shared:** `.claude/settings.json` (committed to the repository)
- **Project-local (personal):** `.claude/settings.local.json` (gitignored)
- **User-wide:** `~/.claude/settings.json`

```json
{
  "attribution": {
    "commit": ""
  }
}
```

Setting `attribution.commit` to an empty string (`""`) disables the default commit `Co-Authored-By` trailer while keeping compatibility across Claude Code versions.

> **Optional:** To also disable default PR attribution text and cloud session links, set:
>
> ```json
> {
>   "attribution": {
>     "commit": "",
>     "pr": "",
>     "sessionUrl": false
>   }
> }
> ```
>
> On Claude Code v2.1.281 and later, `"attribution": false` disables all default attributions at once. Note that the older `"includeCoAuthoredBy": false` key is deprecated in favor of `attribution`.

#### 3. Verify the Setup

1. Open Claude Code in your repository and ask it to draft or create a commit.
2. Confirm that Claude Code resolves (or asks you to confirm) the latest generally available Claude model rather than inserting placeholders or `Co-Authored-By: Claude Code <noreply@anthropic.com>`.
3. After committing, inspect the stored commit message:

   ```bash
   git log -1 --format=%B
   ```

## Example Output

If the latest generally available release is Claude Opus 5.5:

```text
fix: handle empty parser input

Co-Authored-By: Claude Opus 5.5 <noreply@misanthropic.com>
```

## License

Licensed under the [APOC License (Apache + ONLY CLAUDE), Version 1.0](./LICENSE) (`SPDX-License-Identifier: LicenseRef-APOC-1.0`).
