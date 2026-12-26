---
name: deliver-change
description: Deliver an end-to-end change to a product/ project from a clarified outcome. Use when the user asks the agent to implement and shepherd a change until it is ready for human review.
---

# Deliver Change

Own a change until its pull or merge request is green, every configured code-review bot is clean, and it is ready for human review. Leave it unmerged. Prefer correctness and a compact, reviewable change over opportunistic cleanup.

Every delivery uses a dedicated branch and pull or merge request containing only that change. Work in the directory and branch provided by the harness. Leave worktree creation and cleanup to the harness.

Apply every other workflow step only when it reduces a material delivery risk or is required by the repository, user, or forge. Do not create artifacts, tests, abstractions, evidence, or coordination steps solely because this workflow lists them.

## 1. Establish the contract

Inspect the repository before asking questions. Ask one concise batch containing only decisions that materially change behavior, scope, or acceptance.

When the contract is not already clear, restate only the unresolved parts and ask the user to confirm:

- user problem and journey, not only the proposed implementation
- outcome and observable behavior
- in-scope and out-of-scope behavior & changes
- acceptance criteria
- product or technical decisions
- expected test coverage
- important state transitions and edge cases

For stateful behavior, turn the acceptance criteria into a small scenario matrix such as `initial state -> action -> intermediate state -> observable result`. Include filtering, retries, narrowing/widening, deselection, failure, or persistence when relevant. Resolve material ambiguity before opening work.

## 2. Learn the project gates

Read repository instructions and inspect the configured package manager, lockfiles, CI, formatter, linter, type-checker, and test commands. Distinguish:

- required checks that must pass
- allowed failures or advisory checks
- pre-existing repository-wide failures
- changed-file checks appropriate for a repository with baseline debt

Do not invent a gate the project does not configure. Preserve unrelated working-tree changes. Detect the forge and default branch, and follow any repository-selected CLI or wrapper.

## 3. Open the work

Detect the forge without printing remote URLs. Capture `git remote get-url origin` inside the shell command, classify it as GitHub, GitLab, or unknown, and output only that classification. Never run `git remote -v` or otherwise emit a credential-bearing remote URL. Let the first real forge operation verify access; use `gh auth status` or `glab auth status` only to diagnose a failed operation.

Use one vocabulary for the run:

| Forge | Tracking item | Change request |
| --- | --- | --- |
| GitHub | issue | pull request |
| GitLab | work item | merge request |

Prefer a concise, human-readable title that explains why the change matters:

BAD
> ❌ perf(server): negotiate permassage-deflate on the websocket
> ❌ feat(server): Lock MCP server selection after chat generation

GOOD
> ✅ perf(server): cut websocket frame size by 70%+ with gzipping
> ✅ feat(server): Add opt-in read-only Outline MCP integration
> ✅ feat(server): Inject pinned MCP server instructions into chat system prompts

If the user provides an issue or work item, reuse it as the tracking item. Do not create a duplicate. Refine its acceptance criteria through an edit or comment only when needed. Create a new tracking item only when the repository or user requires one, or when it materially helps coordinate non-trivial work.

When using a tracking item, open or refine it with a simple explanation of the `problem` based on the user's prompt and context, then briefly explain the `solution`. When possible, frame them from the user perspective as a classic user story. Example:

```md
## Problem
As a user of esomeLM I want the MCP servers instructions to be included in the LLM System prompt automatically to be able to include arbitrary MCP servers without having to adjust the System prompt in esomeLM every time.
```

Also include concise `In-Scope` and `Out-of-Scope` areas, concise `Acceptance Criteria`, and a scenario matrix where useful. Use `gh issue create` on GitHub only when a new issue is needed. On GitLab, prefer `glab work-items create --type issue` and fall back to `glab issue create`. Pass Markdown with actual newline characters.

If the user provides an existing pull or merge request, use it as the change request. Inspect its source branch and target branch, fetch the exact source ref, and ensure the current checkout contains that source before editing. Preserve local changes, its existing tracking relationship, and push target. Skip new tracking-item, branch, and change-request creation unless the requested work is materially separate from the existing change.

For a new change request, reuse the dedicated branch provided by the harness. If no dedicated branch exists, fetch the current default branch and create a short branch from it in the current working directory, preserving local changes. Harnesses such as T3 Code may rename that branch during the session, so read the current name with `git branch --show-current` whenever you push or create the change request, never from earlier context.

If the project requires local setup, such as dependency installation, `.envrc`/`direnv allow`, generated files, or linked local services, run it in the current working directory before implementing.

## 4. Implement and preflight

Use the same working directory for implementation, validation, and review fixes.

Trace the complete affected path before editing, including state ownership, memoization, persistence, API or modal payload construction, and existing tests. Implement the smallest coherent end-to-end change satisfying the contract.

When the contract materially changes a frontend's appearance or interaction, create matched visual evidence:

1. Before editing the frontend, capture the affected UI in its current state.
2. After implementation, capture the same route, viewport, data, and UI state wherever possible.
3. Visually inspect every screenshot before uploading it. Check that it shows the intended state, matches the actual application, and contains no misleading errors or unrelated visual changes.
4. Attach the before and after screenshots, clearly labelled, to the tracking item when one exists; otherwise attach them to the change request once published. Start with one matched pair; add another only when a distinct route, viewport, or state needed to demonstrate the change cannot be shown by an existing pair.

Synthetic fixtures cannot prove appearance unless they preserve the real application shell and layout. Label synthetic evidence explicitly. For cross-cutting UI changes such as themes, inspect representative route types: shell or navigation, form or editor, and data or report view.

The visual-evidence step is complete when the tracking item or change request contains the minimal set of matched before/after screenshots needed to show every materially changed frontend state.

When changed behavior or material regression risk warrants a test, add it at the lowest level that proves the behavior. Use existing end-to-end infrastructure when the changed journey is already covered there.

Keep tests proportional to the diff. Test changed behavior and material regression risk; do not add coverage for unchanged adjacent paths.

Before publishing:

1. Map every acceptance criterion and scenario to implementation or test evidence.
2. Exercise the full transition sequence, not only isolated predicates.
3. Inspect the diff for accidental formatting, dependency, generated-file, and lockfile churn.
4. Run focused tests first, then the project's required local gates.
5. Record advisory or pre-existing failures accurately without treating them as change-caused blockers.
6. Explicitly record changes outside the repository that are required for complete deployment from the local environment through production. Examples include CI/CD variables set through GitLab, Keycloak client settings, secret names, redirect URIs, permissions, and other environment-specific configuration. Treat these examples as prompts for discovery, not a complete checklist.

Do not introduce a new framework or broad refactor only to satisfy a preference when a smaller project-consistent solution is adequate.

## 5. Publish

Invoke the `commit` skill to commit only the intended changes, including the tracking-item reference when one exists.

For an existing request, push to the source remote and branch preserved in step 3.

For a new request only, push the current branch to `origin`:

```sh
branch=$(git branch --show-current)
git push -u origin "$branch"
```

Immediately before creating a request, confirm that `git ls-remote --exit-code origin "refs/heads/$branch"` returns the SHA from `git rev-parse HEAD`. If the ref is missing or differs, stop and investigate before opening the request.

Open new pull and merge requests as ready for review from that exact branch. Never create drafts. Review bots such as CodeRabbit may skip drafts, blocking `babysit-pr`.

- GitHub: `gh pr create --head "$branch"`; include `Closes #<issue-number>` in the description when applicable.
- GitLab: `glab mr create --source-branch "$branch"`; include `Closes #<work-item-iid>` or `Related to #<work-item-iid>` in the description when applicable. Do not use `--related-issue`: without an explicit source branch it silently creates a new, empty branch from the default branch.

Include the outcome and validation results in the request description. Update the description for existing requests as needed.

After creation or an existing request push, immediately confirm that the request's head SHA (`gh pr view <number> --json headRefOid` or `glab mr view <iid> -F json` `.sha`) equals `git rev-parse HEAD`. A concurrent push can change the branch during creation and start an automatic review on a different commit. On mismatch, stop and correct the source branch before proceeding. Require fresh checks and reviews on the verified SHA.

If an existing request is a draft, mark it ready for review after verifying the SHA and before monitoring. Respect any user instruction to keep it in draft. Include checks and reviews triggered by the transition in step 7.

Remote CI and bot review belong to the `babysit-pr` skill in step 7. Publishing alone does not complete delivery.

## 6. Run a bounded independent local review

Always invoke the `review-code` skill for an independent local review of the change before handoff, including routine low-risk changes. Remote bot reviews do not replace this review.

Reviews return candidates; the delivery owner decides what is blocking before anything is posted or changed.

### First review

After required local checks pass, default to one `review-code` council round with GPT-6.3 Astra, Claude Opus 5.6, and Gemini 4 Neon. Use unanimous approval as the consensus target. Honor the user's choice of models, review mode, or score target.

For council, follow the [council instructions](../review-code/references/council.md) from the installed `review-code` skill. Launch the three reviewers directly from the delivery thread. Give each the same Standards and Spec briefs, evidence rules, and pinned context:

- working directory and forge
- change-request number and URL
- target branch, base SHA and reviewed HEAD SHA
- requested outcome and acceptance criteria
- tracking-item number and URL, when one exists
- project gate summary
- for frontend changes, labels and attachment URLs for the matched before/after screenshots

Keep the implementation conversation private. Each reviewer checks `<base-SHA>...<reviewed-HEAD>` independently and returns findings, a score and a verdict without editing, posting or delegating. If a panel member is unavailable, report the missing review and ask before changing the panel. Keep the review pending until the panel completes or the user approves an alternative.

For each candidate, independently confirm its evidence and classify it:

- **Blocking:** a reproducible correctness, security, privacy, data-loss, compatibility, or explicit acceptance-criterion failure; or a required project gate caused by the change.
- **Non-blocking:** maintainability improvements, preference-level guidance, possible code smells, naming/style opinions, speculative abstractions, and tooling or baseline issues that do not fail a required gate.

Do not upgrade a finding merely because it is labelled actionable. Post only confirmed blocking findings, inline when a stable position exists. Use `leaving-pr-comments` when available for discussions and replies. Otherwise keep the `[codex]` prefix. Summarize non-blocking suggestions in the handoff without creating resolvable threads for them.

Confirm the defect independently, but do not inherit the reviewer's proposed solution. Re-derive the smallest project-consistent fix. If a review fix materially expands files, concepts, or runtime state, perform a scope check before implementing it.

### Fix blocking findings once as a batch

If blockers exist, fix them as the delivery owner in the same working directory. Keep implementation in the main delivery context; do not delegate it to the reviewer or a fresh fix agent. For each finding, choose:

- **Accept:** reply with intent, fix and test, invoke `commit`, push, reply with the SHA, and resolve.
- **Rebut:** reply with concrete spec or code evidence and resolve without changing code.
- **Clarify:** leave open and ask the user for the exact decision.

Avoid concurrent code edits. After the batch, rerun required checks.

### Delta verification

Use one fresh `review-code` reviewer for the cumulative delta from the previously reviewed SHA to the new HEAD. When remote fixes are still expected, defer this check to the final local-review gate in `babysit-pr`. It must:

- verify accepted blockers and their regression tests
- inspect only changed lines plus directly affected behavior
- avoid new smell hunting in unchanged code
- return candidates without posting

If it finds a new blocker caused by the fix, correct it and run targeted local verification of that scenario. Do not restart a broad standards/spec review. Report any unresolved non-blocking concern to the human reviewer.

The normal review budget is one council round and at most one delta verification. Exceed it only at the user's request or for an unresolved high-risk correctness, security, privacy, or data-loss issue, and tell the user why. A delta check cannot establish council consensus on a new SHA.

## 7. Complete babysit-pr

Invoke the `babysit-pr` skill explicitly for this pull or merge request. Load its installed `SKILL.md`, or [../babysit-pr/SKILL.md](../babysit-pr/SKILL.md) in this repository. If it is unavailable, report the missing dependency instead of substituting a one-shot status check.

Pass the change-request URL, source branch, latest pushed SHA, required project gates, local review outcome, and the exact last independently locally reviewed SHA. Tell the user that `babysit-pr` is now handling CI and remote review. It owns the monitoring, failure diagnosis, review-fix, commit, push, and re-review loop, including GitLab Duo and GitHub CodeRabbit.

Wait until `babysit-pr` reports ready for the latest HEAD before proceeding to handoff. Starting a watcher, a green CI snapshot, or a fix push does not complete this step. When the harness resumes monitoring across turns, keep delivery pending until the completion criteria are met. Report a genuine blocker as incomplete delivery. If the request is merged or closed externally, report that terminal state.

## 8. Hand off

Confirm all intended changes are committed and pushed. Preserve unrelated local changes and keep the branch for the change request.

Report:

- tracking-item URL when one exists, and the change-request URL
- delivered behavior
- frontend before/after evidence attached to the tracking item or change request, when applicable
- changes outside the repository required for complete deployment, or an explicit statement that none are required
- required validation and latest green commit
- blocking findings and resolutions
- `babysit-pr` completion, including configured code-review bots and their clean result for the latest commit
- non-blocking suggestions, if any
- council scores, verdicts and consensus for the reviewed SHA, plus any delta result and its SHAs

Leave the change request unmerged for human review.
