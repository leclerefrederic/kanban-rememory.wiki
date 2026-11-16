**Let Remy tap you on the shoulder.**

You don't need to stare at the chat while the agent works. Remy is KR's optional Telegram notifier. It sends two kinds of alerts:

| Alert | Meaning |
| --- | --- |
| **Action required** | The agent needs a decision, access, a manual action or publication approval. |
| **Work completed** | The agreed delivery has been verified. |

Each alert names the project, Card and chat to return to. Answer in that original chat. A Telegram reply is not an instruction or an approval.

## Set it up privately

Follow the [full Telegram setup guide](https://github.com/leclerefrederic/kanban-rememory/blob/main/kanban-rememory/documentation/telegram-setup.md). From the repository root, launch the setup yourself in an interactive Terminal:

```sh
python3 kanban-rememory/orchestrator/tools/telegram.py
```

The guide includes PowerShell instructions using `py -3` on Windows.

The setup prompts for your bot token with hidden input. Enter it there, **never in the agent chat, command arguments or repository**. Open the bot shown by setup, send the fresh `/setup_...` code, confirm the detected recipient and check that the test message arrived.

Setup is complete when the test arrives and the terminal says **`Configuration saved`**. The bot doesn't need to reply to the setup code itself.

## Check the connection

```sh
python3 kanban-rememory/orchestrator/tools/telegram.py status
python3 kanban-rememory/orchestrator/tools/telegram.py test --send
```

The second command sends a test message. Configuration is outside the repository and shared by KR projects under the same operating-system account. The token is stored in a local file protected by filesystem permissions, not in the system credential manager.

## If an alert doesn't arrive

Check the displayed bot and send the exact fresh setup code. A webhook or another process consuming that bot's messages can interfere with setup; the tool doesn't remove webhooks or discard updates for you. A dedicated bot can avoid that conflict.

If delivery is reported as uncertain, look in Telegram before retrying. Two identical nudges don't make a better nudge.

An alert grants no permission. The original chat remains where decisions happen.

[Troubleshooting](https://github.com/leclerefrederic/kanban-rememory/wiki/Troubleshooting) · [Permissions and publishing](https://github.com/leclerefrederic/kanban-rememory/wiki/Permissions-and-publishing)
