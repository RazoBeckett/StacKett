---
name: babysit-pr
description: Use when asked to address comments on the current PR
---

Address the comments on the current PR. AI review bots they're helpful even if they're not always right.

Once you have made the necessary changes and addressed the concerns, push the changes and mark the corresponding conversations as resolved using the GitHub CLI's GraphQL API.

If a review feedback you belive is not worth addressing, reply with a written reason and resolve the comment using the GitHub CLI's GraphQL API.

When commenting on the PR, make sure to mention your model name at the top of the message, followed by the message in this format:

```md
> [!NOTE]
> 🤖 <Model-Name> responding on behalf of <firstname-of-user-on-gh>

Your message
```

Do not let feedback expand beyond the PR Scope. Address real shortcomings, but avoid scope creep.

If nothing changed, stay quiet rather than posting filler comments. Stop when review bots & required checks are green on the latest commit. Merge only when user explicitly requested it; otherwise report that the PR is ready.
