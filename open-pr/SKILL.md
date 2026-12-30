---
name: open-pr
description: Required before creating a PR or writing or updating its title or description. Applies even if the user doesn't name this skill, for example "open PR", "file PR", or "update PR".
---

Before filing a PR check whether a PR for this branch already exists. Review diff locally against PR's base branch to make sure its contents match the goal.

The title and body describe everything the PR merges, not just this session's work.
Read every commit in `git log <base>..HEAD`, plus the bodies of any merged PRs among them (`(#12)`).
Lead with the biggest changes, not the latest ones.

PR titles becomes commit messages, so follow conventional commit guidelines, check git history for examples.

Prefer a concise, human-readable title that explains why change matters:

BAD
> pref(server): negotiate permessage-deflate on the websocket

GOOD
> perf(server): cut websocket frame size by 70%+ with gzipping

Open description with a simple explanation of the problems behind all the changes, then briefly explain the solution. Do not lead with an Implementation inventory:

BAD
> Removed implicit workspace carry-over from every "new thread" entry point (cmd +n / cmd+shift+o, sidebar v1/v2 buttons, command palette). New threads inherit only the project from context; branch, worktree, and env mode always come from the configured defaults. Deleted buildContextualThreadOptions, startNewThreadInProjectFromContext, and the v1 sidebar's seed-context machinery.

GOOD
> My "new worktree" default was ignored when starting new threads on existing worktrees. Super unintuitive. Now your preferences always apply.

Never add a validation or verification section to the description (commands run, test counts, "Verified with...", "Tested in...").

When a visual explains a change faster than words, add one. Use a small Mermaid diagram for changes to architecture, flow, or state, and a Mermaid chart or a table for measured before-and-after numbers. Show only the part that changed, not the whole PR.

Attach screenshots or GIFs as PR evidence with `gh pr create --attach <path>` instead of committing generated proof files to the repository. A matching relative image reference in the PR body is rewritten to the uploaded attachment.

End the PR description with an italic footer crediting every model that implemented changes, biggest contribution first, not just yourself. Never guess.
template: *Implemented by <Model-Name> (<effort level>) through the <harness-name> harness.*
eg: *Implemented by gpt-5.6-luna (medium) through the pi harness.*
Skip the effort if you can't figure it out. If more than one model did the work, use one italic line per model, with PR links if available:
eg:
*Implemented by -*
*gpt-6.3-astra (low) through the Codex and T3 Code harnesses. [#9](https://github.com/X/Y/pull/9) [#10](https://github.com/X/Y/pull/10) [#12](https://github.com/X/Y/pull/12)*
*DeepSeek V4.1 Flash through the OpenCode harness.*
*claude-opus-5-5 through the OpenCode harness. [#11](https://github.com/X/Y/pull/11)*

Open a real PR rather than a draft so review bots run.
