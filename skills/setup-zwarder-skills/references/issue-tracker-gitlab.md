# Issue tracker: GitLab

> Template copied to `<repo>/docs/agents/issue-tracker.md` during repository setup; the `glab` operations below are executed by downstream planning and execution workflows, not during setup.

Specs and parallel tickets live as GitLab Issues managed through the [`glab`](https://gitlab.com/gitlab-org/cli) CLI.

## Conventions

- **Verify target repo**: before the first `glab issue create` in a session, run `glab repo view` and confirm it targets the user's own project.
- **Create an issue**: `glab issue create --title "..." --description "..."` (use a heredoc for multi-line descriptions).
- **Link ticket to spec**: include `Parent: #<spec-number>` at the top of the ticket description and pass `--linked-issues <spec-number> --link-type relates_to`.
- **Read / list**: `glab issue view <number> --comments` and `glab issue list -O json`.
- **Comment / fallback close**: `glab issue note <number> --message "..."` then `glab issue close <number>`.
- **Merge requests**: `glab mr create`, `glab mr view`, `glab mr note`.

## Publishing via `glab`

1. Verify the target project with `glab repo view`.
2. Run `glab issue create` for the parent spec and capture `<spec-iid>`.
3. Run `glab issue create --linked-issues <spec-iid> --link-type relates_to` for each parallel ticket with `Parent: #<spec-iid>` in its description and zero blocking edges.

## Fetch

Read the spec and every linked child issue with `glab issue view <number> --comments`.

## Delete after completion

Once all parallel tickets are merged, wired, passing the full test suite, and clean after code review:

> **Warning (irreversible):** Deleting GitLab issues permanently removes their descriptions, discussion notes, and history.

1. List every child ticket number and the parent spec number to be deleted, warn the user about permanent data loss, and obtain explicit confirmation before running delete commands.
2. After confirmation, delete each listed child ticket (`glab issue delete <ticket-number>`) and then the parent spec (`glab issue delete <spec-number>`).
3. If `glab issue delete` fails due to missing permissions, close each remaining issue with `glab issue close <number>` and report every undeleted issue number to the user.
