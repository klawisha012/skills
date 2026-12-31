---
name: zwarder-implement
description: "Use when running concurrent git worktree subagents to merge, wire, TDD-verify, review, and clean up completed work. Not for planning or one-file edits."
disable-model-invocation: true
metadata:
  author: zwarder
  version: "1.0.0"
  tags: [worktree-orchestration, parallel-execution, tdd, code-review, cleanup]
---

# Zwarder Implement

## Purpose

Orchestrate a **single concurrent wave** of isolated git-worktree subagents to build every ticket in an existing parallel backlog onto one **integration branch**, reconcile merges, apply shared wiring, pass full tests and `code-review`, tear down worktrees, and delete completed tracker artifacts once green.

## Prerequisites

- An existing published spec and parallel ticket set (passed via `<spec-ref>`).
- Tracker rules at `<repo>/docs/agents/issue-tracker.md`. If missing, stop immediately and instruct the user to run `/setup-zwarder-skills`.
- Clean git working tree (`git status --porcelain` empty) in a repository supporting `git worktree`.
- Access to the `tdd` and `code-review` skills.

## Invocation & Parameters

Syntax: `/zwarder-implement <spec-ref> [--pr]`

- **Bundled scripts**: None (orchestrates native `git worktree`/`git merge` commands, tracker CLI commands from `<repo>/docs/agents/issue-tracker.md`, and subagent dispatches).

| Parameter / Artifact | Kind | Required | Specification |
| --- | --- | --- | --- |
| `<spec-ref>` | Input | Yes | Local directory/spec path (`<repo>/.scratch/<slug>/`) or hosted spec issue `#number` |
| `--pr` / PR request | Input | Optional | Opens a draft PR after first merge and marks it ready at Step 9 |
| `feat/<slug>` branch | Output | Yes | Integration branch containing all merged slices, wiring, and review fixes |
| Clean workspace & tracker | Output | Yes | All temporary worktrees removed; every ticket and parent spec deleted after green checks |

## Operating Rules

- **Fresh context**: launch every subagent with a clean context window.
- **Sparse context pointers**: pass file paths, issue numbers, external note paths, and commit hashes instead of pasting document bodies into subagent prompts.
- **Single parallel wave**: dispatch all implementer subagents simultaneously in the background.
- **Delete only after green**: retain every ticket and the spec until merge, wiring, full test suite, and code review all pass.

## Instructions

### 1. Ingest spec and tickets

Fetch the spec and all child tickets following `<repo>/docs/agents/issue-tracker.md`. Confirm the complete ticket list, disjoint ownership boundaries, frozen contracts, testing seams, and **Integration Wiring** items.

- **Done when**: `<slug>`, all ticket references, and zero ownership overlaps are verified.

### 2. Shared exploration (optional)

When multiple tickets need external documentation or broad repository discovery, run one **exploration subagent** that saves concise markdown notes outside the repository so implementers read them via context pointers.

### 3. Create the integration branch

Verify `git status --porcelain` is empty, then create and check out `feat/<slug>` from the target base branch (`git checkout -b feat/<slug>`). If a PR was requested, open a draft PR immediately after the first merge in Step 5.

- **Done when**: `feat/<slug>` is checked out cleanly.

### 4. Launch all implementers in one parallel wave

Spawn one fresh **implementer subagent** per ticket concurrently (background), each in its own isolated git worktree (`git worktree add ../<slug>-<NN> -b feat/<slug>-<NN> feat/<slug>`). Direct each implementer to:

1. Confirm its worktree starts at the `feat/<slug>` tip (resetting onto it if needed).
2. Read the spec's **Frozen Contracts** and its ticket, confining all edits strictly inside **Owned files / modules**.
3. Invoke the `tdd` skill where the ticket implements testable behavior at the spec's agreed seams.
4. Run targeted unit tests and typechecks, merge the latest `feat/<slug>` tip into its branch, and return its commit hash.

- **Done when**: every subagent reports completion (or any failed slice is handled per Troubleshooting).

### 5. Merge completed branches sequentially

As implementers complete, verify `git diff --name-only feat/<slug>..feat/<slug>-<NN>` stays within that ticket's ownership, then merge each branch into `feat/<slug>` via a **merger subagent** (reconciling only minimal additive overlaps flagged in the spec).

- **Done when**: every ticket branch is merged onto `feat/<slug>`.

### 6. Apply Integration Wiring and run full verification

When the spec's **Integration Wiring** section is non-empty, dispatch one fresh subagent on `feat/<slug>` to connect shared entrypoints (routers, DI containers, barrel exports, shared config).

Run the repository's full test suite and typecheck/build on `feat/<slug>`.

- **Done when**: every test and build check exits `0`.

### 7. Code review and remediation

Invoke the `code-review` skill against the `feat/<slug>` diff relative to the base branch. If confirmed issues are reported, dispatch one fresh **implementer subagent** to resolve every finding, then re-run the full test suite and typecheck.

- **Done when**: `code-review` is clean and the full suite exits `0` on the latest commit.

### 8. Execute clean-sweep deletion

Only after Steps 6 and 7 are completely green, follow **Delete after completion** in `<repo>/docs/agents/issue-tracker.md` (including its irreversible-deletion warning and user confirmation step) to delete every child ticket and the parent spec together.

- **Done when**: zero target tracker artifacts remain (or fallback-closed issue numbers are recorded).

### 9. Tear down worktrees and finalize

Remove every implementer worktree (`git worktree remove ../<slug>-<NN>`) and delete temporary slice branches (`git branch -d feat/<slug>-<NN>`). If a draft PR exists, mark it ready (`gh pr ready` or `glab mr update --ready`).

- **Done when**: `git worktree list` shows only the main working tree and all cleanup is verified.

## Examples

### Positive query variations and expected outputs

| User prompt | Expected behavior & outcome |
| --- | --- |
| `/zwarder-implement <repo>/.scratch/webhook-retries/` | Creates `feat/webhook-retries`, spawns 3 worktree subagents simultaneously, checks `git diff --name-only`, merges all 3 branches, applies router wiring, passes full tests + `code-review`, confirms and deletes `<repo>/.scratch/webhook-retries/`, tears down all 3 worktrees. |
| `/zwarder-implement #42 --pr` | Fetches `#42` and sub-issues via `gh`, runs all sub-issues in one wave, opens draft PR after first merge, completes wiring + tests + `code-review`, confirms and deletes sub-issues and `#42` via `gh issue delete`, runs `gh pr ready`, removes worktrees. |
| *"Execute all parallel tickets for the billing export backlog and clean them up once green"* | Resolves the billing-export spec via `<repo>/docs/agents/issue-tracker.md`, runs Steps 1–9, and confirms deletion only after green tests and review. |
| Step 7 `code-review` flags missing timeout guard in slice `02` | Keeps all tickets and spec intact, fixes the guard in one fresh subagent on `feat/billing-export`, re-runs full test suite to exit `0`, and only then runs Step 8 deletion. |

### Negative non-triggers (route elsewhere)

- *"Draft a frozen-contract spec and split this feature into parallel tickets"* → planning phase (`/zwarder-tickets`).
- *"Set up local markdown or GitHub tracking for this repo"* → repository bootstrap (`/setup-zwarder-skills`).
- *"Rename one helper function inside a single file"* → direct edit, no worktree orchestration needed.

## Limitations

- Requires a clean git repository supporting `git worktree`; cannot run concurrently in non-git directories.
- Does not create or rewrite specs; if two slices have conflicting ownership or broken contracts, escalate or re-plan first.
- Cannot bypass hosted repository permission restrictions on `gh issue delete` / `glab issue delete` (falls back to closing with an explicit report).

## Troubleshooting

| Symptom | Cause | Diagnostic & Recovery Action |
| --- | --- | --- |
| `<repo>/docs/agents/issue-tracker.md` missing | Repo not bootstrapped | Stop immediately and direct the user to run `/setup-zwarder-skills`. |
| `git status --porcelain` is non-empty at Step 3 | Uncommitted edits on base branch | Stop before creating worktrees; ask the user to commit or stash local changes first. |
| Slice diff modifies files outside ownership | Implementer crossed boundary | Run `git diff --name-only feat/<slug>..feat/<slug>-<NN>`; reject merge, revert out-of-bounds files on that branch, and move shared changes to Step 6 (**Integration Wiring**). |
| Partial wave failure (e.g., 2 pass, 1 fails) | Isolated defect or contract mismatch | Merge passing branches into `feat/<slug>`, inspect the failed slice's error log, dispatch one fresh retry subagent off updated `feat/<slug>`, and hold Step 8 until all slices pass. |
| Merge conflict between slice branches | Unplanned overlap or contract drift | Resolve in the **merger subagent** treating **Frozen Contracts** as authoritative; fix non-conforming code and re-run targeted tests before continuing. |
| Full test suite or `code-review` fails | Integration defect or review finding | Keep every ticket and spec intact; fix in one fresh subagent on `feat/<slug>` and verify exit `0` before Step 8. |
| `gh issue delete` / `glab issue delete` denied | Missing delete permissions | Close remaining issues per `<repo>/docs/agents/issue-tracker.md` and list every undeleted issue number in the Final Response. |
| `git worktree remove` fails | Untracked build/cache files in worktree | Check `git -C <worktree> status` for stray source changes; if only build cache remains, run `git worktree remove --force <path>` and `git worktree prune`. |

## Final Response

Report:
- Integration branch name (`feat/<slug>`) and PR URL (if created).
- Exact verification commands run (full tests, typecheck/build, `code-review`) and their pass status.
- Confirmation that every ticket and parent spec was deleted (or exact list of fallback-closed issue numbers).
- Confirmation that `git worktree list` contains zero leftover implementer worktrees.
