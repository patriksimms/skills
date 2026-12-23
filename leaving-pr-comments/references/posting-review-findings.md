# Posting review findings

Use only the findings selected for publication. Preserve the reviewer's severity and the caller's limits on which findings can become threads. Preparing anchors or drafting comments does not authorize posting.

## Check the review

Confirm the repository, PR or MR, and reviewed SHA. Compare it with the current head before preparing the diff and again just before posting. If the SHA is missing or differs, stop and report the gap. For a local WIP review, verify each finding against the published commit and skip anything that depends on unpublished edits.

Read the current diff and all pages of existing inline comments, review summaries, and top-level notes. Skip findings already posted on the user's behalf. Match the issue and location together, since distinct defects can share a line.

## Place each finding

Choose the smallest diff range that demonstrates the defect. Use the line numbers from the diff, accounting for renames.

| Target | GitHub | GitLab |
| --- | --- | --- |
| Addition | `RIGHT`, new line | `new_line` |
| Deletion | `LEFT`, old line | `old_line` |
| Unchanged context in a hunk | `RIGHT`, new line | Both line numbers |
| Whole file | File comment | `position_type: file` |

Keep the severity, failure scenario, and smallest fix together. For a literal replacement on the new side, use a fenced `suggestion` block on GitHub or `suggestion:-0+0` for one line on GitLab. Check that the selected range matches the replacement.

Combine cross-file findings and anything without a reliable anchor in one summary. Include the real locations. Attribute each inline comment and the summary once.

## Publish and verify

- **GitHub.** Submit a [COMMENT review](https://docs.github.com/en/rest/pulls/reviews#create-a-review-for-a-pull-request) pinned to the reviewed `commit_id`. Include inline comments with `path`, `line`, `side`, and `body`. For ranges add `start_line` and `start_side`. Put the summary in the review body if needed. Use the [file comment endpoint](https://docs.github.com/en/rest/pulls/comments#create-a-review-comment-for-a-pull-request) with `subject_type: file` for whole-file findings.
- **GitLab.** Use `glab api` to read the MR's `diff_refs`. Create one [discussion](https://docs.gitlab.com/api/discussions/#create-a-new-thread-in-the-merge-request-diff) per anchor. Include `base_sha`, `start_sha`, `head_sha`, both paths, and `position_type` in the `position` object. For `text`, supply the line fields above. Send the summary with `glab mr note` only if needed.

If an anchor is rejected, recheck the diff and move the finding to the summary if needed. Confirm what landed before retrying and send only missing items. Report the review link, inline and summary counts, and any skipped or failed findings.
