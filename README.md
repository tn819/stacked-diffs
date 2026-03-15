# stacked-diffs

> A Claude Code / AI agent skill for implementing features as a stack of small, reviewable pull requests.

```
main
 └── feature/phase-1          → PR #1 → main
      └── feature/phase-2     → PR #2 → feature/phase-1
           └── feature/phase-3 → PR #3 → feature/phase-2
```

Instead of one giant PR that's painful to review, each phase targets the previous one. Reviewers see only the new delta. You can get Phase 1 approved while building Phase 2.

Works with **GitHub PRs** and **GitLab MRs**.

## Install

```bash
npx skills add tn819/stacked-diffs
```

Or with vakt:

```bash
vakt add-skill https://github.com/tn819/stacked-diffs
```

## What's included

The skill guides the full workflow:

- Planning phase boundaries
- Creating and resetting branches correctly
- PR/MR targeting (each phase → previous, not main)
- Writing descriptions with a stack overview
- Sequential merging on GitHub and GitLab
- Rebasing the whole stack when main moves
- Recovery from common mistakes

## Usage

Once installed, mention it in your prompt:

```
Use the stacked-diffs skill to implement this feature across 3 phases
```

Or Claude Code will activate it automatically when you ask about stacked PRs, stacked diffs, or multi-phase feature branches.

## Skills directory structure

```
skills/
└── stacked-diffs/
    └── SKILL.md
```

## License

MIT
