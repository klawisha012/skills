# Issue tracker: Local Markdown

> Template copied to `<repo>/docs/agents/issue-tracker.md` during repository setup; the operations below are executed by downstream planning and execution workflows, not during setup.

Specs and parallel tickets live as markdown files under `<repo>/.scratch/<feature-slug>/`.

## Storage & Publish

Create one directory per feature when publishing a spec and its parallel tickets:

- Spec: `<repo>/.scratch/<feature-slug>/spec.md`
- Tickets: one independent file per ticket at `<repo>/.scratch/<feature-slug>/issues/<NN>-<slug>.md` (`01-...`, `02-...`, ...), all ready for immediate parallel execution.
- Append optional execution notes under a `## Notes` heading at the bottom of a file.

## Fetch

Read `<repo>/.scratch/<feature-slug>/spec.md` and every file inside `<repo>/.scratch/<feature-slug>/issues/`.

## Delete after completion

Once all parallel tickets are merged, wired, passing the full test suite, and clean after code review:

> **Warning (irreversible):** Deleting `<repo>/.scratch/<feature-slug>/` permanently removes the spec, every ticket file, and any appended notes inside that folder.

1. List the exact directory and files inside `<repo>/.scratch/<feature-slug>/` and confirm deletion with the user (unless the user already confirmed auto-cleanup for this run).
2. Remove `<repo>/.scratch/<feature-slug>/` and verify it no longer exists on disk.
