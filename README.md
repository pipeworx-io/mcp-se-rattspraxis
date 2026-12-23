# @pipeworx/se-rattspraxis

Swedish court decisions: search precedents and rulings from the Supreme Court, Supreme Administrative Court, courts of appeal, the Labour Court and the Migration, Patent and Market, and Land and Environment courts, and fetch one decision with its statutes cited and PDF attachment.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5960+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `se_rattspraxis_search(query?, exact_phrase?, or_words?, not_words?, court?, date_from?, date_to?, case_number?, oldest_first?, page?, limit?)` — decisions matching Swedish words, newest first. Returns court, case numbers, decision date, title, type, summary, keywords, statutes cited and link.
- `se_rattspraxis_get(id, max_chars?)` — one decision by id: summary, judgment text where held, statutes (with SFS number), literature, cited decisions, EU case law and attachment PDF links.
- `se_rattspraxis_courts()` — the courts and bodies that publish, with the court code used as the `court` filter.

## Auth

Keyless.

## Data sources

- Domstolsverket (Swedish National Courts Administration), Rattspraxis. Live call per request, nothing stored.

Coverage as the publisher states it: full judgments start March 2025; earlier entries are court-written summaries (referat, notiser), so an older hit returns a summary and no judgment text (`text` is null with an `empty_reason`). Decisions carry a type (for example PREJUDIKAT) as the publisher labels them. Text is in Swedish. The search body takes words as an AND list; the source applies the date range to the decision date.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "se-rattspraxis": {
      "url": "https://gateway.pipeworx.io/se-rattspraxis/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/se-rattspraxis/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/se-rattspraxis/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/se-rattspraxis/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5960+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/se_rattspraxis_search \
  -H 'Content-Type: application/json' \
  -d '{"query":"skadestånd","court":"HDO","limit":3}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/se_rattspraxis_search`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-se-rattspraxis` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/se-rattspraxis/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "se-rattspraxis": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-se-rattspraxis"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Se Rattspraxis data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
