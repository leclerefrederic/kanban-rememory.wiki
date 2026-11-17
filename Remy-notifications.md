**Let Remy tap you on the shoulder.**

You don't need to stare at the chat while the agent works. Remy is KR's optional notifier for Slack and Telegram. It sends two kinds of alerts.

| Alert | Meaning |
| --- | --- |
| **Action required** | The agent needs a decision, access, a manual action or publication approval. |
| **Work completed** | The agreed delivery has been verified. |

Each alert names the project, Card and chat to return to. Answer in that original chat.

## Set up a destination

Run these commands in an interactive terminal at the repository root. On Windows, use `py -3` in place of `python3`.

**Slack.** Create an app with an incoming webhook for your chosen channel. Run setup and paste the webhook URL at the hidden prompt. Check that the test reaches the channel. [Slack setup guide](https://github.com/leclerefrederic/kanban-rememory/blob/main/kanban-rememory/documentation/slack-setup.md)

```sh
python3 kanban-rememory/orchestrator/tools/notifications.py setup-slack
python3 kanban-rememory/orchestrator/tools/notifications.py test --service slack --send
```

**Telegram.** Have your bot token ready. Run setup, open the bot it shows, send the fresh `/setup_...` code, and confirm the recipient and test receipt. [Telegram setup guide](https://github.com/leclerefrederic/kanban-rememory/blob/main/kanban-rememory/documentation/telegram-setup.md)

```sh
python3 kanban-rememory/orchestrator/tools/notifications.py setup
python3 kanban-rememory/orchestrator/tools/notifications.py test --service telegram --send
```

The setup commands collect credentials through hidden input and store them in private files outside the repository. Keep the webhook URL and bot token out of the chat, command arguments and Git.

## Choose where this repository sends alerts

In the root `kanban-rememory.json`, set `configured` to `true` after testing a destination. Set `active` to `true` to send automatic alerts there. Here's a `notifications` entry for a repository that uses both services.

```json
{
  "notifications": {
    "slack": {"configured": true, "active": true},
    "telegram": {"configured": true, "active": true}
  }
}
```

Set either `active` flag to `false` to pause that service and keep its credentials. Fresh installations start with both services inactive. Upgraded repositories with no `notifications` entry keep using an existing local Telegram setup until you add the entry.

```sh
python3 kanban-rememory/orchestrator/tools/notifications.py status
python3 kanban-rememory/orchestrator/tools/notifications.py test --send
```

`status` shows the repository flags and whether local configuration files are present. The second command sends a test to each active destination. Use `--service slack` or `--service telegram` to test one destination explicitly, including while its automatic alerts are paused.

## If an alert doesn't arrive

Check the destination's flags and run its individual test. If delivery is uncertain, inspect that destination before asking for a retry. Two identical nudges don't make a better nudge.

[Troubleshooting](https://github.com/leclerefrederic/kanban-rememory/wiki/Troubleshooting) · [Permissions and publishing](https://github.com/leclerefrederic/kanban-rememory/wiki/Permissions-and-publishing)
