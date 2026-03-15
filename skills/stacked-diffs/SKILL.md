---
name: stacked-diffs
description: >-
  Implement large features as a stack of small, reviewable pull requests or
  merge requests where each PR targets the previous one instead of main.
  Use for stacked PRs, stacked diffs, stacked MRs, stacked branches,
  incremental review, multi-phase features, or breaking a large change into
  focused commits. Works with GitHub PRs and GitLab MRs. Guides the full
  workflow: branch creation, commit organization, PR/MR targeting, MR
  descriptions, sequential merging, rebasing the stack after merges, and
  recovery from mistakes.
license: MIT
allowed-tools: Bash
---

# Stacked Diffs

Break large features into a chain of small, focused pull requests. Each PR targets the previous one, so reviewers see only the new delta — not the entire feature at once.

```
main
 └── feature/phase-1          → PR #1 → main
      └── feature/phase-2     → PR #2 → feature/phase-1
           └── feature/phase-3 → PR #3 → feature/phase-2
```

## When to Use

- The feature is too large to review in one PR
- You want reviewers to approve Phase 1 while you're already building Phase 2
- Each phase could be deployed or rolled back independently
- You want a clean, readable commit history per logical chunk

## Planning the Stack

Before writing code, define your phases. Each phase should:
- Have a clear, single responsibility
- Pass all tests independently
- Be deployable without the next phase

Example breakdown for "Add OAuth login":
- **Phase 1** — DB schema + model changes
- **Phase 2** — OAuth provider integration
- **Phase 3** — UI: login button + callback page
- **Phase 4** — Tests + docs

## Building the Stack

### Phase 1 (targets `main`)

```bash
git checkout main && git pull
git checkout -b feature/my-feature

# implement Phase 1...

git add -p   # stage deliberately
git commit -m "feat: Phase 1 — DB schema and user model"
git push -u origin feature/my-feature
```

Open PR/MR: `feature/my-feature` → `main`
- Title: `[Phase 1/3] Add OAuth: DB schema and user model`
- Mark as **draft** until ready for review
- Note in description: *"Phase 1 of 3 — see stacked PR overview below"*

### Phase 2 (targets Phase 1)

```bash
git checkout feature/my-feature
git checkout -b feature/my-feature-phase2

# implement Phase 2...

git commit -m "feat: Phase 2 — OAuth provider integration"
git push -u origin feature/my-feature-phase2
```

Open PR/MR: `feature/my-feature-phase2` → `feature/my-feature`
⚠️ Target is the **previous phase branch**, NOT `main`

**Then reset Phase 1 branch** to exclude Phase 2 commits:
```bash
git checkout feature/my-feature
git reset --hard <last-phase-1-commit>
git push --force-with-lease
```

This ensures Phase 1's PR diff shows only Phase 1 changes.

### Phase N (repeat the pattern)

```bash
git checkout feature/my-feature-phase{N-1}
git checkout -b feature/my-feature-phase{N}
# implement → commit → push
# PR targets feature/my-feature-phase{N-1}
# reset previous branch to its boundary commit
```

## PR/MR Description Template

```markdown
## Summary
Phase N of M: [what this phase adds].

**Stack:**
- Phase 1: #111 ✅ merged
- Phase 2: #112 ✅ merged
- **Phase 3: this PR** 👈
- Phase 4: #114 (not yet open)

## Changes
- [commit summary 1]
- [commit summary 2]

## Test plan
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual: [specific scenario to verify]
```

## Merging

**Always merge in order — Phase 1 before Phase 2 before Phase 3.**

After Phase 1 merges into `main`:
```bash
# Update Phase 2 to target main (GitHub automatically does this if branches match)
# If not automatic, rebase:
git checkout feature/my-feature-phase2
git rebase main
git push --force-with-lease
```

Repeat after each phase merges.

### GitHub-specific
GitHub automatically re-targets a PR when its base branch merges — verify this happened before merging Phase 2.

### GitLab-specific
GitLab does **not** auto-retarget. After Phase 1 merges, manually change Phase 2 MR's target branch to `main` in the MR UI, then rebase if needed.

## Rebasing the Whole Stack

When `main` has moved and you need to update all phases:

```bash
# Rebase Phase 1 onto new main
git checkout feature/my-feature
git rebase main
git push --force-with-lease

# Rebase Phase 2 onto updated Phase 1
git checkout feature/my-feature-phase2
git rebase feature/my-feature
git push --force-with-lease

# Repeat for each phase
```

Or rebase a phase onto a completely new base:
```bash
git rebase --onto <new-base> <old-base> feature/my-feature-phase2
git push --force-with-lease
```

## Checklist Before Opening Each PR

- [ ] Branch was created from the previous phase branch (not `main`)
- [ ] Previous phase branch was reset to its boundary commit
- [ ] PR targets the previous phase branch (not `main`)
- [ ] This phase's tests pass in isolation
- [ ] PR description includes the full stack overview
- [ ] PR is marked draft until ready for review

## Common Mistakes

**Mistake: all PRs target main**

```
# Wrong — Phase 2 diff shows ALL commits
feature/phase-2 → main

# Right — Phase 2 diff shows only Phase 2 commits
feature/phase-2 → feature/phase-1
```

**Mistake: forgetting to reset the base branch**

If you don't reset Phase 1 after branching Phase 2, Phase 1's PR diff includes Phase 2 work. Fix:
```bash
git checkout feature/phase-1
git reset --hard <last-phase-1-commit>
git push --force-with-lease
```

**Mistake: merging out of order**

Merging Phase 2 before Phase 1 causes conflicts and a broken target chain. Always go bottom-up.

## Recovery

| Problem | Fix |
|---|---|
| Wrong PR target | Change target in the PR/MR UI |
| Messy commits | `git rebase -i <base>` to clean up |
| Phase has wrong commits | `git reset --hard <correct-commit>` + force push |
| Stack diverged from main | Rebase each phase sequentially from bottom up |
| Conflict mid-rebase | Resolve, `git add`, `git rebase --continue` |
