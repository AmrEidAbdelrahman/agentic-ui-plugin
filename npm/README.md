# @agentic-ui-dev-tool/bridge

The local bridge between the [Agentic UI](https://github.com/AmrEidAbdelrahman/agentic-ui-dev-tool) Chrome extension and your coding agent: the notes you write on your running app (localhost) go to the agent with their element, source file, screenshot and the page's errors, and its replies and fixes show on the pin.

Use it to connect **Codex, Gemini CLI, Grok, Cursor or GitHub Copilot**. For Claude Code, install the [agentic-ui Claude Code plugin](https://github.com/AmrEidAbdelrahman/agentic-ui-plugin) instead. For the in-app toolbar ([`@agentic-ui-dev-tool/toolbar`](https://www.npmjs.com/package/@agentic-ui-dev-tool/toolbar)), you don't need this package: the toolbar has the bridge inside, and `npx agentic-ui init --agent <name>` connects the agent.

## Connect an agent

In your project's folder:

```sh
npx @agentic-ui-dev-tool/bridge setup codex
```

| Agent | Name | Where setup writes |
|---|---|---|
| Codex | `codex` | `~/.codex/config.toml` |
| Grok | `grok` | `~/.grok/config.toml` |
| Gemini CLI | `gemini` | `~/.gemini/settings.json` |
| Cursor | `cursor` | the project's `.cursor/mcp.json` (run it in the project) |
| GitHub Copilot in VS Code | `copilot` | the project's `.vscode/mcp.json` (run it in the project) |

Setup copies the bridge to `~/.agentic-ui/bin/bridge.mjs`, so the agent starts it quickly and offline. Cursor's and VS Code's files use `${userHome}` and `${workspaceFolder}`, so you can commit them; each teammate runs setup once. Run setup again after updating.

Then:

1. Restart the agent so it starts the `agentic-ui` server.
2. Ask the agent to "pair the extension" (or run `npx @agentic-ui-dev-tool/bridge pair` in the project), and enter the code in the extension's settings, under your localhost site.
3. Annotate your app and click **Send to Codex** (the button is named after the agent). Ask the agent to "fix my UI notes".

These agents pick up notes when asked, with the `list_pending` and `watch` tools: say "keep going" and they watch for more.

Any other MCP client: add a stdio server that runs `node ~/.agentic-ui/bin/bridge.mjs mcp --agent mcp` in the project, after running setup for any agent once.

## Commands

```
agentic-ui-bridge <command> [--root <dir>] [--agent <name>]
```

| Command | Does |
|---|---|
| `setup <agent>` | Connects a coding agent (above). |
| `pair` | Prints a one-time code that pairs the extension (or a dev page's toolbar) with this project. |
| `mcp` | Runs the MCP server for an agent; what the agents' settings run. `--agent` picks the driver. |
| `config` | Prints this project's bridge config, creating it if missing. |
| `stop` | Stops this project's bridge daemon. |

The bridge listens on 127.0.0.1 only, with a token kept in the project's git-ignored `.agentic-ui/` folder.

Source: [agentic-ui-dev-tool](https://github.com/AmrEidAbdelrahman/agentic-ui-dev-tool). MIT licensed.
