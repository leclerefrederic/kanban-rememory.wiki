**Start with a task you can actually judge.**

“Build me the next big thing” leaves a lot of room for an enthusiastic agent. A contact form gives you something you can click, test and accept.

## Give it an outcome

```text
Add a contact form with name, email and message.
Show a confirmation after submitting it.
Keep the current page layout.
Work directly on main. Show me what you checked
and ask me before you publish.
```

Add a screenshot or a concrete example when it helps. Say what should happen, which constraints matter and how you'll recognize success.

## Let the Orchestrator carry the paperwork

The agent checks for existing work, records the scope and acceptance criteria on a Card, and starts the authorized work. If you haven't chosen `main` or a release, it asks where to work.

You don't need to invent filenames, move Cards or memorize tool commands. Plain language is the interface.

If the agent spots an ambiguity that changes the experience, it asks. If it has an extra idea, it keeps that separate until you agree. Your contact form does not automatically come with a customer relationship empire.

## Look at the result

Before publication, the agent shows the checked revision, what passed and what publishing triggers. Try any acceptance checks that need a human, on that revision.

Does the confirmation appear? Does the result match the agreed layout? If it differs from the brief, say what happened and what you expected. If you want something new, agree the scope change first.

## Give the green light

Once you're happy, explicitly approve publication. For example:

```text
I approve revision <the revision shown by the agent>.
Publish it to origin/main.
```

Normal KR publication closes the records, raises the project version and tags the result. If you already authorized publication in your request, that permission covers the checked result within scope; the agent doesn't need to ask again.

For your next task, you can also say “put this in the backlog; don't start it.” An idea can wait without becoming today's side quest.

[Permissions and publishing](https://github.com/leclerefrederic/kanban-rememory/wiki/Permissions-and-publishing) · [How KR works](https://github.com/leclerefrederic/kanban-rememory/wiki/How-KR-works)
