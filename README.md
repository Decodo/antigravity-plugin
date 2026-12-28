# Decodo plugin for Antigravity

Antigravity plugin for [Decodo](https://decodo.com) — web scraping, SERP, and e-commerce data for
AI agents. Decodo handles JavaScript rendering, anti-bot and CAPTCHA, proxy rotation, and
geo-targeting across 125M+ IPs in 195+ locations.

## What's included

| Component | Description |
| --- | --- |
| `decodo` skill | When to reach for Decodo, which target to pick, and how to handle output |
| MCP server | Hosted Decodo tools (`web`, `search` toolsets) — no install, no shell |
| `/decodo-setup`, `/decodo-status` | Get an API key in place; see which surfaces are live |
| recovery rule | Handles MCP auth failures and CLI install/`PATH`/auth errors |

## Install

```bash
agy plugin install https://github.com/Decodo/antigravity-plugin
```

Setup needs an API key or auth token (`DECODO_AUTH_TOKEN`) from the
[Decodo Playground](https://dashboard.decodo.com/web-data/playground). The plugin installs
disabled until it is set: open `/plugin` in `agy` (or Customizations → Installed in the app), turn
Decodo on and paste the key. Or run `/decodo-setup` and let the agent walk you through it. A
wrong key fails at connect: the Decodo MCP server shows an auth error or offers a sign-in, and
no Decodo tools are listed. Fix the key in `/plugin`.

The key you paste in `/plugin` only reaches the hosted MCP server. The skill uses the `decodo` CLI
for targets outside the MCP toolsets (Amazon, Walmart, YouTube) and for crawls, which it writes
to a file. The CLI keeps its own credential. Give it the same key once, in your own terminal
(needs Node 22 or newer):

```bash
npx @decodo/cli@3 setup   # paste the key at the hidden prompt; saved for every session
```

`setup` validates the key against the API before saving it. `npx @decodo/cli@3 whoami` shows the
credential the CLI will use: an exported `DECODO_AUTH_TOKEN` wins over the saved one. The agent
never asks for the key in chat and never runs `setup` for you: skip it and the agent stops and
points you back here the first time it needs the CLI.

## Example workflows

Ask in plain language. The agent picks the MCP tool or the `decodo` CLI command for you.

| Ask | What runs | You get |
| --- | --- | --- |
| "What are the top 5 Google results for web scraping api?" | MCP `search` | Parsed results: title, URL and snippet |
| "Scrape decodo.com and summarise what they sell." | MCP `scrape_as_markdown` | The rendered page as markdown, then a summary |
| "Map help.decodo.com, find the Web Data API scrape quick start and summarise it." | MCP `map`, then `scrape_as_markdown` | The matching URLs, then a summary of that page |

Those three run on the MCP server alone. These two go through the `decodo` CLI, which needs its
own key (see Install): Amazon is outside the MCP toolsets (`web`, `search`), and a crawl writes
its pages to a file instead of into the agent's context.

| Ask | What runs | You get |
| --- | --- | --- |
| "Get the price and rating for Amazon ASIN B09H74FXNW." | CLI `decodo amazon-product` | Parsed product JSON: title, price, rating, availability |
| "Crawl the blog on example.com and give me each post's title and date." | CLI `decodo crawl --wait`, after you confirm the scope and page limit | One record per page, as NDJSON |

Search, map and crawl need an API key; a basic auth token works for the rest. Every request is
billed, so the agent doesn't run the same request through both MCP and the CLI, and it confirms
scope and page limit before a multi-page crawl unless your request already gives them.
`/decodo-setup` checks the key with a probe that is not billed.

## Contributing

See [`CONTRIBUTING.md`](https://github.com/Decodo/antigravity-plugin/blob/main/CONTRIBUTING.md)
for repository layout, validation and installing from a clone.

## License

MIT
