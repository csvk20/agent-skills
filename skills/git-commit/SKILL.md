---
name: git-commit
description: Use when someone asks to commit changes, create a commit, commit staged changes, or says "commit this". Intelligently stages based on context, generates caveman-style one-line messages, auto-commits as csvk20 (no co-authors).
disable-model-invocation: true
argument-hint: "[optional: 'undo' to soft-reset HEAD~1]"
---

## What This Skill Does

Intelligently stages git changes based on context, generates terse caveman-style commit messages, and auto-commits as csvk20 (no co-authors). Supports undo via soft reset.

## Pre-flight Checks

### 1. Verify Author

```bash
git config user.name
```

- If result ≠ `csvk20`, inform user and ask to confirm force-set:
  - "Current git user is [name], not csvk20. Force-set to csvk20?"
  - If yes: `git config user.name csvk20`
  - If no: Stop. Do not proceed.
- Check `user.email` — if not set or incorrect, offer to set to `siva.krishnan@se3.ai`

### 2. Undo Option

If argument is `undo`:
- Run `git log -1 --pretty=format:"%H %s"` to show last commit
- Confirm with user
- Run `git reset --soft HEAD~1`
- Show: "Reset to HEAD~1. All changes back in staging area."
- Stop. Do not proceed to commit.

## Smart Staging Strategy

**Goal:** Stage changes that logically belong together (one feature, one fix, one refactor).

### Analyze Current State

1. Run `git status --short` to get list of all modified files
2. Run `git diff --no-color` (unstaged) to inspect what changed
3. Ask yourself: What is the primary purpose of these changes?
   - Single feature across multiple files? Stage all related files.
   - Multiple unrelated changes? Stage only those that belong to one logical unit.
   - Mix of different concerns? Ask user: "I see changes in [files]. Should I stage all of them, or focus on [specific subset]?"

### Check for Large Files

For each file to be staged, run:
```bash
git ls-files -s -- [file] | awk '{print $4}'
```

- If any file > 10 MB, show: ⚠️ **Large file:** `[filename]` is ~[size]MB. Proceed?
- If user says no, exclude that file from staging.

### Stage According to Strategy

If staging specific lines (not whole files), use interactive staging:
```bash
git add -p
```

For whole files:
```bash
git add [files...]
```

## Message Generation

### Analyze Staged Diff

```bash
git diff --cached --no-color
```

### Generate Caveman-Style Commit Message

Use these rules:
- **Drop articles** (a/an/the) and filler (just, really, basically, actually)
- **Short synonyms** — "fix" not "implement a solution for", "add" not "implement new feature"
- **One line only** — no body text
- **Pattern:** `[action] [what] [why if non-obvious]`
- **Technical terms exact** — never abbreviate function names, API names, file paths
- **Examples:**
  - ❌ Bad: "Add some improvements to the authentication middleware"
  - ✅ Good: "auth middleware: fix token expiry check use <= not <"
  - ❌ Bad: "Refactor the code to be more efficient"
  - ✅ Good: "RelLinData: flatten nested vectors, remove STL metadata reads"

### Output Format

Keep under 72 characters. If message exceeds 72 chars and you can't shorten it, that's OK — commit it anyway. Just flag it: `[⚠️ Long message: 85 chars]`

## Commit

```bash
git -c user.name=csvk20 -c user.email=siva.krishnan@se3.ai commit -m "[message]"
```

Do NOT set `--no-verify`. Let hooks run.

## Confirmation

Show user:
```
✓ Commit [hash] (csvk20)
  [message]
  [N] files changed, [+/-] insertions/deletions

→ Undo: /git-commit undo
```

## Edge Cases & Notes

- **No staged changes:** Ask: "No staged changes. Stage all modified files?" If yes, `git add -A` then proceed. If no, stop.
- **Merge conflict state:** Check `git status` for "both modified". If found: "Merge in progress. Resolve conflicts first."
- **Detached HEAD:** Check `git symbolic-ref -q HEAD`. If fails: "Detached HEAD state. Attach to a branch first."
- **Author email mismatch:** Use `siva.krishnan@se3.ai` as the canonical email for csvk20.
- **Hooks fail:** Show error output. Do NOT retry or skip hooks. Let user decide.

## Do NOT

- Add co-authors (no `Co-Authored-By:` trailers)
- Ask for approval after previewing—just commit
- Create commits with author ≠ csvk20
- Modify `.gitignore` or other config
- Force-push or rewrite history
