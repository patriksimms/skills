---
name: leaving-pr-comments
description: Draft or post GitHub PR and GitLab MR comments on the user's behalf. Use for reviewer or bot replies, inline review findings, suggestions, and review summaries.
---

# Leaving PR Comments

Draft by default. Post only with the user's authorization. When asked to publish existing review findings, follow [Posting review findings](references/posting-review-findings.md).

Start each agent-written comment with this note. On GitLab use `[!note]`.

```md
> [!NOTE]
> 🤖 **<model> responding on behalf of <user>**

Fixed in `a31c90e`. Retrying a timed-out request now reuses the original order key. The retry test confirms only one order is created.
```

Use the model's display name from the runtime and the user's public name or forge login. Use the harness name alone if the model is unavailable. Never guess either identity.

Keep the body outside the note, separated by a blank line. Attribute each comment once, including inline comments and replies. Skip the note for verbatim user text and exact bot commands. PR/MR descriptions and commits follow their own conventions.

Lead with the conclusion. Support it with the relevant code, check, reproduction, or pushed commit. Distinguish what you verified from your judgment. Skip filler and status updates.

Before sending, check the target and preview the Markdown. Inspect quotes, logs, links, and attachments for secrets or private details. If verbatim text would expose sensitive data, pause before posting.

Verify the published comment in the intended thread and return its link. Check for an existing comment before retrying an uncertain request. Resolve a thread only when authorized and after confirming any required reply landed.
