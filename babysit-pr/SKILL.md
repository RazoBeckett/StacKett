---
name: babysit-pr
description: Use when asked to address comments on the current PR
---

Address the comments on the current PR.

Once you have made the necessary changes and addressed the concerns, push the changes and mark the corresponding conversations as resolved using the GitHub CLI's GraphQL API.

When commenting on the PR, make sure to mention your model name at the top of the message, followed by the message in this format:

```md
> [!NOTE]
> 🤖 <Model-Name> responding on behalf of <firstname-of-user-on-gh>

Your message
```
