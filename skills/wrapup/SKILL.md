---
name: wrapup
argument-hint: "[#N, PR url, or bookmark]"
allowed-tools: Bash(jj *), Bash(gh *), Bash(curl *), Read, Grep, Glob, Skill, TaskStop, PushNotification
description: Post-merge wrap-up for a GitHub PR. Fetches and moves onto a fresh change on trunk when nothing else is in flight, confirms the merge actually reached dev or staging (the deploy and smoke runs it triggered, plus a read-only health probe), and lists the work the PR left behind - unresolved review threads, unchecked PR-body items, tracker issues that did not close, open TODO.md items, new TODO/FIXME lines. Use whenever the user says a PR merged, landed, or went in, asks to wrap up or clean up after a merge, asks what is left from #N, or wants to know whether staging picked up the change, even without the words "wrap up". Opening or updating a PR belongs to /skills:pr; choosing what to work on next belongs to /backlog.
---

# Post-merge Wrap-up

The step after a PR merges: get the local repo off the dead stack, confirm the change is live
where it auto-deploys, and surface what the PR left undone. It never opens PRs (`/skills:pr`)
or picks the next issue (`/backlog`) — it ends by pointing at the next task: the issue's next PR
when the merged one named it, `/backlog` otherwise.

Handle: $ARGUMENTS

## Context

- `jj status`: !`jj status 2>/dev/null || echo "not a jj repo"`
- Local stack: !`jj log -r 'trunk()..@' 2>/dev/null || echo "no trunk() resolvable"`
- Bookmarks: !`jj bookmark list 2>/dev/null || echo "none"`
- Repo info: !`gh repo view --json nameWithOwner,defaultBranchRef 2>/dev/null || jj git remote list 2>/dev/null || echo "no remote detected"`
- Recently merged by me: !`gh pr list --author @me --state merged --limit 3 --json number,title,headRefName,mergedAt 2>/dev/null || echo "gh unavailable"`

## Workflow

Resolve the PR before fetching: fetch can drop the merged bookmark, and with it the easiest
way to tell which PR this stack belonged to.

### 1. Resolve the PR

First that fires:

1. **Argument** — `#N`, a number, or a PR URL → that PR. A bookmark name →
   `gh pr list --head <name> --state all`.
2. **Local stack** — a bookmark in the `Local stack` above → `gh pr list --head <bookmark> --state all`.
3. **Recently merged by me** — the newest entry. If several merged within the same hour and
   nothing local disambiguates, ask which.

```bash
gh pr view <N> --json number,title,url,state,mergedAt,mergeCommit,commits,body,headRefName,autoMergeRequest,closingIssuesReferences
```

Then branch on `state`:

- **MERGED** → continue. If a `/skills:pr` merge watcher for this PR is still running in this
  session, stop it with `TaskStop`: there is nothing left for it to see.
- **OPEN** with `autoMergeRequest` set, or the user said "once it lands" → the merge is minutes
  away, so wait rather than send them back later. Run the wait with `run_in_background`: it
  outlasts a foreground call's timeout, and a bare `sleep` is refused there.
  ```bash
  for i in $(seq 15); do s=$(gh pr view <N> --json state --jq .state); [ "$s" != OPEN ] && break; sleep 60; done; echo "$s"
  ```
  Its exit notification brings you back. Still `OPEN` → report `gh pr checks <N>` and stop.
- **OPEN** otherwise, or **CLOSED** unmerged → report state, `reviewDecision`, and checks, then
  stop. Nothing below means anything until it merges.

### 2. Sync

```bash
jj git fetch
```

Fetch often finishes the job itself: once it sees the PR's commits landed, it abandons the local
copies and rebases `@` onto trunk. If `jj log -r '@- & trunk()'` lists a commit, `@` is already
where it belongs — skip the move and go straight to the leftover check below. Moving anyway
just stacks a second empty change.

Otherwise, move only when it can't strand anything: `@` has no changes, **and** every commit in
`trunk()..@-` is one of the PR's `commits[].oid` (an empty set qualifies). Commits are signed at
push time, so local ids equal the pushed ones and the comparison is exact.

```bash
jj log --no-graph -r 'trunk()..@-' -T 'commit_id ++ "\n"'
```

- **Safe** → `jj new trunk()`.
- **Not safe** → leave `@` where it is and name what blocked it (working-copy changes, or the
  unrelated commits by title). Read `references/sync.md` — the blocker is often work built on
  top of the merged PR.

Either way, check that no merged commits are still visible:
`jj log -r '::visible_heads() & (commit_id(<oid1>) | commit_id(<oid2>))'` — anything listed is
a leftover; `references/sync.md` covers abandoning exactly those.

### 3. Live systems

Always report what the merge commit triggered — this is the cheapest signal there is, and a
red run on `main` is the most important thing the wrap-up can find:

```bash
gh run list --commit <mergeCommit.oid> --json databaseId,workflowName,event,status,conclusion,url
```

Then look for deployed environments: a repo-local skill whose name mentions verify or deploy
under `.claude/skills/`, `environment:` blocks in `.github/workflows/*`, and staging/dev
sections in `CLAUDE.md` or `AGENTS.md`. Found any → read `references/live-systems.md`. Found
none → report "No deployed environments detected" and move on.

### 4. Leftovers

Collect from every source; an empty source is omitted from the report, not listed as "none".

- **PR body** — unchecked `- [ ]` items in `body`.
- **Review threads** — unresolved ones. `gh pr view` has no field for this, so ask GraphQL:
  ```bash
  gh api graphql -F o=<owner> -F r=<repo> -F n=<N> -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{isResolved path line comments(first:1){nodes{author{login} body url}}}}}}}' \
    --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved | not)'
  ```
- **Tracker** — a tracker ID from `headRefName` or the title (`[A-Z]+-\d+`), or
  `closingIssuesReferences`. Read it with `/skills:task show <id>`: state, assignee, and any
  open sub-issues. Then sort it by the PR body:
  - **Continues** — a `Next PR:` line under `Part of <id>`, or a next PR this session planned.
    Open by design, so it is no leftover: report `stays open, #N names the next PR`, and it
    sets the closing line below. Closed anyway, because a merge automation fired on the branch
    link → offer to move it back to its `started` state.
  - **Part of, no `Next PR:` line**, as on every PR from before the line existed → it may be
    done or half done, and only its criteria tell. Offer `/skills:task verify <id>` before any
    close: met → close it then; unmet → those lines are the next PR's scope.
  - **Otherwise** still open → the auto-close usually didn't fire.
- **TODO.md** — open items under a `## <ID> — …` header or tagged `[<ID>]`, in `**/*TODO.md`
  (area queues like `docs/SECURITY_TODO.md` included).
- **Diff** — `TODO`, `FIXME`, `XXX`, `HACK` used as comment markers (`# TODO:`, `// FIXME`,
  `<!-- TODO`) on added lines in `gh pr diff <N>`. Only added lines, because pre-existing
  markers aren't this PR's leftovers. Only markers, because prose that merely mentions the word
  (docs about `TODO.md`, a sample report line) isn't a note anyone left for later.
- **Session** — anything `/task implement` reported as consciously left out of scope, if it ran
  in this session.

### 5. Report

Print it as markdown, not inside a code block, where links don't render:

```markdown
## Wrap-up — [#<N>](<url>) <title>

**Sync**: fetched; @ is a new change on main (or: left in place — <reason>)

**Live systems**
- Release (push) ✓
- <one line per environment, when step 3 found any>

**Remaining work**
- **Tracker**: [ACME-407](<url>) / Add rate limiting still "In Review" (did not auto-close)
- **Review**: 2 unresolved threads — <links>
- **PR body**: `- [ ] update runbook`
- **Diff**: `lib/foo.ex` `# TODO: drop shim after v3`

<the one batched offer>

Explain it to stakeholders: /skills:recap #<N>
Ready for the next one: /skills:backlog next ACME-407
```

The last two lines have their own conditions, below; when they apply, they close the report in
that order, after the offer, so the pointer to the next task is the last thing the user reads.

Name each issue and PR with its title the first time the report mentions it: `ACME-407 / Add
rate limiting`, `#42 / Fix the footer links`, `PR #541 / Add the export endpoint`, and
`app#123 / …` for another repo in the same org, `org/repo#123 / …` across orgs. A bare key makes
the user stop and look it up before they can answer the offer. Make every key a markdown link
to its issue or PR, `[ACME-407](<url>) / Add rate limiting`: a terminal that supports links
shows only the key and opens it on Cmd-click, and any other prints the URL beside it. Later
mentions drop the title but keep the link. A key inside a command stays plain, since the
command has to stay runnable when copied. Use the titles and URLs this run already read and
fetch the missing ones in one batch before printing: `gh issue view <n> --json title,url`,
`gh pr view` when `<n>` is a PR, `/skills:task show <id>` on Linear. On GitHub,
`https://github.com/<owner>/<repo>/issues/<n>` also opens a PR. Copy the tracker's title as
written, since that is what the user can search for; when a lookup fails, leave the key bare
rather than guess.

Then make **one** batched offer covering whichever apply: close the tracker issue (via
`/skills:task update <id> status done`; never one that continues, and a `Part of` with no
`Next PR:` line gets the verify offer instead), file follow-ups (via `/skills:task create`, one
per leftover the user picks), prune finished TODO items (`/skills:todo prune done`). Act only on
what the user approves.

When `/skills:pr`'s merge watcher started this run, nobody asked for it and the user may be
away. Run it in full all the same. A merge says the PR landed, not that the work is done, so
sort the tracker as step 4 does and make every leftover a follow-up to offer. Send a
`PushNotification` when the report ends with an offer, so the user knows a yes is waiting; a
wrap-up with nothing to approve stays quiet.

When the PR closed a tracker issue or went out in a release — a sign that someone outside the
team is waiting on it — add one line: `Explain it to stakeholders: /skills:recap #<N>`. Offer
it; don't run it, since who hears about the change is the user's call.

When sync moved `@` onto a fresh change on trunk, end with one pointer to the next task, even
when work remains or a run failed. Leftovers are rarely the next task: follow-ups reach the
tracker through the offer, where `/backlog` ranks them in the same thread, and a wait on billing
or a release is no task at all. Neither is a rollout still to run against live systems, even with the issue moved
back to In Progress until it is done: it needs no workspace. When sync left `@` in place, the
workspace isn't free, so leave the pointer out.

When the issue **continues**, is assigned to you, and no other workspace's stack carries its ID
(`jj log -r 'trunk()..working_copies() ~ ::@' --no-graph -T 'bookmarks ++ " " ++
description.first_line() ++ "\n"'`), its next PR is the next task, and the line is that:

```markdown
Next PR for [ACME-407](<url>): <the Next PR text>
/skills:task implement ACME-407
```

Unlike a leftover, it was planned, scoped and claimed, and this workspace holds its context. The
command needs no scope: `/task implement` finds the merged PR's `Next PR:` line itself, so it
also works after a compaction. Print it in place of the `/backlog` line, not beside it: two
pointers bury the one that matters, and the user can still ask `/backlog` for a ranking.

Otherwise the line is `Ready for the next one: /skills:backlog next <ref>`, naming the issue the
work continues from, so `/backlog` ranks from its thread even after a compaction or in a fresh
session. On Linear, `<ref>` is the tracker ID step 4 found (`ACME-407`), not the PR number,
which no Linear issue answers to. On GitHub Issues it is `#<N>` when the PR closes or references an issue: `/backlog`
resolves the PR to them, `Part of #M` included. A PR with no issue behind it, such as work picked
from a TODO.md or a doc's list, gets no ref: a bare PR number anchors on nothing and only leaves
the user asking what it is, while plain `/skills:backlog next` still anchors on the session.
Don't invoke it — picking the next task is the user's call.

## When to Read References

- `references/live-systems.md` — step 3 found an environment, a deploy workflow, or a repo-local
  verify skill.
- `references/sync.md` — step 2 refused to move, matched commits survived the move, or
  `Repo info` shows `origin <url>`.

Most wrap-ups read only `live-systems.md`, and a repo with nothing deployed reads neither.

## Safety

- Never move `@` over working-copy changes or unrelated commits — `jj new trunk()` would park
  them on a side head where they are easy to lose track of.
- Abandon only commits whose ids are in the merged PR's commit list, never by title — an
  unrelated local commit can share a title, and only the ids prove which ones the PR carried.
- Never touch protected bookmarks (`main`, `master`, `develop`, `staging`, `prod`).
- Live checks are read-only. Never dispatch a deploy, re-run a workflow, write to an
  environment's data, or switch a kube context — the wrap-up observes what the merge did.
- Production is out of scope unless the merge itself auto-deployed there.
- No tracker, TODO.md, or issue writes without the user's yes — the same rule `/task` holds.
