# /resequence workflows

End-to-end walkthroughs for the four flows the skill is designed to support. Each workflow includes the subcommand sequence, expected output cues, and recovery hints for common pitfalls.

---

## Workflow 1: Initial split

Turning a long feature branch into a stack of PR-sized groups.

### Sequence

```bash
git checkout feature-x                         # user is on target
/resequence init                                # creates working = resequence/feature-x, HEAD switches to it
/resequence plan                                # hierarchical agent delegation; draft printed for review
# user reviews the draft, edits plan.json by hand if needed (only [user-editable fields](INTERNALS.md#skill-owned-vs-user-editable-fields)), or re-runs plan
/resequence apply                               # rewrites working as grouped commits with trailers
git push origin <working>:pr/feature-x-part-1   # user creates PR branch at first group tip
/resequence mark-pr <first-group-tip>           # freezes the prefix
```

### What to expect from each step

- **`init`** — refuses if HEAD is detached, target == base, uncommitted changes, or target has 0 commits ahead of base. On success, switches HEAD to `resequence/feature-x` (or whatever was passed via `--working`). State directory is at `<git-common-dir>/resequence/feature-x/` (resolve via `git rev-parse --git-common-dir`; in a linked worktree this is an absolute path to the main repo's `.git/`, not the worktree's own `.git` file).
- **`plan`** — prints a draft of the proposed groups. Each group lists its title, rationale, non-test line count, member logical commits, intent tags. `plan_status` is `"draft"` after.
- **`apply`** — rewrites working from scratch. Prints per-commit progress. Identity check runs at the very end; if it fails, working is restored from the pre-apply snapshot via internal `rewind`. `plan_status` is `"applied"` after.
- **`mark-pr <commit-or-group>`** — accepts a SHA, a logical commit ID (`g1-c3`), or a bare group ID (`g1` → tip of group g1). Sets the pr-boundary ref and records it in `state.json`. From here on, no subcommand will reorder commits at or before this ref.

### Recovery hints

- Plan looks wrong? Just re-run `plan`. It re-drafts and overwrites the previous draft.
- Apply produces unwanted commits? `rewind` returns to the pre-apply snapshot.
- Apply hits a cherry-pick conflict? `abort` cleans both the git-level wedge and the sentinel, returns to the pre-apply snapshot.
- Line-limit hard-fail on a single oversize commit (see [Line limit invariant](INTERNALS.md#3-line-limit))? Manually `split` the offending source commit on target first, or hand-edit `plan.json` to use [`partition_filter`](INTERNALS.md#commit-level-fields) to break it up.

---

## Workflow 2: PR sync

Bringing changes made on the PR branch (e.g. addressing review comments) back into working, without losing plan consistency.

### Sequence

```bash
# user pushes new commits to PR branch (manually or with Claude's help)
# PR branch tip has moved forward beyond the current pr-boundary
git rebase <new-pr-tip>                         # user rebases working onto the new PR tip
/resequence resolve                             # invoked per conflict; surfaces intent tags by file
git rebase --continue                           # user continues after each resolution
/resequence plan                                # refresh plan: assigns logical IDs to the newly-incorporated
                                                # PR commits (PR prefix preserved; post-boundary re-grouped freely)
/resequence apply                               # rewrites working so every commit has a trailer
                                                # and plan consistency is restored
/resequence mark-pr <new-pr-tip>                # advance boundary now that working actually contains it
```

### Why this shape

Commits added directly to the PR branch don't have `Resequence-Id` trailers. After the rebase, those commits land on working without trailers — plan consistency would fail. The `plan` step ingests them: PR-prefix commits keep their order (PR boundary invariant) and get fresh logical IDs assigned to the previously-untagged ones; post-boundary commits get re-grouped freely. Then `apply` rewrites working so every commit has a trailer and the plan matches.

The `mark-pr` step is **last** because the new PR commits need to be on working before the boundary advances (otherwise the boundary ref points at a SHA not on working — a transient inconsistency).

### Recovery hints

- Rebase wedges? `/resequence abort` cleans `<git-dir>/rebase-merge/` and restores from the sentinel snapshot. Then retry the rebase or fix the conflict manually.
- Rebase finished but `plan` says working still has untagged commits? That's expected before `plan` + `apply`. Run them.
- `mark-pr` reports a discrepancy between the ref and `state.json.pr_boundary_sha`? Someone moved the ref manually since the last `mark-pr`. Reconcile by accepting the new SHA or rolling back via `rewind`.

---

## Workflow 3: Target sync

Bringing new commits on the target branch (work done outside the resequence flow) into working — for example, fixes the user pushed directly to target between resequence sessions.

### Sequence

```bash
# target has gained N new commits since /resequence init (or last sync)
/resequence sync                                # subagent classifies each new commit:
                                                #   PR-bound: lands just after pr-boundary
                                                #   group-matched: lands at the end of its target group
                                                #   new-group: lands at the tail
# if PR-bound commits were placed, user fast-forwards the PR branch:
git checkout <pr-branch> && git merge --ff-only <new-pr-bound-tip>
git push
/resequence mark-pr <new-pr-bound-tip>          # advance boundary after the push
```

### What `sync` does

For each new commit `git log <last_target_sync_sha>..<target>` reports, a subagent classifies it (PR-bound / group-matched / new-group). The skill cherry-picks each to the right position on working, adding a fresh `Resequence-Id` trailer, then updates `last_target_sync_sha` in `state.json`.

The `pr-boundary` ref does **not** auto-advance — the user runs `mark-pr` after pushing the fast-forward. The discrepancy check in `mark-pr` catches it if the user forgets.

### Recovery hints

- Sync hits a cherry-pick conflict? `abort` unwinds the wedge and restores from the pre-sync snapshot.
- Want to undo a completed sync (changed your mind)? `rewind sync` walks back to before it.
- A PR-bound commit got misclassified as group-matched (or vice versa)? `rewind`, edit the classification (the subagent honors hints in `plan.json` if you pre-populate intent), and re-`sync`.

---

## Workflow 4: Rebase onto main (after the open PR merges)

What to do after the open PR merges to main and the user pulls. In a worktree-heavy setup, each `git checkout` below happens in its own worktree (you can't check out a branch that's already checked out elsewhere); replace `git checkout X` with `cd <worktree-for-X>` as appropriate.

### Sequence

```bash
git checkout main && git pull
git checkout <pr-branch> && git rebase main     # rebase PR branch onto new main
git checkout target && git rebase main          # rebase TARGET onto new main first
                                                # (required so target and working share a base — see Identity invariant)
git checkout working && git rebase <pr-branch>  # rebase working onto the freshly-rebased PR branch
/resequence resolve                             # invoked per conflict; intent tags by file
git rebase --continue                           # user continues after each resolution
/resequence verify                              # confirms identity and plan consistency
```

### Why "rebase target first"

The [Identity invariant](INTERNALS.md#1-identity) requires target and working to share a base. If you rebase working onto a new main without also rebasing target, `git diff target working` will show new-main's changes as a difference — not a real resequencing error, but the identity check can't tell the difference. The base-mismatch clause of the invariant handles this transiently (rebases working onto target's base for the check, then restores), but it's expensive on every operation. Rebasing target first is the clean fix.

### What `resolve` does during conflicts

For each conflicted file, surfaces the group(s) that touched it (via `files_touched`) and their `intent_tag` and `rationale`. File-granularity, not hunk-granularity. User decides which side wins and runs `git rebase --continue` themselves.

### Recovery hints

- Rebase wedges and you want out? `/resequence abort` runs `git rebase --abort` and restores from the sentinel snapshot if one was written.
- After rebase completes, `verify` reports identity-check failure (see [Identity invariant](INTERNALS.md#1-identity))? Likely a real conflict in resolution. Check `git diff target working` and either fix manually or `rewind` to the pre-rebase snapshot and retry.
- `verify` reports base mismatch? You skipped the "rebase target onto new main" step. Either do it now (then re-run `verify`) or accept the [base-mismatch transient handling](INTERNALS.md#1-identity) on every subsequent operation.

---

## When things go wrong: the three-tier escalation

The skill provides three escalation levels for getting unstuck. Use the right one for the situation.

### `rewind` — undo a completed operation

Selective and repeatable. Restores working ref and state files from a snapshot taken before the operation. Use when:
- A `plan`/`apply`/`sync`/`split`/`combine`/`reorder` produced an unwanted result.
- You want to walk back through history a step at a time.

Refuses if a git-level wedge is present — run `abort` first.

### `abort` — unwedge a mid-flight operation

Scoped to the current wedge, not the session. Use when:
- An `apply` hit a cherry-pick conflict and stopped mid-construction.
- A `sync` failed partway through.
- A manual `git rebase` you started got tangled and you want out.

Refuses if nothing is in-progress (run `rewind` or `cleanup` instead).

### `cleanup` — finalize or abandon the session

Irreversible. Deletes state directory, refs, and the working branch. Use when:
- The resequenced PRs have all merged and the working branch is obsolete.
- You're permanently abandoning this resequence.

Requires the working branch to not be checked out in any worktree. Interactive confirmation unless `--yes`.

### Quick reference

| symptom | first try |
|---|---|
| "I don't like the last operation's result" | `rewind` |
| "Git says there's a rebase/cherry-pick/merge in progress" | `abort` |
| "I want to throw this session away and start over" | `cleanup`, then `init` |
| "Plan says working has untagged commits" ([Plan consistency](INTERNALS.md#4-plan-consistency)) | `plan` → `apply` |
| "Identity check failed" ([Identity invariant](INTERNALS.md#1-identity)) | `rewind`; if persistent, investigate `git diff target working` |
| "PR-boundary ref doesn't match state.json" | `mark-pr` to reconcile |
