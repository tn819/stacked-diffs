# stacked-diffs

> AI agent skill for implementing features as stacked pull requests (GitHub) or stacked merge requests (GitLab).

```
main
 └── feature/001-schema          → PR/MR #1 → main
      └── feature/002-api        → PR/MR #2 → feature/001-schema
           └── feature/003-ui    → PR/MR #3 → feature/002-api
```

Instead of one giant PR, each phase targets the previous one. Reviewers see only the new delta. Works on **GitHub** and **GitLab**.

## Install

```bash
npx skills add tn819/stacked-diffs
```

Or with vakt:

```bash
vakt add-skill https://github.com/tn819/stacked-diffs
```

## What's included

- When to stack vs. when to use independent PRs from main
- Sequential branch naming (`feature/001-`, `feature/002-`, ...)
- The reset pattern — the most-missed step that causes diff bleed
- PR/MR description template with stack table
- Two merge strategies: sequential and hold-the-stack
- Platform differences: GitHub auto-retargets, GitLab does not
- Full stack rebase workflow
- Recovery table for common mistakes

## Usage

```
Use the stacked-diffs skill to implement this feature across 3 phases
```

Or Claude will activate it when you mention stacked PRs, stacked MRs, stacked diffs, or multi-phase branches.

## License

MIT
