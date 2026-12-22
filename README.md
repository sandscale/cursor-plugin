# Sandscale for Cursor

Sandscale gives every coding agent its own machine. This Cursor plugin connects Cursor to the Sandscale remote MCP server, so the agent can start, run and stop isolated Firecracker microVM sandboxes and manage workspaces while signed in as you. It adds one always-on rule that says when to move heavy or risky work (full builds, whole test suites, installs, Docker, untrusted code, long jobs) to a Sandscale box, 17 skills, 9 commands and the `sandscale-runner` subagent.

## Install

Install it as a local plugin:

```bash
git clone https://github.com/sandscale/cursor-plugin ~/.cursor/plugins/local/sandscale
```

Restart Cursor. Cursor asks you to sign in to Sandscale the first time the agent uses the `sandscale` MCP server (or open Cursor's MCP settings and choose Connect on `sandscale`). To update, run `git -C ~/.cursor/plugins/local/sandscale pull` and restart Cursor.

Only want the MCP server, without the rule, skills and commands? Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sandscale": {
      "url": "https://mcp.sandscale.dev/mcp"
    }
  }
}
```

## What is in it

- `.cursor-plugin/plugin.json`: the plugin manifest.
- `mcp.json`: the hosted MCP server `https://mcp.sandscale.dev/mcp` (OAuth, no key in any file).
- `rules/sandscale.mdc`: the always-on rule.
- `skills/`: run tests in a sandbox, batch runs, fork and try, safe installs, secrets in Vault, preview ports, git connections, builds, untrusted code, browser, desktop, long runs, snapshots, workspaces, regions, object storage and the basics.
- `commands/`: `/sandscale-test`, `/sandscale-try`, `/sandscale-preview`, `/sandscale-batch`, `/sandscale-cleanup`, `/sandscale-stop-all`, `/sandscale-run`, `/sandscale-shell`, `/sandscale-status`.
- `agents/sandscale-runner.md`: owns one box for one task and stops it at the end.

## What it costs

Sandscale counts awake vCPU-hours: a sandbox's vCPUs times the hours it runs. The Free plan needs no card. Paused time is free and stopping a sandbox ends the count.

## Data

This plugin contains Markdown and JSON only. It runs no code on your computer and adds no hooks. When the agent calls a Sandscale tool, the request goes to `mcp.sandscale.dev` and runs as you, with your plan and permissions. Every limit and permission is decided by the server.

## Links

- Docs: https://sandscale.dev/docs/guides/connect-claude-chatgpt
- Product: https://sandscale.dev/sandboxes/mcp
- Sign up: https://cloud.sandscale.dev/auth/signup
- Support: https://sandscale.dev/support
- Privacy: https://sandscale.dev/privacy
- Terms: https://sandscale.dev/terms
- Other agents: Claude Code and Codex use [sandscale/plugins](https://github.com/sandscale/plugins), Gemini CLI uses [sandscale/gemini-cli-sandscale](https://github.com/sandscale/gemini-cli-sandscale), and [sandscale/agent-rules](https://github.com/sandscale/agent-rules) has the rules and MCP configuration for OpenCode, Cline, Goose, GitHub Copilot, VS Code, VSCodium, Windsurf, Kiro and Antigravity.

## License

This plugin is released under the MIT License. It is generated from Sandscale's plugin source; changes made here directly are replaced by the next release. Sandscale the product is a service of Sandscale, Inc.; using it is covered by the [Sandscale terms](https://sandscale.dev/terms).
