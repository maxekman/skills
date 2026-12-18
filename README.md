# skills

My preferred way of working with Claude Code, packaged so it installs in one step.

This is less a toolbox than a loop. The skills are written to hand off to each other —
a ticket becomes a branch name, the branch name becomes a PR title, the PR attaches
itself back to the ticket — so that the boring connective work between "I picked up an
issue" and "the PR is open" stops needing a human in the middle.

They are written to be invoked by the agent when the trigger fires, not only typed by hand.
That distinction matters more than the skills themselves; see
[Making them operational](#making-them-operational).

## The loop

```
  /backlog next               what to work on, ranked — or `place` a new issue first
         │
  /task implement ABC-123     pick up the ticket; pins the branch name from its slug
  /task implement "<what>"    …or describe the work: finds the issue, or opens one
         │
  /todo                       break it into steps, as working memory while building
         │
  /grill-me                   before anything large: resolve the plan's open questions
         │
    …build…
         │
  /task verify ABC-123        is it all there? each criterion checked against the code
         │
  /jj                         commit — split what should never have been one commit
         │
  /skills:pr                  open or update the PR; the tracker re-attaches itself
         │
    …review, merge…           the session watches, offers fixes, wraps up on merge
         │
  /wrapup                     sync to trunk, check what deployed, list what the PR left behind
         │      └───────▶     /recap #N — tell the non-technical people what it means
         │
         └──────────────▶     back to /backlog next
```

Not every change needs the whole loop. A one-line fix is `/jj`, `/skills:pr`, and `/wrapup`
once it lands. A vague feature request is `/grill-me` first and possibly nothing else for a
while. `/backlog` runs on its own rhythm — before picking work up, and periodically over the
pile you are not looking at.

`/recap` stands beside the loop rather than in it. It reads what the loop leaves behind —
merged PRs, commits, changelogs, closed tickets — and writes a short plain-language update for
people who will never open the repo: last week by default, any window you name, or one PR.

`/overview` stands above the loop. When several sessions run it in parallel, one per jj
workspace under a client or project folder, it runs in its own tab at that folder and keeps a
board: which issue each workspace is on, which session is waiting on you, which PR went red or
merged, and which workspace is free for the next item. You start the work in the
sessions. It monitors, suggests, and acts only on a yes.

`/security-baseline` stands beside the loop too. Run it when a repo is set up or adopted, and
again when a change adds a CI workflow, a Dockerfile, IaC or agent settings. It checks the repo
against a baseline of development security hygiene: pinned actions and images, least-privilege
CI tokens, keyless cloud access, non-root containers, secret and dependency scanning,
authorization coverage tests, loopback-only dev servers, and agent allowlists. It records the
gaps in the repo's own security register and fixes nothing unasked.

## The skills

| Skill | Use it for |
|---|---|
| `/task` | Linear (MCP) or GitHub Issues (`gh`) — create, update, search, and `implement`, which takes an issue id *or* a plain description of the work, then carries the finished work through to a commit and PR. Given a description it searches the tracker first and opens an issue assigned to you only if nothing matches. `verify` checks an in-progress issue's acceptance criteria against the code, with `file:line` evidence |
| `/backlog` | The plural counterpart to `/task`: rank what to work on next, decide where a new issue belongs, and groom statuses, priorities and stale relations in bulk. Linear or GitHub Issues |
| `/todo` | A local `TODO.md` as working memory for a multi-step change. The counterpart to `/task`: the tracker holds the goal, this holds the steps |
| `/grill-me` | Stress-testing a plan before executing it — one question at a time, each carrying a recommended answer, exploring the codebase instead of asking whenever the answer is already there |
| `/jj` | Any commit, describe, rebase, split, absorb, or conflict resolution. Splits a working copy that mixes unrelated changes into separate commits |
| `/skills:pr` | Opening or updating a GitHub PR. Handles branch naming and push, then watches the PR — offering fixes for red checks and requested changes — and runs `/wrapup` once it merges. Every PR targets the default branch: work built on an open PR waits for it or joins it, never stacks |
| `/wrapup` | After the merge: fetch and move onto a fresh change when nothing else is in flight, watch the deploy and smoke runs the merge triggered and probe dev/staging read-only, then list what the PR left behind — unresolved threads, open tracker issues, TODO items — and offer to file or close them |
| `/recap` | A short plain-language update for non-technical readers — what is live, what is done, what is in progress, what to watch — from merged PRs, commits, changelogs and closed tickets. Last 7 days by default, any window, or a single PR. Read-only; it never posts |
| `/overview` | A live guide for many parallel sessions, started from the umbrella folder above their jj workspaces. Watches each session's state, stack, PR and issue, pushes a notification when something needs you, suggests the next ranked item for an idle free workspace, and after a merge offers to close an issue that did not auto-close. `init` sets up a folder, `status` prints the board once, and `find` names the live session in a workspace, path or issue, so another session can message it |
| `/security-baseline` | Check a repo against a development security baseline — CI workflows, pins, containers, scanning, secrets handling, authorization coverage, local dev bindings, agent settings, branch protection — and record the gaps in the repo's own register. `delta` checks only what changed since the last check. In a public repo, findings stay in the conversation. Read-only apart from the register |

Not every change starts from a ticket. `/task implement "fix the flaky retry test"` searches the
tracker for that work, adopts it if it is already filed, and otherwise opens an issue assigned to
you and moved to in progress — but only once you approve the plan, so a rejected plan writes
nothing. For several issues at once, or anything epic-shaped, `/backlog` is the right tool.

Where they interlock: `/backlog next` picks the issue and `/task implement` pins a branch name
from the tracker's own slug, `/skills:pr` reuses that name verbatim so the tracker auto-attaches
the PR, and `/jj` keeps the commits underneath one intent each.

`/backlog` exists because neither tracker exposes an ordering primitive — Linear's MCP has no
`sortOrder` or `position`, and GitHub has no priority field and no `gh` access to board order.
Backlog order is derived from priority, blocking edges and milestones — on a GitHub repo
without priority labels, from milestones and how much open work an issue unblocks — so it
carries an explicit rank contract and a priority rubric rather than pretending an issue can be
dragged. It also holds the write contract that stops a status change from silently vanishing:
resolve state names instead of guessing them, never send `state` in the same atomic call as a
`patch`, and read the result back before saying it worked.

## Install

```
/plugin marketplace add maxekman/skills
/plugin install skills@maxekman
```

To give a whole repository the same workflow, commit this to its `.claude/settings.json` —
everyone who clones it then gets the skills with no install step:

```json
{
  "extraKnownMarketplaces": {
    "maxekman": {
      "source": { "source": "github", "repo": "maxekman/skills" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": { "skills@maxekman": true }
}
```

Note the doubled `source` key — the outer one holds the source *object*, and the inner
one names its type. A flat `{ "source": "github", "repo": ... }` fails settings validation.

> **A same-named skill in `~/.claude/skills/` silently overrides the plugin.** Precedence is
> enterprise > personal > project, so an old personal copy keeps winning with no error to
> tell you. If you have been carrying your own `jj` or `pr` skill, delete it after
> confirming the plugin loaded.

> **Type `/skills:pr`, not `/pr`.** A plugin skill is named `<plugin>:<skill>` and keeps its
> short name only as an alias — and only while nothing else claims it. Claude Code 2.1.267
> ships a built-in skill called `pr`, so that alias is dropped at load time: `/pr` resolves to
> nothing, and an agent that calls it gets *Unknown skill: pr*. The others still answer to
> their short names, but `/skills:<name>` is the spelling that always works, and the one to put
> in a `CLAUDE.md`.

Releases are automatic. Every merge to `main` reads the conventional-commit types that landed
and bumps the plugin version accordingly — a fix is a patch, a new skill a minor, a removed or
renamed skill a major. Docs-only changes ship without a release. Each one is tagged
`skills--vX.Y.Z` and published to [Releases](https://github.com/maxekman/skills/releases).

That is what `autoUpdate` depends on: the installer caches the plugin under its manifest
version and skips any update reporting a version it already has, so a change only reaches you
once a release has gone out. Pre-1.0, expect breaking changes to arrive as major bumps rather
than as a stable `1.x` promise.

## Making them operational

Installing the skills is the easy half. A skill nobody invokes is inert, and in practice
you will not remember to type `/jj` every time — which means the workflow only becomes real
once the agent reaches for these on its own.

That is what a global `CLAUDE.md` is for. It is loaded into every session in every project,
and it is where you say *when* each skill fires and what the surrounding rules are:

```markdown
### Skills (slash commands)
Invoke autonomously when the trigger fires — do not improvise the workflows these encapsulate:
- `/skills:jj [message]` — any commit, `jj describe`, rebasing stacks, `jj split`, `jj absorb`…
```

[**`CLAUDE.global-example.md`**](CLAUDE.global-example.md) is close to the file I actually
run. Copy it to `~/.claude/CLAUDE.md` and adapt it — the trigger lines are the part that
makes this repo work; the conventions and anti-patterns below them are mine, and you should
expect to disagree with some.

Two things it is worth keeping whatever else you change:

- **Trigger phrasing over description.** "Any commit, rebase, split, or conflict
  resolution" fires reliably; "use for version control" does not.
- **Keep it short.** It competes for context with the actual work, every session. Mine is
  40 lines. If a rule has never been violated and realistically never would be, cut it.

## Requirements

`jj` ([Jujutsu](https://jj-vcs.github.io/jj/)) is my version control of choice, and `/jj`,
`/skills:pr` and `/wrapup` assume it — they speak bookmarks and revsets, not branches. If you
are on plain git those three will not be much use to you, though `/task`, `/todo`,
`/grill-me`, `/recap` and `/security-baseline` work either way.

- `jj` for `/jj`, `/skills:pr` and `/wrapup`; `gh` for `/skills:pr`, `/wrapup` and GitHub-backed `/task` and `/backlog`
- A Linear MCP server for Linear-backed `/task` and `/backlog` — both fall back to GitHub Issues
- `jj` or `git` for `/recap`; `gh` makes it far better, since PR descriptions say *why*
- `/overview` needs `jj` or `git`, `gh`, and `/usr/bin/python3` (macOS ships 3.9); it reads Claude Code's local session registry, so it only sees sessions on the same machine
- `/security-baseline` needs `jj` or `git`, and `gh` for the repo settings; `gitleaks` makes its history check possible
- `/todo` needs `/jj` and `/skills:pr` only for `implement`'s delivery; `/grill-me` has no dependencies

## Credits

`/grill-me` began as a fork of the skill in
[mattpocock/skills](https://github.com/mattpocock/skills) and has since diverged: upstream
is now a shim that delegates to a `grilling` skill and sets `disable-model-invocation:
true`. This copy keeps the instructions inline and stays model-invocable, so a project rule
can require it automatically rather than waiting for someone to type it.

## License

Apache 2.0 — see [LICENSE](LICENSE).
