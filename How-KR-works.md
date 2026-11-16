**The code gets versioned. The agreement should come along.**

KR keeps agreed work, its state and its evidence in the same repository as the product. A new agent session can read that record and recover the next authorized action.

## Meet the pieces

| Piece | Job |
| --- | --- |
| **Orchestrator** | The agent following the KR workflow, maintaining the records and carrying out authorized work. |
| **Card** | One agreed outcome: scope, acceptance criteria, user decisions and delivery history. |
| **Module** | A part of the project with its own Kanban. Cross-module work that ships together goes to `misc`. |
| **Phase** | One or more Cards of one module, worked on `main` or a release branch, with one publication approval. |
| **Rememory** | The daily journal of decisions and publication milestones, linked to the Cards. |
| **Git** | The revisions, checks and publication history. |

## The folder is the stage

With the default working folder and Short workflow, a board looks like this:

```text
project/
├── modules/
│   └── misc/
│       ├── backlog/
│       ├── development/
│       ├── completion/
│       ├── cancellation/
│       └── resources/
└── rememory/
```

One Card is one Markdown file with a stable ID. Its folder tells you where the work stands. The agent moves it as the work progresses.

Started, unfinished Cards count toward the module's work-in-progress limit. A blocked Card stays visible in its stage, with the blocker and the condition that clears it. It still counts toward WIP. Hiding the blockage wouldn't make it disappear.

Completed and cancelled Cards stay as history. A later fix gets a new Card linked to the original.

## Read it, version it, take it with you

`kanban-rememory.json` names your modules, working folder, workflow, timezone and current project version. `AGENTS.md` points the agent to the workflow. Claude Code reaches the same instructions through `CLAUDE.md`.

These are ordinary repository files. Codex and Claude Code can share the work record; their conversations remain separate.

No background worker is secretly finishing the backlog. A running session does the work. KR's instructions rely on the agent following them and on its application's sandbox and approvals.

## Want to peek under the hood?

You can ask “what's in progress?” in chat. You can also run these from the repository root:

```sh
python3 kanban-rememory/orchestrator/tools/kr.py show
python3 kanban-rememory/orchestrator/tools/kr.py versions
```

[User guide](https://github.com/leclerefrederic/kanban-rememory/blob/main/kanban-rememory/documentation/guide.md) · [Agent workflow](https://github.com/leclerefrederic/kanban-rememory/blob/main/kanban-rememory/orchestrator/workflow.md)
