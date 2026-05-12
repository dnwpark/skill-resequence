# /resequence internals

Mechanism details, state model, invariants. Read this before performing any operation that touches state files, snapshots, or invariants.

## Non-negotiable invariant

After every operation, `git diff <target> <working>` must be empty (with one well-defined exception for base mismatch — see Invariant 1). The whole skill is built around defending this property.

---

## State directory layout

### Path indirection — always use `git rev-parse`, never `.git` directly

The user works in multiple worktrees. In a linked worktree, `.git` is a **file** (not a directory) pointing to `<main-gitdir>/worktrees/<name>/`. A naive `ls .git/resequence/` returns nothing in a linked worktree because `.git` isn't a directory — but the state actually lives under the **common gitdir**, which is shared across all worktrees.

Always resolve paths through `git rev-parse`:

- **`git rev-parse --git-common-dir`** — the common (shared) gitdir. This is `.git/` in the main worktree, or the absolute path to `<main>/.git/` from a linked worktree. **Use this for all `/resequence` state, all refs, and all `objects/`.**
- **`git rev-parse --git-dir`** — the per-worktree gitdir. This is `.git/` in the main worktree, or `<main>/.git/worktrees/<name>/` in a linked worktree. **Use this for per-worktree git state** like `rebase-merge/`, `rebase-apply/`, `CHERRY_PICK_HEAD`, `MERGE_HEAD`, `HEAD`, `index`.

Throughout this document, `<git-common-dir>` means the output of `git rev-parse --git-common-dir` and `<git-dir>` means the output of `git rev-parse --git-dir`. Treat literal `.git/` references in tooling as a bug.

### Layout

Per-target state lives at `<git-common-dir>/resequence/<target-slug>/` where `<target-slug>` is the target branch name with `/` replaced by `__` (e.g. `feature/auth-v2` → `feature__auth-v2`). Branch names aren't reused, so the target name is a stable key. The common-dir scoping ensures parallel `/resequence` sessions in different worktrees share state correctly (and `<target-slug>` keeps them isolated per target).

Refs are similarly scoped: `refs/resequence/<target-branch>/<purpose>` — git refs are addressed by name regardless of worktree, so a fully-qualified ref name works from any worktree.

```
<git-common-dir>/resequence/<target-slug>/
├── config.json
├── state.json
├── plan.json
├── .in-progress              # sentinel; present while a mutating op is running
└── snapshots/
    └── <timestamp>-<subcommand>/
        ├── state.json
        └── plan.json

refs/resequence/<target-branch>/
├── pr-boundary
└── backup/
    └── <timestamp>-<subcommand>
```

**Worktree assumption for the working branch**: the working branch must be checked out in exactly one worktree — the one where `/resequence` is invoked. Git refuses to check out a branch that's checked out elsewhere, so any operation that switches HEAD will fail otherwise. Users who want to inspect the working branch from a separate worktree should create a dedicated worktree for it via `git worktree add` and run subsequent `/resequence` invocations from there.

---

## `config.json`

Written once at `init`, read by every subcommand.

```json
{
  "base_branch": "main",
  "target_branch": "feature-x",
  "working_branch": "resequence/feature-x",
  "line_limit": 200,
  "test_globs": ["**/test/**", "**/tests/**", "**/__tests__/**",
                 "**/*.test.*", "**/*.spec.*", "**/*_test.go", "**/test_*.py"]
}
```

`test_globs` defaults to the heuristic list above; the user edits the file directly to customize. `line_limit` defaults to 200.

---

## `state.json`

Mutable runtime state.

```json
{
  "pr_boundary_sha": null,
  "last_target_sync_sha": "<sha-of-target-when-last-synced>",
  "last_operation": {"name": "apply", "timestamp": "...", "backup_ref": "..."},
  "plan_status": "none"
}
```

### `plan_status` values

| value | meaning | set by |
|---|---|---|
| `"none"` | No plan has been drafted yet | `init` |
| `"draft"` | A plan exists but hasn't been applied | `plan`, `reorder` |
| `"applied"` | Working branch matches the plan | `apply`, `sync` |
| `"stale"` | Working branch was mutated since last apply | `split`, `combine` |

After `rewind`, `plan_status` is restored to whatever it was at the time of the rewound-to snapshot.

---

## `plan.json` — the reverse plan

Each commit on the working branch carries a stable **logical ID** embedded as a git commit trailer:

```
Resequence-Id: g1-c2
```

Logical IDs are minted by the skill on commit creation and never change for the lifetime of a session, even as the underlying commit SHA changes through rebases, splits, and combines. Git commit trailers survive `git rebase`, `git cherry-pick`, and `git commit --amend` because they're part of the commit message — so they're the natural stable handle.

### Schema

```json
{
  "version": 1,
  "groups": [
    {
      "id": "g1",
      "title": "Extract auth middleware",
      "rationale": "Pure refactor, no behavior change, isolated to auth/",
      "non_test_lines": 187,
      "commits": [
        {
          "logical_id": "g1-c2",
          "current_sha": "<sha>",
          "sha_history": ["<older-sha>"],
          "origin_commits": ["<orig-sha>"],
          "partition_filter": null,
          "message": "Move auth middleware to its own module",
          "intent_tag": "refactor:extract",
          "files_touched": ["auth/middleware.go", "main.go"],
          "non_test_lines": 87
        }
      ]
    }
  ]
}
```

### Group-level fields

- `id` — group identifier (`g1`, `g2`, …). Allocated per the Logical ID allocation scheme below. Stable for the lifetime of the session.
- `title` — short human-readable group name.
- `rationale` — one-sentence justification for why these commits form a coherent group.
- `non_test_lines` — sum of non-test line counts across all commits in the group; the value the line-limit invariant checks against.

### Commit-level fields

- `logical_id` — stable identifier (`g<group-idx>-c<commit-idx>`); matches the `Resequence-Id` trailer on the commit.
- `origin_commits` — the original SHAs that contribute to this logical commit. One SHA for pass-through or split-derived; multiple SHAs for commits formed by combining originals.
- `partition_filter` — `null` for pass-through and combine commits. For split-derived commits, specifies which subset of the origin's diff belongs here:
  ```json
  {
    "files": ["auth/middleware.go"],
    "hunks": [
      {"file": "main.go", "fingerprint": "sha256:abc123..."}
    ]
  }
  ```
  `files` lists files where the entire file-level change goes to this commit. `hunks` lists hunks within partially-split files; `fingerprint` is a stable hash of the hunk's added+removed lines (excluding context), robust to neighboring hunk changes.
- `message` — full commit message (without the trailer; trailer is appended by `apply` and the manual-edit subcommands).
- `current_sha` — the SHA the logical commit currently has on working. Updated after every operation that rewrites SHAs.
- `sha_history` — list of previous `current_sha` values, newest first. Forensic only; never depended on for correctness.
- `intent_tag` — one of the fixed namespaced vocabulary (below).
- `files_touched` — files modified by this logical commit; consulted by `resolve` and verified by the per-commit sanity check during `apply`.
- `non_test_lines` — non-test line count for this commit; sums into group's `non_test_lines`.

### Skill-owned vs user-editable fields

The user may hand-edit `plan.json` between operations to refine LLM choices. To avoid stomping on those edits:

- **Skill-owned** (rewritten freely): `version`, `logical_id` (only minted/retired, never edited in place), `current_sha`, `sha_history`, `files_touched`, `non_test_lines`, `origin_commits`, `partition_filter`.
- **User-editable** (preserved across operations when the logical_id survives): `title`, `rationale`, `intent_tag`, `message`. The skill sets these from LLM output on first creation and reads them as authoritative thereafter — it will not regenerate them for an already-tagged logical commit unless the user explicitly re-runs `plan` on that prefix.

---

## Logical ID allocation scheme

- Format: `g<group-index>-c<commit-index>`. Both indexes are monotonically increasing positive integers within their respective scope. Group indexes are unique within the plan; commit indexes are unique within their group.
- **Initial assignment** (during `plan`): groups numbered `g1`, `g2`, … in plan order; commits within each group `c1`, `c2`, … in group-internal order.
- **Split**: the source commit's logical_id is retired (the ID is "spent" and never reused). Each partition piece gets a fresh ID using the next available `c<N+1>` numbers in the same group (so a split of `g1-c2` into three pieces yields `g1-c<max+1>`, `g1-c<max+2>`, `g1-c<max+3>` where `max` is the highest commit index currently in `g1`).
- **Combine**: the resulting commit reuses the lowest source logical_id (so combining `g1-c2` and `g1-c4` yields `g1-c2`). The other source IDs are retired.
- **Sync** (new commit appended to an existing group): assigned `c<max+1>` in that group.
- **Sync** (new commit creates a new group): assigned `g<max+1>-c1`.
- **Plan re-run with mixed state** (workflow 2): untagged commits in the PR-prefix get `c<max+1>` in their target group (LLM-judged group, typically the last of the prefix); untagged commits post-boundary follow normal initial assignment for whatever new grouping is proposed.
- Logical IDs are **never renumbered**. Once retired, an ID is never reissued; gaps in the numbering are normal and expected.

---

## Intent tag vocabulary

Fixed set so tags are mechanically usable in `resolve`:

- `refactor:extract`, `refactor:move`, `refactor:rename`, `refactor:inline`
- `feature:new`, `feature:extend`
- `fix:bug`, `fix:edge-case`
- `interface:change` — production-code interface change that forces co-located test updates.
- `test:new` — newly-added test (separate per splitting rule 3).
- `chore:deps`, `chore:cleanup`

The grouping subagent is instructed to pick from this set; if nothing fits, it may propose a new tag in the same `namespace:specific` shape and surface it for user confirmation.

---

## SHA update protocol

The skill walks the working branch, matches commits to plan entries by the `Resequence-Id` trailer, sets `current_sha` to the new SHA, and prepends the previous SHA to `sha_history`.

Runs:
- At the **start** of every subcommand (including read-only `status` and `verify`) — refreshes the in-memory view of the plan so the user sees current SHAs even after manual rebases between sessions.
- At the **end** of every SHA-rewriting subcommand (`apply`, `split`, `combine`, `sync`, `reorder`) — records the SHAs the operation produced. Skipped for `plan` (writes only `plan.json`, doesn't touch commits) and `mark-pr` (only moves a ref, doesn't rewrite commits).

`sha_history` is forensic only and never depended on for correctness. The trailer-keyed match is what holds the plan and working branch together.

---

## Snapshot triggers vs sentinel triggers

Two distinct sets of subcommands.

- **Snapshot triggers** — subcommands that change `state.json`, `plan.json`, the `pr-boundary` ref, or the working ref. These take a paired snapshot before mutating: `plan`, `apply`, `sync`, `split`, `combine`, `reorder`, **`mark-pr`**. (`plan` is included even though it only writes `plan.json`; this makes `rewind plan` available for undoing a draft. `mark-pr` is included because it changes both `state.json.pr_boundary_sha` and the `pr-boundary` ref; `rewind mark-pr` restores both, which is cleaner than asking the user to remember the previous SHA.)
- **Sentinel triggers** — subcommands that can wedge mid-flight (because they run git operations like cherry-pick/rebase). These write the `.in-progress` sentinel at start and remove it on success: `apply`, `sync`, `split`, `combine`, `reorder`. `plan` and `mark-pr` are **not** sentinel triggers — they only write JSON / move a ref and can't wedge.

### Backup refs and snapshots

Before every snapshot-trigger subcommand, the skill takes a paired snapshot:

1. **Backup ref**: `refs/resequence/<target-branch>/backup/<timestamp>-<subcommand>` pointing at the current working-branch tip.
2. **State-file snapshot**: `<git-common-dir>/resequence/<target-slug>/snapshots/<timestamp>-<subcommand>/{state.json,plan.json}` — a copy of the state files as they exist at the moment of the snapshot.

The pair is what makes mutations re-windable: a `git reset --hard <backup-ref>` alone would leave `plan.json` out of sync with the working branch (since `plan.json` mutates outside the ref system). `rewind` restores both as a unit — reading the snapshot directory, copying the state files back, and updating the working branch ref.

The init-time baseline pair is named `<timestamp>-init` and serves as the earliest snapshot — `rewind init` walks all the way back to it. Neither refs nor snapshots are garbage-collected by the skill; the user can prune manually, and `cleanup` deletes them when the session ends.

### In-progress lock

While the sentinel exists, all other mutating subcommands refuse — directing the user to `abort` or finish the operation manually. Read-only subcommands (`status`, `verify`) and `cleanup` ignore the sentinel. `abort` requires it (along with or instead of a git-level wedge). `rewind` refuses if a git-level wedge is detected — the user must `abort` first to clean the wedge — but is otherwise allowed and will remove the sentinel as part of restoring from snapshot.

### PR boundary ref

`refs/resequence/<target-branch>/pr-boundary` points at the tip of the last commit known to have been submitted to a PR. Advances only via explicit `mark-pr` (never auto-advances); the discrepancy check in `mark-pr` catches drift between this ref and `state.json.pr_boundary_sha`.

---

## Invariants (enforced by every mutating subcommand)

### 1. Identity

`git diff <target> <working>` is empty before exit. If not, internally `rewind` to the pre-operation snapshot and hard-fail.

**Base-mismatch handling**: if target and working don't share their merge-base with `base_branch` (e.g. the user manually rebased working onto a fresh main), the identity check is meaningless as-is — the tree difference will reflect the base advancement, not resequencing errors. Before running the check in that situation, the skill rebases working onto target's current base, runs the check there, then restores working to its previous tip. If the user wants to move the resequencing onto a new main, they should explicitly rebase target onto the new main first (so target and working share a base again), then proceed.

### 2. PR boundary frozen

No commit at or before `refs/resequence/<target-branch>/pr-boundary` is rewritten, reordered, or removed.

### 3. Line limit

No resulting commit exceeds `line_limit` non-test lines. If a single coherent change is over the limit, hard-fail with the offending commit and ask the user. No soft-target fallback.

### 4. Plan consistency

Every commit on working between base and tip carries a `Resequence-Id` trailer that resolves to a plan entry. Every plan entry's `current_sha` resolves to a real commit on working.

---

## Splitting rules

Applied by `plan`, `split`, and `sync`. Re-checked mechanically before any split is committed; a proposed split that violates a rule is surfaced to the user before proceeding.

1. **Atomicity — split proactively along semantic boundaries, even under the line limit.** Each commit should do one logical thing: one feature, one fix, one refactor, one renaming. Even if a 50-line commit fits comfortably under the line limit, split it when it bundles unrelated concerns (e.g. a bug fix in `auth/` plus a refactor in `util/`). Atomic commits give the grouper maximum flexibility to reorder them into different PRs across the stack. The line limit is the *ceiling*, not the *target* — when in doubt, split smaller.

   Detection: a commit is "splittable" if it satisfies any of: (a) touches files in two or more clearly distinct subsystems (different top-level directories, different packages), (b) mixes hunk types (motion + behavior change, feature + fix, refactor + new functionality), (c) contains hunks whose commit messages would be different one-sentence summaries. A commit is "atomic" when its hunks share a single noun-verb summary.

2. **Pure code motion stays separate.** Hunks that move or rename code (functions, files, symbols) without semantic change get their own commit. Reviewers can verify "this is a no-op move" at a glance. Detection: hunks where the same lines appear deleted in one location and added in another (with allowance for trivial whitespace/indent changes); `git log -M -C` and `git diff -M -C` rename detection on a per-hunk basis.

3. **New tests stay separate from new code.** A commit that adds a new test file (or a new test case inside an existing file) gets its own commit, separate from the production-code change it covers. Natural order: production-code commit first, then test commit — but reviewers should be able to check the test commit independently.

4. **Test changes driven by interface changes stay co-located.** Exception to rule 3: if an interface change (renamed function, changed signature, removed method) *forces* test-file changes — call-site updates, mock updates, snapshot updates — those test changes belong in the same commit as the interface change. Detection: test-file changes are call-site updates whose new form mirrors the new interface in the production-code change.

5. **Line-count rule applies to non-test changes only.** Tests don't count against the line limit. A refactor that touches 200 lines of production code plus 800 lines of mock/snapshot updates still fits in one PR. Test-file detection uses `test_globs` from `config.json`.

---

## Implementation notes per subcommand

### `plan` and `reorder` — hierarchical Agent delegation

Keeps main-context size bounded regardless of how many commits are on working:

1. A **grouper** subagent runs with *high-level* context only: each commit's subject, files touched, non-test line count, and a one-paragraph summary (computed cheaply by main context from `git show --stat`). It proposes the groups: which logical commits go where, group titles, rationales. **It also annotates each commit as `atomic` or `splittable`** per the atomicity criteria in splitting rule 1. Even 50+ commits fit comfortably in this view.
2. For each commit the grouper marked `splittable` — or any commit whose non-test line count exceeds the limit (which is splittable by definition) — a **splitter** subagent is launched per-commit, with only that commit's full diff. It returns a proposed partition into smaller commits, applying the splitting rules with atomicity as the primary criterion. Splitter subagents run in parallel where possible. The splitter targets *atomic* outputs, not just under-limit outputs — when in doubt, it splits smaller.
3. Main context assembles the grouper output + splitter outputs into `plan.json` and prints for review. The full diffs of all commits are never loaded into a single context.

`reorder` runs the same hierarchical flow but only for commits **after the pr-boundary**.

### `apply` — per-commit mechanism

For each logical commit in the plan, in order:

1. **Pass-through** (one origin, no `partition_filter`): `git cherry-pick <origin-sha>` (without `-n` — preserves author and author-date automatically; updates committer to current user), then `git commit --amend -m '<message-with-trailer>' --no-edit-author` to append the `Resequence-Id` trailer to the message while preserving author info.
2. **Combine** (multiple origins): `git cherry-pick -n <origin-1>; git cherry-pick -n <origin-2>; ...` to stage the merged diff, then `git commit -m '<merged-message-with-trailer>' --author="$(git log -1 --format='%an <%ae>' <origin-1>)" --date="$(git log -1 --format='%aI' <origin-1>)"`. Author and author-date come from the **first** origin; committer is the current user.
3. **Split-derived** (origin shared with sibling commits, each with its own `partition_filter`): `git cherry-pick -n <origin-sha>` once to stage the full origin diff (3-way merge handles any conflicts with the in-progress working tree). Then `git restore --staged .` to unstage everything while keeping the cherry-pick's worktree changes. For each sibling in plan order, selectively stage the portion belonging to it (file-level via `git add <files>`; hunk-level via `git apply --cached <patch-with-matching-fingerprints>` built from the unstaged diff) and `git commit -m '<message-with-trailer>' --author="$(git log -1 --format='%an <%ae>' <origin-sha>)" --date="$(git log -1 --format='%aI' <origin-sha>)"`. After the last sibling, the staging area and worktree should be clean.

**Author/date policy**: author and author-date are always preserved from the origin commit (the first origin for combines). Committer becomes the current user — that's correct, since the current user is the one rewriting history. Never use bare `git commit` without `--author`/`--amend --no-edit-author` after `cherry-pick -n`, since that silently rewrites the author to the current user.

Per-commit sanity check: staged tree matches `files_touched`, no merge markers in working tree. Identity check runs once at the **end** of `apply`, never per-commit (the working branch only reaches the target's tree at the final commit).

On cherry-pick conflict: leave the sentinel in place and stop. User runs `abort` to unwedge.

### `split` and `combine` — scripted `git rebase -i`

Drive `git rebase -i` non-interactively: write the desired todo list to a temp file, set `GIT_SEQUENCE_EDITOR='cp <todo-file>'`, and let rebase execute it. No TTY dependency. No `--autosquash` — it only fires on `squash!`/`fixup!` message prefixes and doesn't apply here.

`split`: mark the target commit `edit`. On stop, `git reset HEAD~` and stage hunks selectively via `git add` + `git commit` for each partition piece. Hard-fail if any resulting commit exceeds the line ceiling on non-test lines.

`combine`: write a todo with `pick` for the first source and `squash`/`fixup` for the rest. Warns on splitting-rule violations (any of the five rules) but proceeds — manual override is trusted.

### `sync` — classify and place

Walk `git log <last_target_sync_sha>..<target>` to enumerate new commits. For each, a subagent classifies:

- **PR-bound**: belongs in the open PR (addresses review comments or fits the PR scope). Cherry-pick onto working immediately after the current `pr-boundary` ref.
- **Group-matched**: fits an existing group later in the plan. Cherry-pick to the end of that group.
- **New-group**: doesn't fit any group. Cherry-pick at the tail; create a new group.

Each new commit gets a fresh `Resequence-Id` trailer. Update `last_target_sync_sha` in `state.json`. The `pr-boundary` ref does **not** auto-advance; the user runs `mark-pr` after pushing the fast-forward.

### `resolve` — file-granularity conflict explanation

Reads `plan.json`. For each conflicted file, looks up the group(s) that touched it (via `files_touched`) and surfaces their `intent_tag` and `rationale`.

Example output:
> This conflict is in `auth/middleware.go`. Working-side change is in group g3 (DB migration) with intent `refactor:extract`. Incoming side originates from group g1 (auth refactor). Keep working version? [y/n]

Does not call `git rebase --continue` itself — the user runs the rebase and re-invokes `resolve` as needed.

Refuses unless mid-rebase (detected by `<git-dir>/rebase-merge/` or `<git-dir>/rebase-apply/`).

### `combine` rule-violation warnings

Apply to all five splitting rules. Before squashing, scan the combined hunks against each rule and emit a warning naming the violated rule(s):

> This combine bundles a pure-motion hunk in `auth/middleware.go` with a behavior change in `auth/handler.go`, which violates splitting rule 2 (and rule 1's atomicity — these are distinct logical changes).

Multiple violations are listed. Skill proceeds in all cases — manual override is trusted.

### `mark-pr` — argument resolution and discrepancy check

`<commit>` accepts three forms:
- **SHA** (40-char hex or any unambiguous prefix) — used directly.
- **Logical commit ID** (`g<N>-c<M>`) — resolves to the `current_sha` of that plan entry.
- **Bare group ID** (`g<N>`) — resolves to the `current_sha` of the *last* commit in that group's `commits[]` (tip-of-group). This is the common case for "I just pushed group g1 as a PR; freeze it."

Before setting `refs/resequence/<target-branch>/pr-boundary` at the resolved SHA, compare the current value of the ref to what `state.json.pr_boundary_sha` recorded last. If they disagree (someone moved the ref manually, or a previous `sync` placed PR-bound commits without yet advancing the boundary), surface the discrepancy and ask the user how to proceed.

Since `mark-pr` is a snapshot trigger (see Snapshot triggers vs sentinel triggers), `rewind mark-pr` restores both the previous `state.json.pr_boundary_sha` value and the ref's previous tip.

### `cleanup` — what's deleted

- The state directory `<git-common-dir>/resequence/<target-slug>/` (including any `.archived-*` siblings and the `snapshots/` subdirectory).
- Every ref under `refs/resequence/<target-branch>/` (pr-boundary and all backup refs).
- The working branch ref itself (unless `--keep-working`).

Target branch is **never** touched.

Preconditions:
- Working branch must not be checked out in any active worktree. Check via `git worktree list --porcelain`; refuse with the path of the offending worktree if it is.
- Interactive confirmation: print the deletion plan (state dir, ref names with SHAs, working branch tip SHA) and wait for explicit `y`. `--yes` skips for scripted use.

Flags:
- `--target <branch>` — operate on a different target than current HEAD.
- `--keep-working` — preserve the working branch ref; delete only state + other refs.
- `--dry-run` — print the plan, exit without deleting.

### `abort` — unwedge

**Detection**:
- Git-level in-progress state: `<git-dir>/rebase-merge/`, `<git-dir>/rebase-apply/`, `<git-dir>/CHERRY_PICK_HEAD`, or `<git-dir>/MERGE_HEAD`.
- `/resequence` in-progress sentinel at `<git-common-dir>/resequence/<target-slug>/.in-progress`.

**Action**:
1. If a git-level state is present, run the matching `git ... --abort` (`rebase`, `cherry-pick`, `merge`).
2. If the sentinel is present, restore the working branch ref and state files from the snapshot named in the sentinel. Remove the sentinel.
3. Print a one-line summary of what was unwedged.

Refuses if neither type of in-progress state is detected.

### `rewind` — selective undo of completed operations

Restores both the working branch ref AND the state files from a snapshot. Without an argument, rewinds the most recent. With an argument, accepts a timestamp or snapshot-trigger subcommand name (`plan`/`apply`/`split`/`combine`/`sync`/`reorder`/`mark-pr`/`init`).

Preconditions: at least one snapshot must exist. Refuses if a git-level wedge is present — run `abort` first.

After `rewind`, `plan_status` reflects the snapshot's value. If `rewind` removes a sentinel, it does so as part of the restore.

---

## Standard operation envelope (every mutating subcommand)

1. **SHA update protocol (start)** — refresh `current_sha` from working.
2. **Precondition gates** — check `plan_status`, in-progress sentinel, identity invariant.
3. **Paired snapshot** — backup ref + state-file copy. The snapshot captures the **pre-operation** state files (whatever `state.json` and `plan.json` currently contain). For `plan` specifically, this means `plan.json` is snapshotted *as it is now* — which may be empty (post-init), a previous draft, or applied. The snapshot is always taken **before** the operation writes anything; step 3 strictly precedes step 5.
4. **Write sentinel** (sentinel triggers only).
5. **Run the operation**.
6. **Identity check** (with base-mismatch handling). Skipped for `plan` and `mark-pr` (they don't touch the working ref's tree).
7. **SHA update protocol (end)** — record SHAs the operation produced. Skipped for `plan` (it doesn't rewrite any SHAs) and `mark-pr` (it doesn't change any commit content).
8. **Remove sentinel** (sentinel triggers only).

On failure during 5–7: internally `rewind` to step 3's snapshot, hard-fail with a diff summary, leave the sentinel for `abort` if the failure was a cherry-pick conflict.
