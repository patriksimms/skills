---
name: leaving-pr-comments
description: Write and attribute comments on GitHub pull requests and GitLab merge requests. Use for drafts, review summaries, inline findings, and replies to reviewers or bots.
---

# Leaving PR Comments

Draft by default. Post only when the user has authorized it. Permission to reply does not grant permission to resolve a thread.

## Attribute each comment once

Start each agent-written comment with this Markdown. Use `[!NOTE]` on GitHub and `[!note]` on GitLab.

```md
> [!NOTE]
> 🤖 **<model> via <harness> on behalf of <user>**

Retrying after a timeout creates a second order. Both requests reach the server with different idempotency keys. Reuse the original key on retry.
```

Use the writing model's reported display name and the user's preferred public name or forge login. Use the harness alone if the model is unavailable. Never guess identities or mention the user with `@`.

Leave a blank line before the body. Keep severity labels, quotes, and suggestion blocks outside the note. For a summary covering several findings, attribute the summary once. Skip attribution for verbatim user text and exact bot commands. PR/MR descriptions and commit messages follow their own conventions.

## Write for the reviewer

Lead with the defect, decision, or outcome. Give the shortest supporting evidence and the next action, if any. Distinguish a reproduced failure from a concern inferred from code. For a fix, link the pushed commit and say what you verified. For a disagreement, point to the behavior or requirement that settles it.

## Before and after posting

Check the target and thread, preview the Markdown, and inspect quotes, logs, links, and attachments for secrets or private information. If verbatim text would disclose sensitive data, pause before sending it.

Confirm the comment landed on the intended request or thread and return its link. If the result is uncertain, check for the existing comment before retrying. Leave the thread open until the reply is confirmed and resolution is authorized.
