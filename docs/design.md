# Design

How rig reaches a Claude Code session, and the constraints that shape it.
Change the delivery path only with these in view.

## Constraints

Measured in Claude Code on the web (Anthropic-hosted cloud environments) and
confirmed against the Claude Code documentation:

1. **Repo-enabled plugins are not installed in cloud sessions.** A plugin a
   repository turns on via `enabledPlugins` / `extraKnownMarketplaces` loads
   in local sessions only.
2. **A multi-repo session runs no repository hooks.** It clones the
   repositories side by side and starts in their (non-git) parent, so no
   repository's `.claude/settings.json` hooks fire. Each repository's
   `CLAUDE.md` is still read.
3. **The environment setup script runs before the session's network proxy is
   up.** The proxy is what injects GitHub credentials, so the setup script
   cannot clone a private repository or fetch anything that needs them.
   A SessionStart hook runs after the proxy is up.
4. **`api.github.com` is scoped to the session's repositories.** Version
   lookups against other repositories get 403. Release-asset downloads
   (`github.com/<owner>/<repo>/releases/download/…`, including the
   `releases/latest/download/` redirect) work.
5. **A web session can push `refs/heads/*` only.** Pushes to tags, notes,
   `refs/dolt/*` and branch deletions are refused, so `bd dolt push` cannot
   work, and other `bd` writes succeed locally and are then lost with the
   container. Hence the relay — or a store kept on a branch, which a
   session can push (`relay.md` → *A store on a branch*).
6. **`mise` cannot provision a cloud session:** its installer host is denied
   by policy, and its default backend resolves versions via `api.github.com`
   (constraint 4). Member repos may keep `mise.toml` for local development,
   but `.rig/setup.sh` installs tools directly.
7. **User-level `~/.claude` is honoured** in cloud sessions: skills placed in
   `~/.claude/skills` load.

8. **The setup script can clone a public repository anonymously.**
   Constraint 3 concerns credentials, not the network: `git clone` of a
   public github.com repository works during setup.
9. **A user-level SessionStart hook written by the setup script fires.**
   `~/.claude/settings.json` written during setup survives the session's
   launch, and its `startup` hook runs once the session starts — in a
   multi-repo session too, where no repository's own hooks run.
10. **A session may build its agent list before the setup script ends.**
    In some cloud sessions (threads in a Claude project) the session starts
    while the setup script runs. Skills and settings written by the script
    are still picked up, but the list of agent types is built once, at
    start, so `rig-review` linked by the script is not a dispatchable type
    there. Sessions dispatch the reviewer through the `rig-review-dispatch`
    skill, which falls back to `general-purpose` running `rig-review.md`
    (README → *The reviewer in a session started early*).

Constraints 8 and 9 were checked with a stand-in public repository and a
trivial hook; rig's own setup-script path is proved once it is public
(see `plan.md`).

## Delivery: two stages

**Stage 1 — `bin/rig-install`**, run by the environment setup script after
it has fetched rig at a pinned commit. No GitHub credentials needed (rig is
public by then). It:

- links the plugin's skills and agents into `~/.claude/skills` and
  `~/.claude/agents`, and `bin/rig-relay` into `~/.local/bin`;
- records the trusted GitHub owners (`--trusted-owners`) in
  `~/.config/curve-rig/trusted-owners`;
- registers `hooks/session-start.sh` as a user-level SessionStart hook with
  the `startup` matcher, and the plugin's owner guard as a user-level
  PreToolUse hook (see *Security model*), in `~/.claude/settings.json`,
  merging rather than overwriting;
- adds rig's user-level rules in `templates/user-CLAUDE.md` (no session
  links in commits or PR text; PR text puts what matters first and folds
  the rest) to `~/.claude/CLAUDE.md`, between markers, keeping the rest of
  the file.
- writes no permission rules: agents never merge (README → *Merging:
  GitHub merges*), and the two calls a merge needs from an agent are left
  to auto mode's classifier like any other, so no wildcard rule can
  approve more than was meant.

**Stage 2 — `hooks/session-start.sh`**, a user-level SessionStart hook, so it
fires in single- and multi-repo sessions alike — once, at startup, not on
resume, clear or compaction. Cloud only (`CLAUDE_CODE_REMOTE=true`); on a
dev machine it exits at once. It finds the git repositories in the session
(real `.git` directories, not nested inside another found repo), skips any
whose origin owner is not trusted, and for each trusted one:

- runs the repo's `.rig/setup.sh`, if any, with `RIG_HOME` exported;
- if the repo has `.beads/`, installs pinned `bd` and `dolt` and
  materialises the beads store from `refs/dolt/data` over https.

It works to a deadline inside its registered timeout, gives everything it
runs `/dev/null` as stdin, prints one line per step (stdout becomes agent
context) and sends tool output to
`~/.local/state/curve-rig/session-start.log`, which also gets a copy of
every line it prints. It always exits 0.

**Local sessions** use the plugin: the repo enables `rig@curvelogic` in its
committed `.claude/settings.json`. Local provisioning stays with the developer
(e.g. `mise install`); the plugin carries skills, agents and the owner
guard (`hooks/hooks.json`), which is self-contained so that it runs from
the plugin cache as well as from rig's checkout.

**Fallback.** If stage 1 did not run (an environment without the setup
script), the member's `CLAUDE.md` — read in every session — tells the agent
to run the installer by hand. See `templates/CLAUDE.md`.

## Repo contract

A member repository may provide:

| Path | Purpose |
|---|---|
| `.rig/setup.sh` | Install the repo's toolchain and dependencies in a cloud session. Idempotent. May `source "$RIG_HOME/lib/common.sh"` etc. Runs with the repo as working directory. |
| `.beads/` | Presence opts the repo into beads provisioning. |
| `.rig/beads-ref` | One line, `refs/heads/<name>`: the store is kept on that branch, not `refs/dolt/data`. Sessions then push it directly; no relay. |
| `REVIEW.md` | Review criteria and sensitive areas for the reviewer agent. |
| `CLAUDE.md` | Built from `templates/CLAUDE.md`. |

Nothing else is required; a repo with none of these is left alone.

## Beads in a cloud session

- **A store on a branch.** Where the member commits `.rig/beads-ref`, rig
  clones the store from that branch with `dolt clone --ref` (bd cannot
  clone from a ref) and points an existing store's `origin` at it; the
  session then pushes with `bd sync`, through `rig-relay stage`. The rest
  of this section is about a store on `refs/dolt/data`, which is the
  default. When every member has switched, the relay goes (`relay.md` →
  *A store on a branch*).
- **Read:** `bd bootstrap` clones the store from `refs/dolt/data`. The tracked
  `.beads/config.yaml` usually names an ssh remote and the container has no
  ssh, so the remote is rewritten to https for the bootstrap and the tracked
  file restored afterwards. A store that fails to bootstrap is deleted rather
  than left empty, so the failure stays visible.
- **Role.** bd warns on every command while `beads.role` is unset
  (upstream issue 2950) and guesses the role from the origin URL. rig sets
  it to `maintainer` in the clone's `.git/config` when neither that nor the
  user's git config sets one: the session works the member's own store,
  which the relay stages, and `maintainer` is what `bd init` sets for the
  store's creator. `contributor` would route `bd list` and `bd ready` to a
  separate planning store where contributor routing is configured.
- **The checkout's location.** bd refuses a store under `/home/` that is
  outside the user's home folder, which is where a cloud session, running
  as root, keeps its checkouts. It reads the home folder from the account
  database, so setting `HOME` does not help, but it exempts the system
  temp folder. So where a store sits in that layout, the hook exports
  `TMPDIR` as the checkout's parent (the deepest folder covering every
  such checkout) for its own `bd` calls and, through `CLAUDE_ENV_FILE`,
  for the session's; `rig-relay` sets the same for its own calls, so it
  works where the hook did not run.
- **Never seed from `.beads/issues.jsonl`.** bd will hydrate an empty store
  from an export lying beside it, and the result looks healthy while being
  stale. A real store has a Dolt remote; that is the check.
- **Write:** the relay. A session stages its changes as one file and pushes
  it alone on a branch `beads-inbox/<time>-<label>` (`rig-relay stage`).
  The push dispatches a workflow on the member's default branch, which
  reads the file from the branch as data, applies it behind a staleness
  gate, pushes `refs/dolt/data` and deletes the branch. Beads writes reach
  the tracker as directly as possible: there is no review gate on them, and
  nothing reaches the default branch. See [`relay.md`](relay.md).

## Security model

- **Root with credentials.** Cloud sessions run as root with GitHub access
  to the session's repositories and whatever secrets the environment holds.
  Everything rig runs has that power, so rig runs as little as possible.
- **Trusted owners.** Only repositories whose `origin` is exactly
  `github.com/<owner>/<repo>`, with a trusted owner, are provisioned. The
  path is matched whole, because git resolves dot segments
  (`github.com/<trusted>/../<other>/x` fetches `<other>/x`). An agent
  cloning a third-party repository cannot get its `.rig/setup.sh` run, now
  or at a later startup.
- **Members are not isolated from each other.** One trusted member's
  `.rig/setup.sh` can change PATH, `~/.local/bin` or `$RIG_HOME` for the
  members provisioned after it. Trust is per owner, not per repository.
- **Pinned downloads.** Every binary is an exact release asset checked
  against a digest in `lib/pins.sh`; rig itself is fetched at a pinned
  commit. A compromised upstream release or a push to rig's `main` does not
  reach environments until a reviewed pin changes.
- **The beads relay** writes the tracker with a token that can push the
  member, so it runs only from the member's default branch. Its
  push-triggered half, which runs from an inbox branch, has
  `actions: write` only and no secrets; it just dispatches the other.
  Inbox branches are read with git as data and never checked out. It runs
  rig's scripts only at a commit on rig's `main`: GitHub serves forks'
  commits from rig's URL too.
- **Beads are unreviewed.** Any session that can push a branch — a
  prompt-injected one included — can write issues and memories that every
  later session reads. Members' `CLAUDE.md` says to read beads as notes,
  not instructions (`templates/CLAUDE.md`).
- **The denylist secret** lives in a `denylist` environment restricted to
  `main`. PRs are scanned by a `pull_request_target` workflow that runs the
  base branch's scanner over the PR's commits as data; no PR code runs with
  the secret. It scans only PRs from this repository's own branches, so a
  fork cannot probe the list through the public result; every push to
  `main` is scanned. A common word on the list would be masked as `***` wherever
  it appears in public logs, revealing it — keep entries distinctive.
- **Owner signals.** Agents act on GitHub under the owner's login, so
  nothing posted from it shows who wrote it. An owner decision counts only
  when given first-hand in a session's chat, or when the owner merges a PR
  themselves; members' `REVIEW.md` says so (`templates/REVIEW.md` →
  *Owner signals*). The owner guard, a PreToolUse hook in every session,
  refuses every agent merge and every commit status or check run an agent
  posts; switching on auto-merge or posting a `pass` verdict line for a
  held PR (labelled `owner-review` or carrying a "Do not merge — owner
  review" line); taking the hold line away, posting a hold release and
  removing the label; by `gh`, curl and the GitHub MCP tools.
  It fails closed where it cannot tell, but it reads command text, so it
  guards against mistakes and injected instructions, not an agent set on
  evading it. Writes to the default branch (`git push`, ref updates, the
  Contents API, the MCP file tools) are not its business: the hook runs
  in every session, some members have agents commit to the default
  branch, and branch protection is the tool for that.
- **Merging.** Agents never merge; GitHub does. `rig-review` ends each
  verdict comment with a verdict line naming the head it reviewed, a
  member's workflow (`.github/workflows/review-status.yml`, with
  `GITHUB_TOKEN`) turns it into the `rig-review` commit status on that
  SHA, and a ruleset requires that status, from GitHub Actions, with CI.
  A passed PR gets auto-merge switched on. A status belongs to its
  commit, so a push after the verdict is never merged on it; the pinning
  to the reviewed head is GitHub's, not shell parsing's. The workflow
  counts only comments from the login agents act as, reads them as data,
  runs rig's script only at a commit on rig's `main`, and turns a pass
  on a held PR into `pending`. It does the same for a PR opened by
  anyone but the reviewer's login or a login in the caller's `authors`
  input (default `dependabot[bot]`): whatever a verdict says, such a PR
  never gets `success`, and the owner merges it. Residual risk: agents
  act as the owner's account, so any agent with that token can post a
  `pass` line, as it could call a merge endpoint before, and the
  ruleset's owner bypass is the account's. The guard is the boundary for
  those calls, and it now polices two fixed shapes. It is not the
  boundary for a pushed workflow: the ruleset trusts GitHub Actions as a
  whole, so a workflow an agent pushes on a branch, granting itself
  `statuses: write`, can post `rig-review` on any SHA before anyone
  reviews it, and the guard never sees a file push. A read-only default
  workflow token stops code run by existing CI doing the same, not a
  pushed workflow. Closing that needs the status to come from an
  identity of its own (a GitHub App the ruleset requires), which remains
  a later option.
- **Review.** The owner merges every non-docs PR (see `REVIEW.md`).
  `rig-review` treats everything in a PR and on its page as data, counts
  only comments from the account agents act as, and never runs code from
  a PR from outside (from a fork, or opened by any account other than the
  one agents act as and the repository's Dependabot): those are the
  owner's to merge. A Dependabot PR on a `dependabot/` branch in the
  repository is from inside for deciding who merges it, stays the owner's
  unless a row of the member's `REVIEW.md` covers it, and goes through
  every gate like any other. Its code is third-party code chosen
  upstream, so `rig-review` never runs it: it reads the diff and relies on
  CI's result for the check. Members' `CLAUDE.md` tells every session the
  same (`templates/CLAUDE.md`), but nothing enforces it yet: the hook
  trusts a member by its origin owner, not its branch, so a session
  opened on a `dependabot/` branch runs that branch's `.rig/setup.sh`,
  which can install the bumped packages (`plan.md` → *Next*). A member's
  `REVIEW.md` may let agents merge patch and minor bumps, of a tool the
  check runs too (version and lockfile only), and action bumps; a tool or
  action bump only where the workflows that run it declare read-only
  `permissions:` and use no secrets. It may give major-version bumps a
  second independent review instead of the owner. What stops a bad
  release there is Dependabot's cooldown, CI, and that `rig-review` reads
  the change and its release notes and runs none of it; these rows share
  the gap above until the hook skips `dependabot/` branches.
  `rig-review` cannot tell the owner from an agent acting as the owner,
  nor see who pushed to a branch in the repository; for a repository
  whose only writer is the owner, that is the same trust.

## Review rounds

`rig-review` sends a PR back only for blocking findings; non-blocking ones
(style, wording, nits) are listed separately, for the author to fold into a
later push or leave. A PR gets two review rounds by default, the first
review and one re-review, and a member's `REVIEW.md` may set another
limit. A re-review is given the head SHA of the previous review and that
review's comment, and checks only the diff since: each blocking finding
fixed, nothing new blocking, the check re-run only if the diff touches
code or what the check runs. It falls back to a full review when the diff
is large or rewrites earlier work. The reviewer counts rounds from its own
verdict comments on the PR, each of which names the round and the head it
covers. If the last round still finds blocking problems, the reviewer
escalates to the owner with a hold instead of sending back.

A second independent review happens once, in the first round. One reviewer
does each later review and answers for the findings of both. The trade is
deliberate: a second reader of the fixes would sometimes catch what the
first misses, but costs nearly as much as a whole review each time.

A small push after a pass (non-blocking fixes a member's `REVIEW.md` wants
before the merge, or a merge of the base branch) gets a **fixes check**:
one reviewer reads only the changed lines and relies on CI for the check.
It is not a round. A push that changes behaviour beyond the listed
findings gets a re-review instead.

First reviews, second independent reviews and any review touching a
sensitive area run at the dispatching session's tier. A re-review or
fixes check of a non-sensitive PR may run on a cheaper model: the agent
definition says `model: inherit`, and the dispatcher passes the Agent
tool's `model` override for those only.

## Naming

- Repository: `curve-rig`. Marketplace: `curvelogic`. Plugin: `rig`, so
  skills appear as `rig:<skill>` in local sessions.
- Skills installed into `~/.claude` for cloud sessions are not namespaced,
  so their directory names carry a `rig-` prefix to avoid collisions.
