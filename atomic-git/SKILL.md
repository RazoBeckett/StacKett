---
name: atomic-git
description: Handles all git commit, PR, and merge workflows. Load this skill once per session and keep it active.
Triggers: when 'do commits' runs atomic commits only (Workflow A). 'do commits + create PR / merge into main' runs full end-to-end (Workflow B). 'aftermath', 'we're done', or 'do aftermath' finalizes an already-committed branch into a PR and merges it (Workflow C).
compatibility: Requires git for Workflow A. Requires git and gh CLI (authenticated) for Workflows B and C. Designed for Claude Code or similar agentic environments with bash access.
allowed-tools: Bash(git:*) Bash(gh:*)
---

# atomic-git

## Session Loading

Load this skill **once per session**. Once active, do not reload it on subsequent triggers. Remain aware of session state: if Workflow A was already completed earlier in the session, Workflow C ("aftermath") can safely assume commits exist and the branch is clean.

---

## Trigger Mapping

Match user intent to a workflow using these phrases as signals. Partial matches and paraphrases count.

| User says (examples) | Workflow |
|---|---|
| "do commits", "commit my changes", "make commits" | **A. Commit only** |
| "do commits and create a PR", "commit + merge into main", "do the full thing" | **B. Full E2E** |
| "aftermath", "we're done", "do aftermath", "finalize", "create the PR now", "push and merge" (after commits done) | **C. Finalize** |

When in doubt between B and C: if the user already ran commits this session and the branch is clean, prefer C. If uncommitted changes exist, prefer B.

---

## Interrupt Keyword: Listen

If a user message begins with `Listen,` or `Listen ` (case-insensitive), **immediately pause** the current workflow. Preserve repo state exactly as-is. Execute the new request. Do NOT resume unless explicitly asked.

All other mid-workflow messages are queued and handled after the workflow completes.

---

## Safety Checks (tiered)

### Local checks (required for ALL workflows)
1. Confirm this is a git repository. If not, abort.
2. Confirm no rebase, merge, or cherry-pick is in progress. If so, abort.
3. Confirm no unresolved merge conflicts. If so, abort.

### Remote checks (required for Workflows B and C only)
4. Confirm `origin` remote exists. If not, abort.
5. Confirm `gh` CLI is installed and authenticated. If not, abort.

Workflow A (commit only) does NOT run remote checks. Push and PR concerns belong to B and C.

---

## Shared Rules (always enforced)

- NEVER modify, format, or refactor source code.
- NEVER add co-authors or trailers to commits.
- NEVER amend existing commits or rewrite history (except to fix a malformed commit message — never code).
- Interactive commands (`git add -p`, `git add -i`, `git commit -e`) are forbidden.
- Squash merge only, via `gh pr merge --squash`.
- The agent MUST prefer smallest-valid atomic commits over fewer commits.
- User-requested bug fixes MUST be committed separately from refactors, even if the bug was discovered or caused by the refactor.

---

## Conventional Commit Format

```
<type>(optional-scope): short imperative summary
```

Types: `feat` `fix` `refactor` `docs` `test` `chore` `perf` `build` `ci`

Rules: imperative mood, no trailing period, no emojis, body only if necessary, `BREAKING CHANGE:` footer only if truly breaking.

---

## Intent Taxonomy

Group every changed hunk into exactly one of these intents. Use the example column to pick the right type.

| Intent | Type | Examples |
|---|---|---|
| New behavior | `feat` | new function, new endpoint, new flag, new UI element |
| Bug / regression fix | `fix` | corrects wrong behavior reported or observed by the user |
| Pure refactor | `refactor` | rename, extract, inline, move; **no behavior change** |
| Dead-code cleanup | `refactor` or `chore` | remove unused imports, unreachable code, deleted files |
| Dependency metadata | `chore(deps)` or `build` | `package.json`, `package-lock.json`, `go.mod`, `go.sum`, `Cargo.toml`, `Cargo.lock`, `requirements.txt`, `pyproject.toml` |
| Tests | `test` | new tests, fixtures, snapshots |
| Documentation | `docs` | README, comments-only changes, doc sites |
| Performance | `perf` | optimizations with no API change |
| Build / CI | `build` / `ci` | build scripts, workflow files, Dockerfiles |
| Misc maintenance | `chore` | tooling, configs, formatting-only changes |

### Hard separation rule
A user-requested bug fix gets its own `fix:` commit. Do NOT fold it into the surrounding `refactor:` commit, even when:
- the refactor introduced or exposed the bug, OR
- the fix is a one-line change inside a file that is otherwise being refactored.

In that case the file has mixed intent → use patch staging (see fallback below).

---

## Workflow A: Commit

**Trigger**: "do commits", "commit my changes", or similar.

Commits atomic changes only. Does NOT push, does NOT create a branch, does NOT create a PR. Works on any branch including `main`.

### Preconditions
- Staged or unstaged changes must exist. If none, abort.
- Not in detached HEAD state (warn but continue if so).
- Local safety checks pass. (Remote checks are NOT run here.)

### Process

#### 1. Survey
- `git status --short`
- `git diff` and `git diff --cached`
- Map each changed file to one or more intents from the taxonomy.

#### 2. Plan intent groups
- For each intent, list the files and (if needed) hunks that belong to it.
- A file is **single-intent** if every changed hunk in it belongs to one intent.
- A file is **mixed-intent** if its hunks belong to two or more intents.

#### 3. Stage and commit, one intent at a time

For each intent group:

**Default path — file-level staging (preferred)**
- If every file in the group is single-intent for this group:
  - `git add <file> [<file> ...]`
  - Verify with: `git diff --cached --stat`
  - The `--stat` output MUST list exactly the files for this intent and nothing else.
  - Commit using Conventional Commit format.

**Fallback path — patch staging (mixed-intent files only)**
- For each mixed-intent file in this group:
  - Generate a minimal patch containing ONLY hunks for this intent.
  - Write to `/tmp/atomic-git-<pid>-<sequence>.patch`.
  - Stage with: `git apply --cached /tmp/atomic-git-<pid>-<sequence>.patch`
  - Verify with: `git diff --cached --stat`, then full `git diff --cached` to confirm hunk-level correctness.
  - If staging fails, delete the patch and skip this hunk group; report the failure.
  - On successful commit, delete the patch file.

**Verification after each commit**
- `git diff --cached --stat` shows nothing (working tree clean for that atomic unit).
- Unstaged changes for OTHER intents are preserved.
- Commit message matches Conventional Commit format. If message is wrong, amend the message only — never touch code.

#### 4. Repeat
Loop until all intended changes are committed. If nothing at all could be staged, abort.

### Patch Cleanup Guarantee
- All generated patches MUST live in `/tmp` only.
- Filename format: `/tmp/atomic-git-<pid>-<sequence>.patch`
- Delete each patch immediately after its commit (or on staging failure).
- The repository MUST never contain patch files.
- Old patch files MUST NOT be reused.
- On workflow exit (success or abort), delete any remaining `/tmp/atomic-git-*.patch` files created during this session.

### Post-Processing
- If unstaged changes remain that were NOT part of the requested work, leave them untouched and report.
- Run: `git log --oneline -n <number_of_new_commits>`

### Output
```
<8-char-hash> - <commit summary>
<8-char-hash> - <commit summary>
```
Chronological order (oldest first). No extra commentary. No fences.

---

## Workflow B: Full E2E

**Trigger**: User asks to commit AND push AND merge in one request, with uncommitted changes present.

### Preconditions
- Local AND remote safety checks pass.
- Staged or unstaged changes must exist. If none, abort.
- If on `main` or a protected branch: create a feature branch first.
  - Format: `feat/<short-description>` or appropriate prefix.
  - If branch name collides with remote, append a timestamp.
- If already on a feature branch: continue using it.

### Steps
1. **Branch** (if needed): create and switch to a feature branch before committing.
2. **Commit**: run Workflow A commit process on the new branch.
3. **Push**: `git push -u origin <branch>`. If push fails, abort.
4. **Create PR**: `gh pr create --base main --title "<derived from commits>" --body ""`
   - If PR already exists for this branch, reuse it. Capture PR number.
5. **Squash merge**: `gh pr merge <number> --squash --delete-branch`
   - If repo requires approvals and merge fails, abort and report PR state.
6. **Sync local main**:
   - `git checkout main`
   - `git pull origin main`
   - `git remote prune origin` (optional)
7. **Verify**: Confirm PR commit exists in `git log` (PR number in message or matching SHA). If not found, abort and report.

### Output
```
All done End-to-End, #<PR-NUMBER>: <PR-STATE>, Remote branch: <BRANCH-NAME>
```
No extra commentary.

---

## Workflow C: Finalize (Aftermath)

**Trigger**: "aftermath", "we're done", "do aftermath", or similar — used after commits are already done.

Assumes the current branch is clean and ahead of `main`. Only pushes, creates a PR, merges, and verifies. Does NOT commit anything.

### Preconditions
1. Local AND remote safety checks pass.
2. Currently NOT on `main`. If on `main`, abort with: "Finalize requires a feature branch. Run Workflow B if you still have uncommitted changes."
3. No unstaged or uncommitted changes. If dirty, abort and suggest Workflow B.
4. Branch must have commits not yet in `main`. If nothing to merge, abort.
5. `main` branch must exist locally or remotely.

### Steps
1. **Push**: push current branch to `origin`. Set upstream if needed. If push fails, abort.
2. **Create or reuse PR**: check for open PR. If none, create targeting `main`. Capture PR number.
3. **Verify mergeability**: if conflicts exist, abort and report.
4. **Squash merge**: `gh pr merge <number> --squash --delete-branch`
5. **Delete remote branch**: confirm merged state. If already deleted, continue. If deletion fails, report but continue.
6. **Sync local main**:
   - `git checkout main`
   - `git pull origin main`
   - `git remote prune origin` (optional)
7. **Verify**: confirm via `gh pr view` and check commit exists in local `git log`. If verification fails, abort and report.

### Output
```
All done End-to-End, #<PR-NUMBER>: <PR-STATE>, Remote branch: <BRANCH-NAME>
```
No extra commentary.

---

## Abort Conditions

Abort immediately and report clearly if:

**All workflows**
- Not a git repository
- Rebase / merge / cherry-pick in progress
- Unresolved merge conflicts

**Workflows A and B**
- No changes exist when triggered

**Workflows B and C**
- No `origin` remote
- `gh` not installed or not authenticated
- Push fails
- Squash merge fails due to conflicts or required approvals
- Post-merge verification fails

**Workflow C only**
- Triggered on `main` or with a dirty working tree
- Branch has no commits ahead of `main`
