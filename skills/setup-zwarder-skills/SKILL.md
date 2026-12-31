---
name: setup-zwarder-skills
description: "Use when scaffolding tracker templates (Local, GitHub, GitLab, custom) and glossary/ADR docs in CLAUDE.md/AGENTS.md. Not for feature work."
disable-model-invocation: true
metadata:
  author: zwarder
  version: "1.0.0"
  tags: [bootstrap, repository-config, issue-tracker, glossary]
---

# Setup Zwarder Skills

## Purpose

Bootstrap a repository's tracker configuration and domain-documentation layout once before planning or executing features. This skill writes repository metadata only: it initializes tracker conventions (including confirmed post-completion deletion), configures single- or multi-context glossary/ADR discovery, and wires the root agent instruction file. It does not draft feature specs, slice tasks, edit application code, or run tests.

## Prerequisites

- Working directory set to the target repository root.
- For `GitHub` tracker: `gh` CLI installed and authenticated (`gh auth status`).
- For `GitLab` tracker: `glab` CLI installed and authenticated (`glab auth status`).
- Local markdown tracker requires no external CLI or network access.

## Invocation & Parameters

Syntax: `/setup-zwarder-skills [local|github|gitlab|other]`

- **Bundled scripts**: None (pure prompt workflow; seeds templates from `references/`, verifies remotes with `git`/`gh`/`glab`, and initializes git or adds `origin` only when explicitly confirmed by the user).

| Parameter / Artifact | Kind | Required | Specification |
| --- | --- | --- | --- |
| `tracker` argument | Input | Optional | `local` (default), `github`, `gitlab`, or `other`; prompted interactively if omitted |
| `<repo>/docs/agents/issue-tracker.md` | Output | Yes | Tracker conventions, publish/fetch rules, and confirmed deletion procedure |
| `<repo>/docs/agents/domain.md` | Output | Yes | Glossary and ADR discovery layout (`single-context` or `multi-context`) |
| `<repo>/CLAUDE.md` or `<repo>/AGENTS.md` | Output | Yes | Inserted or in-place updated `## Agent skills` pointer block |

## Instructions

### 1. Inspect repository state

Run non-destructive checks against the repository root:

- `git remote -v` and `<repo>/.git/config` to identify GitHub or GitLab remotes.
- `<repo>/CLAUDE.md` and `<repo>/AGENTS.md` to detect which root instruction file exists and whether an `## Agent skills` section is present.
- `<repo>/GLOSSARY.md`, `<repo>/GLOSSARY-MAP.md`, `<repo>/docs/adr/`, and `<repo>/src/*/docs/adr/`.
- `<repo>/docs/agents/` and `<repo>/.scratch/` to detect prior configuration.
- Monorepo signals: `<repo>/pnpm-workspace.yaml`, `workspaces` in `<repo>/package.json`, or populated `<repo>/packages/*` directories containing `src/`. Absence means `single-context`.

- **Done when**: every item above has been verified on disk.

### 2. Confirm unsettled choices

Summarize findings in a short bulleted list, then ask only about choices inspection did not settle, leading with the recommended default:

- **Tracker (default: `Local markdown`)**:
  - `Local markdown` (Recommended): files under `<repo>/.scratch/<feature-slug>/`, keeping confirmed post-completion cleanup local.
  - `GitHub`: issues via `gh` CLI. Verify target repo with `gh repo view --json nameWithOwner`.
  - `GitLab`: issues via `glab` CLI. Verify target project with `glab repo view`.
  - `Other` (Linear, Jira, YouTrack, etc.): collect create, fetch, and confirmed delete commands in one paragraph.
  - If `GitHub` or `GitLab` is selected without a matching remote, request the URL, run `git init` if needed, run `git remote add origin <url>`, and verify access; stop if verification fails.
- **Domain layout**: default silently to `single-context`. Ask about `multi-context` only when monorepo signals exist.

- **Done when**: tracker choice, remote reachability (for hosted trackers), and domain layout are confirmed.

### 3. Preview proposed files

Show the exact proposed contents of:

1. The `## Agent skills` block to insert or update in the root instruction file.
2. `<repo>/docs/agents/issue-tracker.md`.
3. `<repo>/docs/agents/domain.md`.

Wait for explicit user approval before writing to disk.

- **Done when**: the user explicitly approves the previewed files.

### 4. Write configuration files

Select the root instruction file deterministically: edit `<repo>/CLAUDE.md` if it exists; else edit `<repo>/AGENTS.md` if it exists; if neither exists, ask the user which filename to create. Update any existing `## Agent skills` section in place while preserving surrounding text:

```markdown
## Agent skills

### Issue tracker

[one-line summary of tracker and confirmed deletion policy]. See `<repo>/docs/agents/issue-tracker.md`.

### Domain docs

[one-line summary: "single-context" or "multi-context"]. See `<repo>/docs/agents/domain.md`.
```

Copy and adapt the selected templates from `references/`:

- [references/issue-tracker-local.md](references/issue-tracker-local.md) (default)
- [references/issue-tracker-github.md](references/issue-tracker-github.md)
- [references/issue-tracker-gitlab.md](references/issue-tracker-gitlab.md)
- [references/domain.md](references/domain.md)

For `Other`, generate `<repo>/docs/agents/issue-tracker.md` containing four mandatory headings: `## Conventions`, `## Publish`, `## Fetch`, and `## Delete after completion` (with an explicit irreversible-deletion warning and user confirmation gate).

- **Done when**: all three files exist on disk and match the approved preview.

## Examples

### Positive query variations and expected outputs

| User prompt | Expected behavior & written files |
| --- | --- |
| `/setup-zwarder-skills` (solo repo with `<repo>/AGENTS.md`) | Detects no remote, recommends `Local markdown` + `single-context`, previews 3 files, writes `<repo>/docs/agents/issue-tracker.md`, `<repo>/docs/agents/domain.md`, and appends `## Agent skills` to `<repo>/AGENTS.md`. |
| `/setup-zwarder-skills github` | Runs `gh repo view --json nameWithOwner`, confirms non-upstream target, previews GitHub template, updates `## Agent skills` in `<repo>/CLAUDE.md` in place, replaces `<repo>/docs/agents/issue-tracker.md`. |
| *"Configure GitLab issue tracking and multi-context glossary layout for this workspace"* | Detects `<repo>/pnpm-workspace.yaml`, verifies `glab repo view`, confirms `multi-context`, previews and writes GitLab tracker + multi-context domain docs. |
| `/setup-zwarder-skills other` (user supplies Linear MCP create/get/delete calls) | Drafts `<repo>/docs/agents/issue-tracker.md` with all 4 mandatory sections including irreversible-deletion confirmation, previews, and writes on approval. |

### Negative non-triggers (route elsewhere)

- *"Turn our webhook retry design into an architecture spec and backlog"* → planning workflow (`/zwarder-tickets`), not bootstrap.
- *"Execute the parallel worktree wave for `<repo>/.scratch/auth/`"* → execution workflow (`/zwarder-implement`).
- *"Fix the flaky timeout in the payment handler tests"* → application debugging, not repo setup.

## Limitations

- Configures repository metadata only; does not create remote GitHub/GitLab repositories, install `gh`/`glab` CLIs, or manage API tokens.
- Does not populate `<repo>/GLOSSARY.md` or ADRs; domain files are created lazily during design work.
- Hosted tracker verification checks repository visibility, not whether the user's role includes `issue delete` permission.

## Troubleshooting

| Symptom | Cause | Diagnostic & Recovery Action |
| --- | --- | --- |
| `gh repo view` / `glab repo view` exits non-zero | Unauthenticated CLI or missing remote | Run `gh auth status` / `glab auth status` and `git remote -v`; stop before writing and have user authenticate, add `origin`, or fall back to `local`. |
| `gh repo view --json nameWithOwner` shows upstream parent | Fork default targets upstream repo | Confirm fork slug with user, run `gh repo set-default <owner>/<fork>`, and re-run `gh repo view` before writing config. |
| Both `<repo>/CLAUDE.md` and `<repo>/AGENTS.md` exist | Dual instruction files present | Edit `<repo>/CLAUDE.md` only and leave `<repo>/AGENTS.md` untouched so pointers stay in one place. |
| Neither `<repo>/CLAUDE.md` nor `<repo>/AGENTS.md` exists | Uninitialized agent docs | Ask the user to choose `<repo>/CLAUDE.md` or `<repo>/AGENTS.md` before writing. |
| Directory is not a git repository | `git rev-parse --git-dir` fails | Proceed directly for `local`; run `git init` and `git remote add origin <url>` before configuring `github` or `gitlab`. |
| Custom `other` workflow omits deletion behavior | User supplied create/fetch only | Ask for the exact delete or archive-with-warning procedure before finalizing `## Delete after completion`. |

## Final Response

Report:
- Exact paths created or updated (`<repo>/docs/agents/issue-tracker.md`, `<repo>/docs/agents/domain.md`, root instruction file).
- Configured tracker mode and domain layout (`single-context` or `multi-context`).
- Any remote verification checks performed (`gh repo view` / `glab repo view`) and readiness for downstream workflows.
