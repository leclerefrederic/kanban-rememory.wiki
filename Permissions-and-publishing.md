**Your repo. Your green light.**

An agent that can write code still needs to know what you've authorized. KR records the agreement and keeps development, acceptance and publication permissions distinct. One clear request can grant several of them.

## Say what it may do

```text
Implement this on main and run the relevant checks.
Ask me before pushing.
```

Or, when you're ready to delegate the full delivery:

```text
Implement this on main, run the relevant checks and publish
once they pass, within the agreed scope.
```

The second request authorizes publication up front. The agent proceeds once the checks pass and scope still matches. A failed check or work outside that scope needs to be resolved before publication.

Your standing rules and permissions live in `GUARDRAILS.md`. Those guardrails take precedence over the agent workflow. They don't grant powers the host application or Git account doesn't have.

## Pick the route

| Route | Normal KR behavior |
| --- | --- |
| **On `main`** | Commit directly on `main`, check the candidate, obtain approval if needed, then publish. Default version step: patch. |
| **In a release** | Group Cards on a dedicated phase branch, check and approve, then fast-forward `main`. Default version step: minor. |

Normal publication raises the project's version, tags it `vX.Y.Z` and pushes to `origin/main`. The kit version identifies the KR toolkit you've installed; your project's release version belongs to your own product.

## Approve what was checked

Before asking for approval, the agent shows:

- The exact verified revision.
- What was checked, including any checks you performed yourself.
- What merging or pushing triggers, such as a configured deployment.

A changed candidate needs a new check and approval. If `origin/main` moves, the agent must incorporate it and check again before asking for a new approval.

Checks only prove what they cover. If the acceptance criteria need you to click a page or inspect a result, do that on the proposed revision and tell the agent what happened.

## Keep the mission the mission

A useful suggestion can stay a suggestion. Scope changes require your agreement, recorded on the Card before implementation.

KR's [lean specification principles](https://github.com/leclerefrederic/kanban-rememory/blob/main/kanban-rememory/documentation/lean-specifications.md) ask three questions of every requirement: what value does it provide, who agreed to it and how will we verify it?

That's how a contact form stays a contact form.

[Your first mission](https://github.com/leclerefrederic/kanban-rememory/wiki/Your-first-mission) · [Resume work](https://github.com/leclerefrederic/kanban-rememory/wiki/Resume-work)
