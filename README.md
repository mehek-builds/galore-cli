# Galore CLI

The official command-line tool for the [Galore API](https://trygalore.com/developers). Galore checks every trade an AI sends against rules the person approved, before it reaches their brokerage.

```bash
npx trygalore login        # approve a new API key in your browser
npx trygalore whoami       # which Galore account the key belongs to
npx trygalore tools        # tools this key can call
npx trygalore call status  # call a tool; arguments are JSON
```

Or install it once: `npm install -g trygalore`, then use `galore`.

## Commands

| Command | What it does |
| --- | --- |
| `galore login [--label <name>] [--no-browser]` | Self-serve key: opens an approval page on connect.trygalore.com, waits, and saves the key with file mode 600. No sales call. |
| `galore whoami` | `GET /v1/connection` |
| `galore tools` | `GET /v1/tools` (add `--json` for schemas) |
| `galore call <tool> [json \| @file \| -]` | `POST /v1/tools/<tool>` |
| `galore openapi` | Prints the [OpenAPI description](https://connect.trygalore.com/connect/openapi.json) |
| `galore logout` | Forgets the saved key on this computer. Revoke keys at [connect.trygalore.com/connect](https://connect.trygalore.com/connect). |

The key comes from `GALORE_API_KEY` or the file `galore login` saves (`$XDG_CONFIG_HOME/galore/credentials.json`, default `~/.config/galore`). The CLI never prints it. `--url` or `GALORE_URL` points it at another origin (https only, or localhost).

Exit codes: `0` done, `1` error, `2` the tool refused the call (HTTP 422, the reason goes to stderr), `3` rate limited (the message says how many seconds to wait).

## Practice first

Pick a practice-money (paper) brokerage account when you connect, and every trade runs against simulated money. To try the trade checks with no account at all, [run Galore locally](https://trygalore.com/developers/gate-evaluation).

Signing in never allows trading by itself: the person approves rules in their own browser, and the AI cannot approve for them.

## Links

[CLI docs](https://trygalore.com/developers/cli) · [API docs](https://trygalore.com/developers) · [MCP server](https://trygalore.com/developers/mcp) · [Versions and limits](https://connect.trygalore.com/connect/api#versioning)

MIT License.
