**Something stopped? Fix the cause. Keep the history.**

KR should tell you which check failed and what to fix. Give the agent the exact error rather than translating it into “it broke”. Never include tokens or private configuration files.

## Installation won't start

| What you see | What to do |
| --- | --- |
| Python prerequisite fails | Install Python 3.9 or later, then rerun setup. |
| Not a Git repository | Run setup at the root of the existing target repo. |
| Wrong branch | Switch the target repo to `main`. |
| Dirty checkout | Commit or stash your own changes. Setup inputs are excluded from this check. |
| `origin/main` unreadable or unwritable | Fix the remote, its `main` branch and your access. The installer won't create them. |
| More than one kit ZIP | Keep exactly one `kanban-rememory-kit-*.zip` in the repo root. |
| Installed kit is newer | Download a kit at least as recent as the installed one. Downgrades are refused. |
| `kanban-rememory/` exists without KR configuration | Inspect it. Move or remove it yourself if appropriate, commit the change and rerun. The installer won't assume it can replace a foreign folder. |

Rerun with `Follow INSTALL.md.` after fixing the reported failures.

## The working folder already exists

You can choose another name, or ask to preserve and use the existing folder. The installer checks it and asks for explicit confirmation. If it contains conflicting board structure, Card files or symbolic links, choose another suitable folder.

## The fresh chat doesn't recognize KR

Check that it opened the target repository, and that `AGENTS.md`, `CLAUDE.md` and `kanban-rememory/` are present. Tell the installation chat that the fresh-chat check failed; setup isn't verified yet.

## Work is blocked or WIP is full

Ask which Card is active and what clears its blocker. Blocked work still counts toward capacity. Resolve or explicitly reprioritize the work with the agent before starting more.

## “This revision isn't verified”

A commit changed the candidate, or the recorded check doesn't cover the current revision. The agent must run the relevant checks again. If `origin/main` moved, incorporate it first. Approval belongs to the checked candidate.

## Publication stopped halfway

Ask the agent to resume the current phase and inspect the local and remote Git state. KR can resume an interrupted publication; it must establish what actually shipped before retrying. Don't force-push or rewrite published history to make the records look tidy.

## Remy is silent

Run `python3 kanban-rememory/orchestrator/tools/notifications.py status` from the repository root. Check that the service is configured and active, and that its local configuration file is present. For Slack, test the webhook in its intended channel. For Telegram, check the bot and confirm the setup test arrived. If delivery is uncertain, check the affected destination before retrying. [Remy notifications](https://github.com/leclerefrederic/kanban-rememory/wiki/Remy-notifications)

## The sandbox says no

The agent should request only the file or network access needed for the blocked action. Pasting a secret into chat is never the fix.

## Still stuck?

Give the agent the version, steps to reproduce, expected result, actual result and exact error. Add a screenshot when useful, and say whether the problem blocks you. It can then record the defect and work from evidence.

[Installation](https://github.com/leclerefrederic/kanban-rememory/wiki/Installation) · [Resume work](https://github.com/leclerefrederic/kanban-rememory/wiki/Resume-work) · [Source user guide](https://github.com/leclerefrederic/kanban-rememory/blob/main/kanban-rememory/documentation/guide.md)
