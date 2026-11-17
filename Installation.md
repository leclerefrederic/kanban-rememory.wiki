**Two files. One prompt. A repo that remembers.**

## Bring a repo

You need Git, Python **3.9 or later**, and a repository-aware agent such as Codex or Claude Code. Your target repository must already be on **`main`**, with a clean checkout and a remote named **`origin`** whose **`main`** branch you can read and push to.

The installer checks this. It doesn't create your repo, branch or remote. Sort those out first, then give it the keys.

## Grab the kit

Download both files into the **root of the repository you want to equip**:

- [INSTALL.md](https://github.com/leclerefrederic/kanban-rememory/blob/main/dist/INSTALL.md) — save the file contents as `INSTALL.md`.
- [kanban-rememory-kit-0.2.0.zip](https://github.com/leclerefrederic/kanban-rememory/raw/refs/heads/main/dist/kanban-rememory-kit-0.2.0.zip) — leave it zipped.

```text
your-repo/
├── .git/
├── INSTALL.md
├── kanban-rememory-kit-0.2.0.zip
└── … your project files
```

Exactly **one** `kanban-rememory-kit-*.zip` should be there. The agent handles extraction outside your repository. Don't commit either downloaded file.

## Say the magic words

Open your agent in that repository:

```text
Follow INSTALL.md.
```

The agent checks the prerequisites and shows a plan. After you approve it, it asks for the project settings:

| Choice | What it means |
| --- | --- |
| Name | The name shown for your project. |
| Modules | The parts of the project with their own boards. `misc` is always included. |
| Workflow | Short, Standard or Long; see below. |
| WIP limit | How many started, unfinished Cards each module may carry. Default: `1`. |
| Timezone | An IANA name, such as `Europe/Paris`. Required. |
| Git permissions | Which actions the agent may take without asking again. |
| Working folder | Where your boards and journal live. Default: `project`. |

It previews the configuration and waits for your approval before applying it. If your chosen working folder already exists, it checks its contents and asks before using it.

## Choose your finish line

| Workflow | Route to completion |
| --- | --- |
| **Short** | Backlog → Development → Completion |
| **Standard** | Backlog → Development → Code review → Completion |
| **Long** | Backlog → Refinement → Development → Code review → Testing → Deployment → Completion |

All include Cancellation. Short is the default. If delivery includes testing or deployment after publication, choose Long. Workflows also define routes back to development for rework.

## What lands in the repo

- `kanban-rememory/`: tools, workflow, templates and guides.
- `kanban-rememory.json`: your configuration, with project `version: 0.0.0` and installed `kit: 0.2.0`. Slack and Telegram start inactive on a fresh install. [Remy notifications](https://github.com/leclerefrederic/kanban-rememory/wiki/Remy-notifications)
- `project/`, or your chosen folder: module boards and the Rememory journal.
- `AGENTS.md` and `CLAUDE.md`: the agent entry points.
- `GUARDRAILS.md`: your rules and permissions.
- Required additions to `.gitignore` and `.gitattributes`.

Existing root files are preserved. Missing template lines are appended where required; your existing guardrails stay, with any permissions you approve added during setup.

**Installation commits locally on `main`. It never pushes.**

## Prove it survives a new chat

When asked, open a fresh chat in the same repository. Does it recognize the Orchestrator, the boards and the next authorized action? Report the result in the installation chat.

After confirmation, setup records the verification in the journal and commits it. The agent asks whether to remove `INSTALL.md` and the ZIP. You're ready for [your first mission](https://github.com/leclerefrederic/kanban-rememory/wiki/Your-first-mission).

## Already running KR?

Use the same two-file procedure to upgrade. The agent detects `kanban-rememory.json`, replaces the kit and updates `kit`, while keeping project settings and work records. It refuses a downgrade.

Keep custom project rules in `GUARDRAILS.md`: `kanban-rememory/` is replaced as a whole during upgrades.

[Full installation procedure](https://github.com/leclerefrederic/kanban-rememory/blob/main/dist/INSTALL.md) · [Troubleshooting](https://github.com/leclerefrederic/kanban-rememory/wiki/Troubleshooting)
