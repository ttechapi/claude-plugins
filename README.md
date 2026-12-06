# TTech API for Claude Code

A Claude Code plugin marketplace from TTech API.

| Plugin | What it does |
| --- | --- |
| [`ttech`](plugins/ttech) | Connects the TTech API server (YouTube, stock market, movie and quote data) and adds a YouTube research skill |

## Install

In your shell:

```sh
claude plugin marketplace add ttechapi/claude-plugins
claude plugin install ttech@ttech
```

Or, inside a Claude Code session (v2.1.275 or later): `/plugin install ttech --marketplace ttechapi/claude-plugins`

Then start Claude Code, run `/mcp`, choose the `ttech` server and sign in with your TTech account.

## Without the plugin

To add only the server, without the skills:

```sh
claude mcp add --transport http ttech https://mcp.ttechapi.com/mcp
```

Then run `/mcp` in Claude Code and sign in.

## Credits

Each tool call spends credits from your TTech balance. Sign-in uses OAuth, and no API key goes into any file.

## Links

- Documentation: https://ttechapi.com/ai-agents
- Privacy policy: https://ttechapi.com/privacy
- Terms: https://ttechapi.com/terms
- Support: hello@ttechapi.com
