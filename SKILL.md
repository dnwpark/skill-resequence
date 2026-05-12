---
name: resequence
description: Resequence commits on a feature branch into PR-sized, conceptually grouped commits, with bookkeeping that guarantees the resequenced history is code-identical to the original. Use when the user invokes /resequence.
argument-hint: <subcommand> [args...]
---

The user wants to break a long feature branch into small, conceptually-grouped, ≤200-non-test-line PRs without losing the guarantee that the resequenced history is code-identical to the original target. All operations are local — never call `gh`, never push, never reach the network.

Read `INTERNALS.md` (in this skill directory) before any operation that touches state files, snapshots, or invariants. Read `WORKFLOWS.md` for end-to-end walkthroughs.

## Branches

- **target** — original feature branch; never modified by the skill.
- **base** — main / master / trunk; auto-detected at init.
- **working** — `resequence/<target-name>` by default; where resequencing happens.
- **PR branch** — user-managed branch tracking what's been submitted for review.

## Subcommands

Parse `$ARGUMENTS` as `<subcommand> [args...]`. With no subcommand, run the default behavior (bottom of this file).

**Lifecycle:** `init`, `rewind`, `abort`, `cleanup`, `status`, `verify`.
**Planning:** `plan`, `apply`.
**Manual edits:** `split`, `combine`, `reorder`.
**PR-aware:** `mark-pr`, `sync`, `resolve`.

Brief reference. Each blurb states what the subcommand does and what state it leaves; links point to `INTERNALS.md` for mechanism details (cherry-pick patterns, rebase scripting, classification rules, etc.).

- `init [--base <branch>] [--working <name>]` — Use current HEAD as target. Refuse if HEAD is detached, target == base, uncommitted changes present, or target has zero commits ahead of base. Create the working branch, initialize state, snapshot baseline, switch HEAD to working. See [State directory layout](INTERNALS.md#state-directory-layout) for the path-indirection rules (`<git-common-dir>` vs `.git`).
- `rewind [<snapshot-id>]` — Undo the most recent state-changing operation. Restores both working ref and state files from a snapshot. Refuses if a git-level wedge is present (run `abort` first). See [rewind](INTERNALS.md#rewind--selective-undo-of-completed-operations) for argument forms.
- `abort` — Unwedge a mid-flight operation (git rebase/cherry-pick/merge wedge, or `/resequence` sentinel). Refuses if nothing is in-progress (use `rewind` or `cleanup` instead). See [abort](INTERNALS.md#abort--unwedge) for detection and unwedge sequence.
- `cleanup [--target <branch>] [--keep-working] [--dry-run] [--yes]` — Irreversibly delete state dir, all refs under `refs/resequence/<target-branch>/`, and the working branch ref. Refuses if working is checked out in any worktree. Interactive confirmation unless `--yes`. See [cleanup](INTERNALS.md#cleanup--whats-deleted) for what's deleted and flag semantics.
- `status` — Print target / working / base / pr-boundary / groups / identity-check / last operation. Read-only.
- `verify` — Identity check + plan consistency check. Untagged commits on working fail consistency. Read-only.
- `plan` — Analyze working vs base, propose groupings. Safe to re-run on a mixed state (some tagged, some untagged commits). Writes `plan.json`, sets `plan_status="draft"`. Does not mutate history. See [plan and reorder](INTERNALS.md#plan-and-reorder--hierarchical-agent-delegation) for the grouper/splitter subagent model.
- `apply` — Build working from scratch to match the plan, embedding `Resequence-Id` trailers. Identity check at end; on failure, internally `rewind`. On cherry-pick conflict, leave sentinel for `abort`. Sets `plan_status="applied"`. See [apply mechanism](INTERNALS.md#apply--per-commit-mechanism) for per-case (pass-through/combine/split-derived) details and author/date handling.
- `split <commit>` — Break one commit into smaller commits. Accepts SHA or logical ID. Hard-fail if any resulting commit exceeds the line ceiling on non-test lines. Sets `plan_status="stale"`. See [split and combine](INTERNALS.md#split-and-combine--scripted-git-rebase--i) for the non-interactive rebase mechanism.
- `combine <commit> [...]` — Squash specified commits. Accepts SHAs or logical IDs. Warns on splitting-rule violations but proceeds. Resulting commit reuses lowest source logical_id. Sets `plan_status="stale"`. See [split and combine](INTERNALS.md#split-and-combine--scripted-git-rebase--i) and [combine rule-violation warnings](INTERNALS.md#combine-rule-violation-warnings).
- `reorder` — Re-group commits **after the pr-boundary only**. Two-phase like `plan` + `apply`.
- `mark-pr <commit-or-group>` — Set the pr-boundary ref. Accepts a SHA, a logical ID (`g1-c3`), or a bare group ID (`g1` → tip of group g1). Compares ref to `state.json.pr_boundary_sha`; on disagreement, surface and ask. See [mark-pr](INTERNALS.md#mark-pr--argument-resolution-and-discrepancy-check) for the discrepancy check.
- `sync` — Pull new commits from target into working. Subagent classifies each as PR-bound / group-matched / new-group; PR-bound commits land after the pr-boundary ref so the user can `git merge --ff-only` the PR branch. See [sync](INTERNALS.md#sync--classify-and-place) for placement rules.
- `resolve` — During a rebase conflict, surface the conflicted file's group, `intent_tag`, and `rationale`. File granularity, not hunk granularity. User runs `git rebase --continue` themselves. See [resolve](INTERNALS.md#resolve--file-granularity-conflict-explanation) for output format.

## Precondition gates

- `plan` — any state.
- `apply` — `draft` or `stale`.
- `reorder` — `applied`.
- `mark-pr`, `split`, `combine`, `sync` — `applied`.
- `resolve` — any state (refuses outside an active rebase).
- `rewind` — at least one snapshot exists.
- `abort` — in-progress operation present.
- `status`, `verify`, `cleanup` — any state.

While the `.in-progress` sentinel exists, every mutating subcommand refuses. Read-only ones (`status`, `verify`) and `cleanup` ignore it. `abort` requires it (or a git-level wedge).

## Default behavior — bare `/resequence` (no subcommand)

**Always read-only.** Run the `status` logic, then append:

1. Any **warnings** (priority order):
   - **In-progress operation** — sentinel or git-level wedge present. Recommend `/resequence abort`. This warning suppresses the suggested-next-step.
   - **Base mismatch** — target and working diverged from different bases. Recommend rebasing target onto the new base.
   - **PR-boundary ref drift** — ref's SHA differs from `state.json.pr_boundary_sha`. Recommend `/resequence mark-pr` to reconcile.
   - **Identity check failure** — `git diff target working` non-empty (bases match, nothing in-progress). Recommend `/resequence rewind`.
   - **Untagged commits on working** — plan consistency would fail. Recommend `/resequence plan` then `/resequence apply`.

2. The **suggested next step**, computed from current state:

| state | suggestion |
|---|---|
| no state directory for current target | `/resequence init` |
| `plan_status="none"` | `/resequence plan` |
| `plan_status="draft"` | `/resequence apply` (or re-run `plan`) |
| `plan_status="applied"`, no pr-boundary | `/resequence mark-pr <commit-or-group>` |
| `plan_status="applied"`, pr-boundary set, target advanced since last sync | `/resequence sync` |
| `plan_status="applied"`, working has untagged commits | `/resequence plan` → `/resequence apply` |
| `plan_status="stale"` | `/resequence plan` → `/resequence apply` |

## Implicit invocation — natural-language intent without an explicit `/resequence`

When the user describes the intent rather than typing the command, map to a chain and run it. Announce the chain before starting; report what happened after. Since `rewind` makes everything reversible, the chain may include `apply`, `sync`, `split`, `combine`, `reorder`.

| intent | chain |
|---|---|
| "split this branch into PRs" / "stack this" / "break this up" | `init` → `plan` → (print plan) → `apply` |
| "what's the state?" / "where are we?" | `status` |
| "the PR was merged" / "rebase onto main" | Walk [workflow 4](WORKFLOWS.md#workflow-4-rebase-onto-main-after-the-open-pr-merges) step by step (do not auto-execute manual rebases) |
| "address review comments and re-stack" / "the PR has new commits" | [Workflow 2](WORKFLOWS.md#workflow-2-pr-sync): prompt for rebase, then `plan` → `apply` → `mark-pr` |
| "incorporate latest target changes" / "pull in new commits from target" | `sync` |
| "split this commit" / "this commit is too big" (with a ref) | `split <commit>` |
| "combine these commits" (with refs) | `combine <commits...>` |
| "this resequence is done, clean up" | `cleanup` (interactive confirmation always) |
| ambiguous | bare `/resequence` output + ask which path |

**Carve-outs** — never run silently, even on a clean intent match:

- `init` — creates a new branch and switches HEAD. Print "about to run `init` on `<target>`" and proceed only if the user doesn't interrupt.
- `cleanup` — irreversible deletion. Always wait for explicit `y`; `--yes` flag is for typed invocations only.

For everything else: if invariants fail mid-chain, stop, surface the failure, and let the user `rewind` or fix the plan. `mark-pr`'s built-in discrepancy check handles the only dangerous case for that subcommand.

## When invoking subcommands

Each subcommand's blurb above links to its INTERNALS.md mechanism section. In addition, read these cross-cutting INTERNALS.md sections — they apply to every mutating subcommand and the brief reference doesn't repeat them:

- [SHA update protocol](INTERNALS.md#sha-update-protocol) — start- and end-of-operation refreshes of `current_sha`.
- [Snapshot triggers vs sentinel triggers](INTERNALS.md#snapshot-triggers-vs-sentinel-triggers) — which subcommands take a snapshot, which write the in-progress sentinel.
- [Identity invariant](INTERNALS.md#1-identity) — the empty-diff guarantee and its base-mismatch handling.

Read `WORKFLOWS.md` if the user's situation matches one of the four flows.

Every mutating subcommand:
1. Refresh `current_sha` values via the SHA update protocol (start).
2. Check preconditions (plan_status, in-progress sentinel, identity invariant).
3. Take the paired snapshot (backup ref + state-file copy). Snapshot strictly precedes step 5.
4. Write the `.in-progress` sentinel (sentinel triggers only — see INTERNALS.md).
5. Run the operation.
6. Run the identity check (with base-mismatch handling). Skipped for `plan` and `mark-pr` (no tree change).
7. Update `current_sha`/`sha_history` via the SHA update protocol (end). Skipped for `plan` and `mark-pr` (no SHA rewrite).
8. Remove the sentinel (sentinel triggers only).

On any failure during steps 5–7: internally `rewind` to the snapshot from step 3, then hard-fail with a diff summary. Leave the sentinel in place if the failure was a cherry-pick/rebase wedge so `abort` can find it.
