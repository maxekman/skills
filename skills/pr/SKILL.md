---
name: pr
argument-hint: "[branch name or title]"
allowed-tools: Bash(gh *), Bash(jj *), Read, Grep, Glob, Skill, PushNotification
description: Open or update a GitHub pull request from a jj repo - names the bookmark after the tracker issue, pushes it, writes a terse PR body that links the issue (closing it only when the work finishes it), seeds a PR from a GitHub issue (#N), then watches the PR until it ends - offering fixes for red checks and requested changes, and running /skills:wrapup once it merges. Use whenever the user wants a PR opened, pushed, updated or sent for review, and when /task implement or /todo implement hands finished work over. Every PR targets the default branch; work built on another open PR waits for it or joins it rather than stacking. Committing is /skills:jj; the post-merge checks themselves are /wrapup.
---

# GitHub PR Creation & Update

Create or update pull requests using jj bookmarks and GitHub CLI. Keep PR descriptions terse — bullets ≤15 words, no paragraphs, no background context. Fill templates with "what changed", not "why/how".

## Context

- `jj status`: !`jj status 2>/dev/null || echo "not a jj repo"`
- Bookmarks: !`jj bookmark list 2>/dev/null || echo "none"`
- Recent commits: !`jj log --limit 5 2>/dev/null || echo "no log"`
- Repo info: !`gh repo view --json name,owner,defaultBranchRef 2>/dev/null || jj git remote list 2>/dev/null || echo "no remote detected"`

## Task

Create or update a PR for current changes: $ARGUMENTS

If no arguments, decide new-vs-update from bookmarks and `gh pr list --author @me`. Then look for a tracker ID — most commits in this user's workflow come from `/task implement <id>` and the issue link must survive into the PR for Linear/GitHub to auto-attach it. See step 3 for how the tracker ID drives the bookmark name.

With arguments, parse for: branch name, title, base override, or draft flag.

## Handed off from `implement`

When `/task implement` or `/todo implement` invokes this skill, starting that run was the user's request to commit, push and open the PR. Claude Code's default of pushing only when asked is already met, so push and create the PR without confirming. The user reviews at the PR, then reads your report — asking first at the end of a finished run gets that order backwards.

Stop after the commit instead, present the change, and wait for a go only when merging it would be hard to undo:

- production infra — prod tfvars or stacks, resource destroys, state moves
- widened access — IAM roles, auth rules, permission grants
- a secret value, or a rotation
- a migration that drops, renames or rewrites data
- a breaking change — a `!` commit, or a removed or renamed API, CLI flag or skill

Judge what merging does, not which files it touches: a dev or staging allow-list entry, a script that now skips more, or a new table goes straight to a PR.

Report in this order — a stopped run gives the push command in place of the URL:

1. The PR URL.
2. What changed, per commit.
3. What the tests checked.
4. What is left after merge — deploys, follow-ups, notes for the tracker.
5. One line saying the session is watching the PR (step 6) and will wrap up when it merges.

## Workflow

The happy path is short — five steps, then a sixth that runs in the background. Skip the references unless their signal fires.

### 1. Validate

Working copy must be empty. If `jj status` shows changes, invoke `/skills:jj` to commit, then resume at step 2 in the same turn — the commit is this workflow's first step, not a handoff that ends it, and what the user is owed is a PR URL, not a commit message. Committing moves `@-`, so the `Context` block above goes stale at that point; re-read `jj log` and `jj bookmark list` before step 3. Verify `@-` has content with `jj show @-`.

### 2. Detect existing PR

```bash
gh pr list --author @me --json number,headRefName,title,url
```

Match bookmark names against open PRs to decide **new** or **update**.

If a bookmark exists but has no open PR, check for a merged one before reusing:

```bash
gh pr list --head <bookmark-name> --state merged --json number,title,url --jq '.[0]'
```

Merged → treat as **new PR**, prefer a fresh bookmark name. Reusing a merged bookmark silently pushes to a closed PR.

Then check what the work sits on:

```bash
jj log -r '(trunk()..@-) & bookmarks()' --no-graph -T 'bookmarks ++ "\n"'
```

A bookmark there that isn't this PR's own, with an open PR behind it, means these commits are
built on unmerged work. Stop before step 3. PRs never stack: every PR targets the default
branch, so merging one always lands it on trunk and nobody has to retarget or rebase a child.
Name that PR and offer the two moves — wait for it to merge and rebase onto trunk
(`jj rebase -s 'roots(trunk()..@)' -d 'trunk()'`), or add these commits to it by moving its
bookmark to `@-`.

### 3. Bookmark

**Pick the name first.** For NEW bookmarks, use the first option that fires — earlier options preserve the canonical Linear slug, which is what the tracker matches against:

1. **Branch name already pinned.** If `/task implement <id-or-url>` ran earlier, its Delivery plan pinned a `**Branch**:` line — `max/dev-35-set-custom-domains-in-staging` from a Linear issue's `gitBranchName` or URL slug, `max/42-fix-the-footer-links` for a GitHub issue — and planted a bookmark by that name. Use that string verbatim — it's what Linear expects and it round-trips cleanly when the PR is reopened or rebased. `/task` may also pass it as the argument to this skill; an explicit argument wins.
2. **Tracker ID in a `**/*TODO.md`** (area queues like `SECURITY_TODO.md` included). Check section headers (`## ACME-407 — Add rate limiting`) first, then trailing item tags (`- [ ] … [ACME-407]`, `[#42]`). `/task implement` writes the header form when it seeds a breakdown, so this survives a session boundary that the context above does not. Build the name as in option 3.
3. **Tracker ID in `trunk()..@` commits, no `/task` context.** Scan `jj log -r 'trunk()..@' -T description` for `[A-Z]+-\d+` or `#\d+`. Construct `<git-user>/<tracker-id-lowercase>-<kebab-from-commit-title>` to mirror Linear's format, or `<git-user>/<number>-<kebab-from-commit-title>` for a GitHub issue. Get `<git-user>` from the local part of `jj config get user.email` (e.g. `max@looplab.se` → `max`). Linear matches on the tracker ID regex, not the exact slug, so close-enough is fine.
4. **No tracker ID anywhere.** Use `feat/`, `fix/`, `refactor/`, `docs/`, `test/`, `chore/` — match conventions from `gh pr list --limit 10`.

Then create or move it, by name both times:

```bash
jj bookmark create <branch-name> -r @-   # NEW
jj bookmark move <branch-name> --to @-   # UPDATE: the bookmark step 2 matched to the open PR
```

A pinned bookmark that `/task implement` planted at claim already exists with no PR: move it, don't create it. Never move "the closest bookmark" instead: the bookmark nearest `@-` can be `main`. To target a commit other than `@-`, pass its change id to `-r`.

### 4. Push

```bash
jj git push --bookmark <branch-name>
```

### 5. Create or update PR

```bash
# NEW
gh pr create --head <branch-name> --title "<title>" --body "<description>"
# Forked repo:
gh pr create --head <user>:<branch-name> --title "<title>" --body "<description>"

# UPDATE — push already updated the PR. Optionally comment:
gh pr comment <pr-number> --body "Updated with latest changes"
```

Return the PR URL.

### 6. Watch until it ends

After a push the PR waits on CI, review and a merge, and this session wrote the code, so it is
best placed to act on each. Arm a watcher after every run that pushed, new PR or update, unless
one for this PR is already running in this session. A run that stopped before pushing has
nothing to watch.

Run it with `run_in_background`. It polls once a minute without spending a turn, has no time
cap, and exits with one line only when the session has something to do. It starts from the
PR's current state, so a review or red check that was already there doesn't wake it again.

```bash
q='[.state, (.reviewDecision // ""), (if any(.statusCheckRollup[]?; (.conclusion // .state // "") | test("FAILURE|ERROR|TIMED_OUT|CANCELLED|ACTION_REQUIRED|STARTUP_FAILURE")) then "red" else "ok" end)] | join(" ")'
v() { gh pr view <N> --json state,reviewDecision,statusCheckRollup --jq "$q"; }
prev=$(v); while sleep 60; do
  s=$(v) || continue
  if [ "$s" != "$prev" ]; then
    case "$s" in OPEN*CHANGES_REQUESTED*|OPEN*red) echo "$s"; break ;; OPEN*) ;; *) echo "$s"; break ;; esac
  fi
  prev=$s
done
```

Its exit notification brings the session back:

- **`MERGED`** → invoke `/skills:wrapup #<N>`, unless this session already wrapped `#<N>` up:
  an `/overview` guide with `auto_wrapup` can send that first.
- **`CLOSED`** → one line saying it closed unmerged. Nothing to wrap up.
- **`red`** → read `gh pr checks <N>` and the failing run's `gh run view <id> --log-failed`,
  name the cause, and offer the fix.
- **`CHANGES_REQUESTED`** → read the review and its unresolved threads, say what each asks,
  and offer to address them.

For the last two, arm the watcher again so it still sees the merge, and send a
`PushNotification` since the run now waits on the user. Commit and push a fix only on their yes:
they may be reviewing the PR as it stands, and the update run that ships it finds this watcher
running and leaves it. A closed session takes its watcher with it; `/overview`'s `auto_wrapup`
is the fallback there.

## When to Read References

Don't read these by default — only when the signal in parentheses is present.

- `references/issue-and-pr-refs.md` — args contain `#N` (e.g. `/skills:pr #26`). Disambiguates PR vs issue, seeds a new PR from an issue.
- `references/workspaces.md` — `Repo info` shows `origin <url>` (secondary jj workspace) instead of JSON. Covers slug extraction and `-R owner/repo` for every `gh` call.
- `references/templates.md` — when writing the PR description body. Covers project template paths and the fallback.

Most PRs trigger none of these. The workflow above is enough.

## Branch Naming

Step 3 above has the full priority order. Quick reference:

- Linear issue → `<user>/<tracker-id-lower>-<slug>` (Linear's format).
- GitHub issue → `<user>/<number>-<slug>`.
- Anything else → `feat/`, `fix/`, `refactor/`, `docs/`, `test/`, `chore/` — pick from `gh pr list --limit 10`.

## PR Title Format

Default: `<type>(<scope>): <description>` — match conventions from existing PRs.

A GitHub issue number keeps the default: the issue goes in the body (Tracker Links below), and repos that squash-merge turn the PR title into the commit message, where `#42 / …` would break conventional-commit release tooling.

**When a Linear key is in the branch name or args** (`ACME-3141`, `DEV-169`, `PROJ-42`), use `<TRACKER-ID> / <description>` instead. The tracker ID *replaces* the conventional prefix — don't combine the two. Convert the slug to a human-readable title in sentence case.

Examples:
- No tracker ID → `feat(auth): add OAuth2 login support`
- `/skills:pr max/acme-3141-decommission-legacy-billing` → `ACME-3141 / Decommission legacy billing`
- `/skills:pr max/dev-169-tenant-configurable-background` → `DEV-169 / Tenant configurable background`

Don't write `feat(branding): tenant-configurable background (DEV-169)` — the tracker ID goes in the prefix slot, not in parens at the end.

## Tracker Links

Scan the bookmark name and commit messages for tracker IDs (`ABC-123`, `#42`). Also check `**/*TODO.md` for recently checked-off items (`- [x]`) with tracker IDs. Include them in the PR description — Linear IDs bare, as `ABC-123`.

A GitHub issue goes in as `Closes #42` only when this PR finishes it: a `/task implement` run whose gate passed with no sub-issue still open, or `/todo implement` on the last open box under that issue's `## #42 — …` header, or on a box tagged `[#42]` itself. Anything else, including a bare run that found `#42` only in commits or the bookmark, is `Part of #42`, and the report says so in one line. The asymmetry decides the default: an issue left open is caught after the merge, where `/wrapup` and `/overview` both offer to close it, while one closed early goes unnoticed.

**A split issue.** When the caller says the issue continues in a later PR (an item after this one in `/task implement`'s **PRs** list, or a split the user or this session planned), link it as `Part of <ID>` on either tracker. On Linear that matters too: its docs list `Part of` as a non-closing magic word, which doesn't apply the *On PR merge* status (if a branch-link automation closes it anyway, `/wrapup` offers to reopen it). Directly beneath, add one line, `Next PR: <what the next PR ships>`, in the caller's words, with any later items after it as `; then <…>`, inside the template's issue-link section if it has one. That line is the only record of the split that outlives the session: `/wrapup` and `/overview` read it so they stop offering to close the issue, `/backlog next` puts it first, and `/task implement` reads it back to start the next PR. Write it only when the caller stated a split, because a guessed next PR sends all three after work nobody planned. Keep it a plain line, not a `- [ ]` box, which `/wrapup` would read as this PR's own leftover. On an update, rewrite the line to match the current plan, and drop it once this PR finishes the issue.

## Safety

- **NEVER** create a PR if the working copy isn't empty — `/skills:jj` commits first, then this workflow resumes at step 2.
- **NEVER** create or move bookmarks named `main`, `master`, `develop`, `staging`, `prod`.
- **NEVER** commit changes from this skill — commits belong to `/jj`.
- **NEVER** include secrets in PR descriptions or add AI attribution.
- Verify bookmark position before pushing.

## Errors

- **Working copy not empty**: not an error — `/skills:jj` commits, then continue at step 2.
- **Bookmark already exists**: `jj bookmark move <branch-name> --to @-`.
- **Push fails**: check `gh auth status` and remote permissions.
- **Multiple matching PRs**: use the most recent or ask the user.
- **Fork detection**: use `--head <username>:<branch>` syntax.
