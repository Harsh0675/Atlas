# Atlas

A project by [Harsh Nagar](https://github.com/Harsh0675).

Atlas is a self-improving AI agent you can run in your terminal or talk to from chat
apps. It keeps memory across sessions, creates and reuses skills, runs scheduled tasks
and can delegate work to subagents.

## Features

- Interactive terminal chat with slash commands and streaming tool output
- Telegram, Discord, Slack, WhatsApp and Signal through one gateway
- Persistent memory, searchable session history and reusable skills
- Built-in scheduler for recurring tasks
- Works with many model providers, including your own endpoint

## Run from source

Needs Python 3.14 and [uv](https://docs.astral.sh/uv/).

```sh
uv sync --locked
uv run atlas setup     # choose a model provider and enter your key
uv run atlas           # start chatting
```

| Command | What it does |
|---|---|
| `atlas` | Interactive chat |
| `atlas model` | Choose the model and provider |
| `atlas gateway` | Connect chat apps |
| `atlas doctor` | Check the setup |

Settings and data live in `~/.atlas` (`%LOCALAPPDATA%\atlas` on Windows). If
`HERMES_HOME` is set in your environment, Atlas uses that folder instead.

## Status

- `atlas update` and `atlas uninstall` are turned off. Update with git; uninstall by
  deleting the code folder and data folder.
- Run Atlas from source. The desktop and mobile apps and installer scripts are not
  supported.
- The full test suite has not been run.

## License

MIT. See [LICENSE](LICENSE) for the license text and copyright notices.
