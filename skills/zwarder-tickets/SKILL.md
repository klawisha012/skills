---
name: zwarder-tickets
description: "Use when turning a settled design into a frozen-contract architecture spec and disjoint-ownership backlog files. Not for discovery or writing code."
disable-model-invocation: true
metadata:
  author: zwarder
  version: "1.0.0"
  tags: [architecture-spec, frozen-contracts, parallel-slicing, disjoint-ownership]
---

# Zwarder Tickets

## Purpose

Synthesize an already-settled design discussion (or existing parent issue) and live codebase inspection into one compact **architecture spec** and a **zero-blocker backlog** of disjoint-ownership slices ready for simultaneous subagent work. Pure planning: publishes tracker artifacts only and leaves all application source files untouched.

## Prerequisites

- Settled design decisions in the current conversation, or an explicit `<ref>` (spec file path, issue `#number`, or URL).
- Tracker configuration at `<repo>/docs/agents/issue-tracker.md`. If missing, stop immediately and instruct the user to run `/setup-zwarder-skills`.
- Optional domain rules at `<repo>/docs/agents/domain.md` (consumed silently when present).

## Invocation & Parameters

Syntax: `/zwarder-tickets [<ref>]`

- **Bundled scripts**: None (pure prompt workflow; uses only read-only repo inspection plus the tracker commands documented in `<repo>/docs/agents/issue-tracker.md`).

| Parameter / Artifact | Kind | Required | Specification |
| --- | --- | --- | --- |
| `<ref>` | Input | Optional | Existing spec path, hosted issue `#number`, or URL; defaults to current conversation context |
| `<slug>` | Derived | Yes | Concise `kebab-case` feature identifier derived from the feature title |
| Parent spec | Output | Yes | Published first per `<repo>/docs/agents/issue-tracker.md` (`<repo>/.scratch/<slug>/spec.md` or parent issue) |
| Parallel slices (`01`..`NN`) | Output | Yes | One file/issue per independent slice; zero `Blocked by` edges; 100% disjoint file ownership |

## Instructions

### 1. Gather context and verify codebase reality

Load all settled decisions from the conversation plus any `<ref>` argument. Read glossary and relevant ADRs per `<repo>/docs/agents/domain.md` when present, then inspect live repository files (`git ls-files` and targeted file reads) to verify exact module paths, existing interfaces/schemas, and test runner conventions.

- **Done when**: every target module, existing contract, and candidate test seam is verified directly against files on disk.

### 2. Draft the architecture spec

Author the spec using `<spec-template>` below and freeze every cross-slice boundary so independent workers never block or collide:

- **Frozen contracts**: exact shared types, interfaces, function signatures, schemas, or API payloads (interface shapes only, omitting implementation bodies).
- **Testing seams**: prefer existing seams at the highest practical level; minimize seam count (target one primary seam).
- **Parallel partition & disjoint ownership**: assign every created or modified file/module to at most one slice so zero files appear in two ownership lists.
- **Integration wiring**: isolate shared entrypoints (routers, DI containers, barrel exports, shared config) in the post-merge **Integration Wiring** checklist (or mark minimal additive lines explicitly for merge resolution).
- **Deletion policy**: reference `<repo>/docs/agents/issue-tracker.md` so all slices and the spec are deleted together once verification and review pass.

- **Done when**: every cross-slice dependency has a frozen contract, every test seam is named, and ownership lists are strictly disjoint.

### 3. Partition into zero-blocker parallel slices

Break the spec into independent tickets launched simultaneously in one wave:

- **Zero blockers**: omit `Blocked by` fields and native blocking links; every ticket starts immediately.
- **Disjoint ownership**: each ticket names its exact owned paths/modules and confines edits inside that boundary.
- **Fresh-context sized**: each slice fits one fresh subagent context window, references the spec's frozen contracts, and states checkable behavioral acceptance criteria verifiable at its seam.
- **Complete coverage**: the union of all slices plus **Integration Wiring** covers 100% of the spec with zero gaps or duplicate responsibility.

- **Done when**: every spec requirement maps to exactly one slice (or Integration Wiring) and every pair of slices can execute simultaneously.

### 4. Single user approval checkpoint

Present the complete draft once before writing anything to the tracker:

1. Complete draft spec (Problem, Solution, Frozen Contracts, Parallel Partition, Integration Wiring, Testing Seams, Out of Scope, Deletion Policy).
2. Numbered table of all parallel slices listing **Title**, **Owned files/modules**, **Contracts used**, and **Deliverable**.

Ask the user to confirm granularity, seams, frozen contracts, and disjoint ownership. Revise until explicitly approved.

- **Done when**: the user explicitly approves the spec and slice partition.

### 5. Publish tracker artifacts

Publish the approved spec and slices following `<repo>/docs/agents/issue-tracker.md`:

1. Publish the parent spec first and record its path or issue number.
2. Publish one ticket file/issue per slice using `<ticket-template>` (`01`..`NN` for local markdown; linked sub-issues or `Parent: #<spec>` on hosted trackers).
3. Leave every repository source file untouched.

- **Done when**: the spec and all `NN` slices exist in the tracker with verified parent links and zero blocking edges.

## Templates

<spec-template>

# Spec: <Feature Title>

## Problem

User-facing or system problem being solved.

## Solution

Concise summary of the intended behavior and architecture.

## Frozen Contracts & Interfaces

Exact shared types, interfaces, schemas, or API shapes across parallel tickets (interface shapes only, no implementation bodies).

## Parallel Partition & Ownership

| Ticket | Owned files / modules | Responsibility |
| ------ | --------------------- | -------------- |
| 01     | `<paths/modules>`     | `<scope>`      |
| 02     | `<paths/modules>`     | `<scope>`      |

## Integration Wiring

Shared entrypoints (routers, DI registrations, barrel exports, shared config) wired after merging all ticket branches, or minimal additive lines explicitly flagged for merge resolution. Write "None" if no shared wiring is needed.

## Testing Seams & Strategy

- **Seams**: highest practical test seams (prefer existing).
- **What makes a good test**: assert external/contract behavior rather than private internals.
- **Prior art**: existing test files/patterns in this repo to follow.

## Out of Scope

Explicit boundaries excluded from this spec.

## Deletion Policy

Delete every child ticket and this spec together once all tickets are merged, wired, passing the full test suite, and clean after code review (per `<repo>/docs/agents/issue-tracker.md`).

</spec-template>

<ticket-template>

# <NN>: <Ticket Title>

**Spec:** <path or #issue reference to the parent spec>
**Execution:** Parallel (no blockers — start immediately)
**Owned files / modules:** `<explicit non-overlapping paths/modules>`
**Lifecycle:** Deleted with the parent spec once the full feature passes tests and review.

## Deliverable

The behavior or contract-verified component this ticket delivers.

## Frozen Contracts

Reference the exact contract sections in the parent spec this ticket implements or consumes.

## Acceptance Criteria

- [ ] Criterion 1 (observable behavior / contract test)
- [ ] Criterion 2
- [ ] All edits stay within **Owned files / modules**

</ticket-template>

## Examples

### Positive query variations and expected outputs

| User prompt | Expected behavior & published artifacts |
| --- | --- |
| `/zwarder-tickets` (after designing webhook retries in chat) | Inspects repo, freezes `RetryPolicy` and `DeliveryStore` interfaces, slices 3 disjoint tickets (store adapter, backoff scheduler, HTTP handler) with router wiring separated, confirms once, publishes `<repo>/.scratch/webhook-retries/spec.md` + 3 numbered tickets (`01`–`03`). |
| `/zwarder-tickets #42` | Runs `gh issue view 42 --json number,title,body,comments`, drafts frozen contracts + 4 zero-blocker sub-issues linked to `#42`, confirms at Step 4, publishes sub-issues without blocking edges. |
| *"Freeze the billing export contracts and partition the work into parallel backlog tickets"* | Isolates shared router registration and DI bindings in **Integration Wiring** so CSV formatter, query adapter, and controller slices own zero overlapping files. |
| *"Turn this agreed caching design into disjoint subagent tickets with test seams"* | Identifies the highest existing cache-client seam, locks cache key/TTL types in **Frozen Contracts**, presents checkpoint table, publishes on approval. |
| User reply at Step 4: *"Merge slices 02 and 03 and test at the HTTP boundary"* | Recomputes ownership table and **Testing Seams** in place before writing any tracker file, re-confirms, then publishes. |

### Sample checkpoint preview (excerpt)

```markdown
| # | Title | Owned files / modules | Contracts used | Deliverable |
| - | ----- | --------------------- | -------------- | ----------- |
| 01 | Retry state store | `<repo>/src/webhooks/store.ts` | `DeliveryStore` | Persist & query retry attempts |
| 02 | Backoff scheduler | `<repo>/src/webhooks/scheduler.ts` | `RetryPolicy`, `DeliveryStore` | Compute exponential delays & dispatch |
| 03 | Replay HTTP endpoint | `<repo>/src/webhooks/replay-handler.ts` | `DeliveryStore` | Manual replay route handler |
```

### Negative non-triggers (route elsewhere)

- *"Grill my half-baked caching architecture before we commit"* → open discovery interview (`/grill-me`), not spec synthesis.
- *"Initialize GitHub issue tracking and glossary rules for this repo"* → repository bootstrap (`/setup-zwarder-skills`).
- *"Run all tickets in parallel worktrees and merge them"* → execution phase (`/zwarder-implement`).

## Limitations

- Pure planning only: never modifies source files, creates git branches, or executes tests.
- Assumes design trade-offs are already settled; unresolved architectural questions must be clarified before publishing.
- Wide mechanical refactors mutating one shared symbol across every file require either a frozen compatibility shim or grouping affected files into a single slice.

## Troubleshooting

| Symptom | Cause | Diagnostic & Recovery Action |
| --- | --- | --- |
| `<repo>/docs/agents/issue-tracker.md` missing | Repo not configured | Check file existence on disk; stop without creating artifacts and instruct the user to run `/setup-zwarder-skills`. |
| Conversation lacks settled decisions | Invoked before design converged | List the exact unresolved decisions with recommended defaults before drafting, or recommend `/grill-me` first. |
| Two slices must edit the same file | Shared type, router, or barrel export | Freeze the shared interface in **Frozen Contracts**, move shared registration to **Integration Wiring**, or merge tightly coupled units into one slice until ownership is 100% disjoint. |
| Referenced module or type missing on disk | Stale mental model from chat | Run `git ls-files` and read the actual target files; anchor every path, seam, and contract to verified code before Step 4. |
| `gh` or `glab` fails auth or targets upstream fork | Hosted tracker CLI misconfigured | Run `gh repo view --json nameWithOwner` / `glab repo view`; abort before creating partial issues and report the exact CLI stderr to the user. |
| Spec contradicts an existing ADR | Architectural conflict in `<repo>/docs/adr/` | Cite `Contradicts ADR-NNNN (<topic>)` explicitly in the Step 4 checkpoint and wait for user approval before publishing. |

## Final Response

Report:
- Exact published spec reference (file path or `#issue` URL).
- Numbered summary table of published ticket references (`01`..`NN`) with their disjoint owned paths.
- Whether **Integration Wiring** is non-empty, plus a one-line pointer to execute the wave when ready.
