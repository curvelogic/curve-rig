# curve-rig

Shared agent scaffolding for a family of repositories developed largely by
Claude Code agents. It makes a cloud session in any member repository come up
provisioned, gives every repo the same reviewer and the same beads workflow,
and keeps the per-repo instruction files from drifting apart.

What it is **not**: application code. Shared libraries, auth modules and
deploy pipelines for the apps themselves live elsewhere.

## Contents

| Part | What it does |
|---|---|
| `bin/rig-install` | Installs rig into `~/.claude` — the user-level skills, agents, SessionStart hook and owner guard. Run by a cloud environment's setup script. |
| `hooks/session-start.sh` | Provisions every trusted repo in the session: runs its `.rig/setup.sh`, installs pinned `bd`/`dolt`, materialises the beads store. |
| `bin/rig-relay` | The beads relay: a session stages its beads writes as a file and pushes it on an inbox branch; a member's workflow applies it. |
| `.github/workflows/beads-relay.yml` | The relay's reusable workflow, called by each beads-using member. |
| `.github/workflows/review-status.yml` | Turns `rig-review`'s verdict comment into the `rig-review` commit status GitHub merges on (*Merging: GitHub merges*). |
| `lib/` | Shell functions repos can source from their own `.rig/setup.sh`; `lib/pins.sh` pins every download. |
| `plugins/rig/` | The Claude Code plugin: skills, agents and the owner guard, for local sessions. |
| `plugins/rig/hooks/owner-guard.sh` | A PreToolUse hook that refuses every agent merge and status, a pass verdict or auto-merge on a held PR, a hold release, and removing the `owner-review` label (*The owner guard*). |
| `templates/` | Skeletons for a member repo's `CLAUDE.md` and `REVIEW.md`. |
| `docs/design.md` | Why it is shaped like this — read before changing delivery. |

## How it reaches a session

Cloud sessions do not install plugins that a repository enables, and a session
with several repositories runs none of their hooks. So rig is delivered in two
stages that do not depend on any repository's settings:

1. **Environment setup script** (before the session starts):
   `rig-install` puts rig's skills, agents, a user-level SessionStart hook
   and the owner guard into `~/.claude`.
2. **SessionStart hook** (once the session's network proxy is up): provisions
   each repository present.

Local sessions use the plugin instead: see *Using rig locally*.

A cloud session can read the beads tracker but cannot write it: it can push
branches only, and beads lives on another ref. Its beads writes reach the
tracker through the relay — staged as a file, pushed on an inbox branch,
applied by CI. Why, and how: [`docs/relay.md`](docs/relay.md).

Full account: [`docs/design.md`](docs/design.md).

### The reviewer in a session started early

A session builds its list of agent types once, when it starts, and re-reads
skills and settings later. Some cloud sessions (threads in a Claude
project, for one) start while the environment's setup script is still
running, so `rig-install` links `~/.claude/agents/rig-review.md` after the
list is built: the file is there and rig's skills appear, but dispatching
`rig-review` fails with "Agent type 'rig-review' not found". Nothing the
setup script does can change a running session's list.

So sessions dispatch the reviewer with the `rig-review-dispatch` skill. It
uses the `rig-review` agent type where the session lists it, and otherwise a
`general-purpose` agent told to read `rig-review.md` and follow its body as
its instructions: the same gates, the same verdict comment and verdict line.
Nothing downstream depends on the agent's type name: the review-status
workflow reads the verdict line, and the owner guard checks commands. The
SessionStart hook names the skill in its output once the reviewer is
installed.

To see the list a session built, dispatch `rig-review` and read the error.
To see what a session started now would list, with no model call:

```bash
claude -p --output-format stream-json --verbose 'Reply OK.' </dev/null \
  | jq -r 'select(.type == "system" and .subtype == "init") | .agents[]'
```

`bin/rig-hook-test` starts such a session, so it passes even where an
early-started session lacks the agent type.

## Using rig in a cloud environment

In the environment's setup script, pinned to a reviewed commit, naming the
GitHub owners whose repositories rig may provision:

```bash
RIG_REF=<full commit SHA>
RIG_HOME="$HOME/.local/share/curve-rig"
git init -q "$RIG_HOME"
git -C "$RIG_HOME" fetch -q --depth 1 https://github.com/curvelogic/curve-rig "$RIG_REF"
# GitHub serves forks' commits from this URL too: check out only one on main.
git -C "$RIG_HOME" fetch -q https://github.com/curvelogic/curve-rig main
git -C "$RIG_HOME" merge-base --is-ancestor "$RIG_REF" FETCH_HEAD ||
    { echo "RIG_REF $RIG_REF is not on curve-rig's main; not installed" >&2; exit 1; }
git -C "$RIG_HOME" checkout -q "$RIG_REF"
"$RIG_HOME/bin/rig-install" --trusted-owners acme
```

Repositories owned by anyone else are never touched — including ones an
agent clones during the session.

`rig-install` also adds one rule to the user-level `~/.claude/CLAUDE.md`,
merged between markers and leaving the rest of the file alone: agents put
no `Claude-Session:` trailer or claude.ai session link in commits, PR titles,
PR descriptions or PR comments, since in a public repository such a link
publishes an identifier for the session's transcript. `Co-Authored-By:`
stays. A user's CLAUDE.md takes precedence over the default attribution
guidance. The rule's text is `templates/user-CLAUDE.md`; on a machine
without the installer, add it to `~/.claude/CLAUDE.md` by hand.

### Merging: GitHub merges

No agent merges a PR. `rig-review` records its verdict, and GitHub merges
on it:

1. Every verdict comment ends with a verdict line,
   `<!-- rig-review-verdict pass|wait|fail <head SHA> [<note>] -->`
   (`plugins/rig/agents/rig-review.md` → *Verdict*).
2. A member workflow calling `.github/workflows/review-status.yml` reads
   each new comment from the login agents act as. It turns the line into
   the `rig-review` commit status on that SHA: `success` for `pass`,
   `pending` for `wait`, and `failure` for `fail`. A `pass` gives
   `pending` instead if the PR is held, or if anyone but the reviewer's
   login or a login in the caller's `authors` input (by default
   `dependabot[bot]`) opened it: such a PR never gets `success`, whatever
   the verdict says. It posts nothing for a SHA that is not the PR's
   current head (`bin/rig-review-status`).
3. On a pass that `REVIEW.md` lets agents merge, `rig-review` switches on
   auto-merge through the cloud session's proxy route
   (`PUT repos/OWNER/REPO/pulls/<n>/ccr/auto_merge`, with the
   `merge_method` `REVIEW.md` names).
4. GitHub merges once the ruleset's required checks pass, `rig-review`
   among them. A status belongs to its commit, so a push after the
   verdict leaves the new head without one, and the PR stays unmerged
   until a new review passes it.
5. The session that dispatched the review confirms the landing by
   content, once GitHub has merged (`subscribe_pr_activity`, or its next
   check), and runs any post-merge check `REVIEW.md` names.

Who merges what is unchanged: `REVIEW.md` still decides it. A PR the
owner merges gets a `wait` line, so its status stays `pending`, and the
owner merges it by hand, bypassing the ruleset. So does a PR opened by
anyone outside the reviewer's login and `authors`.

The owner guard holds agents to two shapes: the auto-merge switch, and a
new PR comment carrying a `pass` line. It allows each only for a PR that
is readable and not held. It refuses every merge route, and any commit
status or check run an agent tries to post (*The owner guard*). The
installer writes no permission rules: auto mode's classifier judges both
shapes like any other command, so no wildcard rule can approve more than
was meant.

**A member needs, set by the owner:**

- the caller workflow, on its default branch, pinned to a commit of rig
  on `main`:

  ```yaml
  # .github/workflows/rig-review-status.yml
  name: rig-review status
  on:
    issue_comment:
      types: [created]
  permissions: {}
  jobs:
    status:
      uses: curvelogic/curve-rig/.github/workflows/review-status.yml@<sha>
      with:
        rig-ref: <the same sha>
        reviewer: <the login agents act as>
        # optional; the default is dependabot[bot]
        authors: <space-separated logins>
      permissions:
        statuses: write
        pull-requests: read
        issues: read
  ```

- a ruleset on the default branch that requires its CI checks and
  `rig-review`, each from GitHub Actions (integration 15368, so a status
  posted with a person's token does not count), with the owner on the
  bypass list so that owner-reserved PRs can still be merged by hand:

  ```bash
  gh api -X POST repos/OWNER/REPO/rulesets --input - <<'EOF'
  {
    "name": "default branch: CI and rig-review",
    "target": "branch",
    "enforcement": "active",
    "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
    "bypass_actors": [
      { "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always" }
    ],
    "rules": [
      { "type": "required_status_checks",
        "parameters": {
          "strict_required_status_checks_policy": false,
          "do_not_enforce_on_create": false,
          "required_status_checks": [
            { "context": "<each CI job's check name>", "integration_id": 15368 },
            { "context": "rig-review", "integration_id": 15368 }
          ] } }
    ]
  }
  EOF
  ```

  A check whose name changes from run to run (a matrix job named after a
  dynamic set) cannot be required by name. `rig-review` passes only a head
  whose CI has all passed, so its status covers those checks too.
- auto-merge allowed, and merged branches deleted:

  ```bash
  gh api -X PATCH repos/OWNER/REPO -F allow_auto_merge=true -F delete_branch_on_merge=true
  ```

- a read-only default workflow token, and no workflow but the caller
  granting `statuses: write` (or `contents: write`, which can merge).
  The ruleset trusts GitHub Actions as a whole, not rig's workflow, so
  any job with `statuses: write` could post `rig-review`; with the
  default read-only, a test or build script run by CI cannot:

  ```bash
  gh api -X PUT repos/OWNER/REPO/actions/permissions/workflow \
      -f default_workflow_permissions=read -F can_approve_pull_request_reviews=false
  ```

Until a member has all four, the auto-merge call is refused, and
`rig-review` reports a passed PR as awaiting the owner's merge.

**Known residual risk.** Agents act as the owner's account. Any agent
holding that token could post a `pass` verdict line, just as it could
call a merge endpoint before, and the owner's bypass of the ruleset is
the account's, not only the person's. The guard is the boundary for
those calls. It is not the boundary for a pushed workflow: an agent can
push a branch carrying an `on: push` or `pull_request` workflow that
grants itself `statuses: write`, and that job's token can post a
`success` `rig-review` on any SHA, a held PR's head included (with
`contents: write`, it can merge outright). The guard never sees a file
push, and the ruleset cannot tell that job from rig's. Only review
catches it: a PR that adds or changes a workflow is always the owner's,
but the workflow runs before anyone reviews it. Closing this route needs
the status to come from an identity of its own (a GitHub App whose
integration the ruleset requires), which remains a later option. This
design narrows what the guard must police to two fixed shapes, and
moves the pinning to the reviewed SHA out of shell parsing and into
GitHub.

**Local sessions.** The auto-merge route belongs to the cloud session's
proxy, and the guard refuses `gh pr merge --auto`, so a reviewer in a
local session posts its verdict and leaves switching on auto-merge (or
merging) to the owner.

### The owner guard

Agents act on GitHub under the owner's login, so a comment such as a hold
release proves nothing about who wrote it. Members' `REVIEW.md` says what
counts as the owner's decision (`templates/REVIEW.md` → *Owner signals*),
and `plugins/rig/hooks/owner-guard.sh`, a PreToolUse hook, enforces the
part agents could get wrong. It refuses:

- every merge: `gh pr merge`, `gh api` or curl to a merge endpoint, the
  GitHub MCP merge and auto-merge tools, the Merges API and any GraphQL
  merge mutation, behind any wrapper (`time`, `timeout`, `xargs`, `sh -c`,
  a command substitution). It lets two shapes through, each only for a
  PR that is readable and not held (labelled `owner-review`, or with "Do
  not merge — owner review" in its body, a comment or a review):
  switching on auto-merge (`PUT …/pulls/<n>/ccr/auto_merge`), and a new
  PR comment carrying a `pass` verdict line, which must be the only thing
  the command posts (*Merging: GitHub merges*);
- posting a commit status or check run: the `rig-review` status comes
  only from the member's workflow;
- taking a hold away: editing or deleting the PR body, comment or review
  that carries the hold line;
- posting text that reads as a hold release, in a comment, review, PR or
  issue, by `gh`, curl or the GitHub MCP tools;
- removing the `owner-review` label, or deleting or renaming it.

It reads the PR with `gh api` (REST, which cloud sessions allow) and fails
closed: an auto-merge switch or pass verdict it cannot tie to one
readable PR and repository, a payload it cannot read, a GraphQL mutation that edits or deletes, or any
GitHub call when `jq` is missing, is refused with a message saying how to
proceed. A refused call does not run; the session gets the guard's reason
as the tool's result, for example:

```text
PreToolUse:Bash hook error: [command hook]: rig owner guard: acme/app#12 is
held for the owner: it carries the `owner-review` label. Only the owner
merges a held PR, by pressing merge on GitHub; ...
```

`rig-install` registers it at user level for cloud sessions, which load no
plugins; the plugin's `hooks/hooks.json` registers it for local ones. It
is a guard against mistakes and injected instructions, not a sandbox: a
command assembled at run time is not seen. It leaves writes to the
default branch (`git push`, ref updates, the Contents API, the MCP file
tools) to branch protection: it runs in every session, and some members
have agents commit to the default branch. `bin/rig-guard-test` covers
every route above.

## Using rig locally

In the member repo's committed `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "curvelogic": {
      "source": { "source": "github", "repo": "curvelogic/curve-rig", "ref": "<release tag>" }
    }
  },
  "enabledPlugins": { "rig@curvelogic": true }
}
```

Tags are protected by a ruleset (no updates, no deletion), so a release
tag cannot be moved under you.

## Making a repo a member

- Add `.rig/setup.sh` if the repo needs a toolchain beyond the base image.
  It may source `$RIG_HOME/lib/*.sh`. See `docs/design.md` → *Repo contract*.
- Start `CLAUDE.md` and `REVIEW.md` from `templates/`.
- If it uses beads, a `.beads/` directory is detected for provisioning; to
  keep writes from cloud sessions, add the relay workflows
  ([`docs/relay.md`](docs/relay.md) → *Adopting it*).
- For GitHub to merge what `rig-review` passes, the owner adds the
  review-status caller workflow, a ruleset and the repository settings
  (*Merging: GitHub merges*).

## Status

Scaffolding. What exists and what comes next: [`docs/plan.md`](docs/plan.md).
