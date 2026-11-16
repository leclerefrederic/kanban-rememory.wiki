**New chat. Same project. Spare yourself the recap speech.**

Open the same repository in Codex or Claude Code and say:

```text
Resume work in this repository. Recover the current phase and Card,
check what has really been verified and continue the next authorized
action. Ask me only for missing decisions.
```

Name the Card if you know it. If another session was working on the same phase, stop that session before handing it over.

## What a useful handover looks like

The agent recovers the active phase and Card, compares the records with the actual Git state, and reports the latest verified result, any blocker and the next authorized action.

Existing permissions remain valid while they still cover the work. An approval applies to the candidate that was checked. A new commit doesn't inherit that approval by wishful thinking.

If the records and Git disagree, the agent stops dependent work and tells you what conflicts. If a publication was interrupted, it checks what really reached the remote before continuing.

## Switch agents without pretending chats teleport

Codex reads `AGENTS.md`; Claude Code reads the same entry point through `CLAUDE.md`. Both can use the Cards, journal and Git history.

They don't share the conversation itself. Anything needed to resume the work belongs in the repository record. If the new chat seems lost, check that it opened the correct repository and can read those entry points.

## Report a defect that came back to haunt you

Tell the agent the version if known, the steps, what you expected, what happened and any exact error or screenshot. Say whether it blocks you.

A defect in completed work gets a successor Card. Completed history stays intact. Asking for new behavior goes through scope approval.

[How KR works](https://github.com/leclerefrederic/kanban-rememory/wiki/How-KR-works) · [Troubleshooting](https://github.com/leclerefrederic/kanban-rememory/wiki/Troubleshooting)
