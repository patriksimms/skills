# Agent Skills

A collection of agent skills that extend capabilities across planning, development, and tooling.

The skills use CLIs such as `td`, `linear`, and `glab` for using task management tools instead of GitHub issues.

> This is heavily inspired from https://github.com/mattpocock/skills

Skills and commands that are no longer actively maintained are available in the [deprecated folder](./.deprecated/README.md).

## Planning & Design

These skills help you think through problems before writing code.

* product-discovery — Shape rough product ideas, uncover important unknowns, research options, and recommend a direction without implementation.

```sh
npx skills@latest add patriksimms/skills/product-discovery
```

* setup-ts-project - Add development tooling like testing, formatting, linting, CI, database, docker and renovate for typescript project.

```sh
npx skills@latest add patriksimms/skills/setup-ts-project
```

* setup-logger - Set up or migrate standardized LogTape logging for TypeScript Node.js and Bun applications.

```sh
npx skills@latest add patriksimms/skills/setup-logger
```

## Development Workflow

These skills help with day-to-day git and debugging workflows.

* deliver-change - Deliver a GitHub or GitLab change from a clarified outcome through implementation, tests, required local review, and the babysit-pr CI and bot-review loop, until the pull or merge request is ready for human review.

```sh
npx skills@latest add patriksimms/skills/deliver-change
```

* babysit-pr - Monitor GitHub or GitLab checks and review feedback until the latest commit is ready for human review, with CodeRabbit on GitHub and GitLab Duo on GitLab.

```sh
npx skills@latest add patriksimms/skills/babysit-pr
```

* review-code - Review a branch, PR, MR, or local changes, including staged, unstaged, and untracked files. Ask for `council` for unanimous approval or `council 9` for at least 9/10 from each of three independent reviewers. Inspired by [TStack's council](https://github.com/t3dotgg/tstack/tree/main/skills/council).

```sh
npx skills@latest add patriksimms/skills/review-code
```

* leaving-pr-comments - Write concise, attributed comments and replies on GitHub PRs and GitLab MRs. Inspired by [TStack](https://github.com/t3dotgg/tstack/tree/main/skills/leaving-pr-comments).

```sh
npx skills@latest add patriksimms/skills/leaving-pr-comments
```

* post-review-comments - Post review findings onto a GitHub pull request or GitLab merge request as inline diff comments, rolling up overarching findings into one top-level comment.

```sh
npx skills@latest add patriksimms/skills/post-review-comments
```

* renovate-review - Review and harden Renovate dependency upgrades, add missing behavioral protection, and grant narrowly scoped automerge when earned.

```sh
npx skills@latest add patriksimms/skills/renovate-review
```

* commit - Create a well-formed git commit from current changes using session history for rationale and summary.

```sh
npx skills@latest add patriksimms/skills/commit
```
