---
name: decodo
description: >-
  Scrape websites and extract structured web data with Decodo — search the web, map a
  site's URLs, crawl a whole site or section, pull product data from Amazon, Walmart, Target,
  and collect posts from TikTok, YouTube and more. Decodo handles JavaScript rendering,
  anti-bot/CAPTCHA, proxy rotation, and geo-targeting (125M+ IPs, 195+ locations). Reach for
  this skill whenever a plain fetch is blocked or returns junk, when a page needs JS to render,
  or when the user wants search results, a list of a site's pages, many pages of one site,
  e-commerce data, SERP data, or social media data — instead of curl, requests, BeautifulSoup,
  Playwright, Puppeteer, or a hand-written crawler. Don't use for pages a plain fetch already
  returns, for local files or localhost and private-network URLs, or for Decodo setup and status
  checks (use /decodo-setup and /decodo-status).
license: MIT
---

# Decodo web scraping

Decodo is a web scraping API that returns clean web data without you managing proxies,
browsers, or anti-bot logic. This skill teaches you to reach for it through the **`decodo`
CLI** (full target surface), the **hosted MCP server** (zero-install, ships with this plugin),
or the **raw HTTP API** (fallback). Read **Choosing a surface** before you run anything — the
two main lanes overlap, and which one you pick is decided by the task, not by habit.

## When to use Decodo

Use Decodo instead of `curl` / `requests` / `BeautifulSoup` / Playwright when the task is:

- Fetching a page that is JS-heavy, geo-restricted, rate-limited, or behind anti-bot/CAPTCHA.
- A plain fetch returned a 403/429/empty body/CAPTCHA challenge.
- Web search results (Google or Bing SERP).
- Listing the pages of a site (map) or fetching many pages of one site or section (crawl).
- E-commerce data (Amazon, Walmart, Target product/search pages).
- Social media data (TikTok, YouTube).
- A screenshot of a rendered page.

If a basic `fetch`/`curl` clearly works and none of the above apply, you don't need Decodo.

That judgement is made **before** you start, on the nature of the task. It is not a fallback:
once you have decided the task needs Decodo, a Decodo failure never converts it into a
`curl`-able task. See **On failure, stop — do not substitute**.

## On failure, stop — do not substitute

If Decodo fails for a reason the user can fix — **exit 3 (auth) above all** — stop and tell
them what you need. Do not route around it. Specifically, never:

- Fetch the target site directly with `curl`, `requests`, `fetch`, Playwright, or a spoofed
  `User-Agent`. The task needed Decodo a moment ago and still does; a raw fetch of an
  anti-bot-protected page returns blocked HTML, a CAPTCHA page, or partial markup, and
  scraping a price out of that is worse than no answer because it looks like an answer.
- Switch to a different scraping provider or a sibling skill for the same request.
- Answer from memory or training data as though it were live data.

Getting *something* back is not success. An auth failure is a 15-second fix for the user and
an unfixable data-quality problem for you. Ask, then continue.

## Setup (do this first, in order)

Pick the lowest-friction path that works.

### 1. Check whether the CLI is already usable

`npx` downloads `@decodo/cli` from npm the first time it runs, and `npm install -g` installs it.
The CLI needs Node 22 or newer. Ask the user before the first download or install in a session.

```bash
decodo whoami          # what auth is CONFIGURED — does not check that it works
# or, with nothing installed:
npx -y @decodo/cli@3 whoami
```

Always pin the major version (`@decodo/cli@3`), never a bare `@decodo/cli` or `@latest`.

- Exit 0 with a token printed → a token is *configured*. That is all it means. Do not tell the
  user Decodo is "authenticated" or "set up" on this basis — you do not know that yet. Skip to
  **Usage**; the first real command is the auth test.
- Exit 3 (`No API key or auth token found.`) → continue to step 2.
- `decodo: command not found` → use `npx -y @decodo/cli@3 ...` for everything, or install (step 3).

`whoami` prints the active source and a masked token and makes **no network call**, so an
expired or invalid token still exits **0**. Never read an exit-0 `whoami` as "authenticated".
To confirm a token actually works, run the real command and handle exit 3.

### 2. Authenticate

The user needs a Web Data API **key** (or, on older plans, a basic auth token) from
<https://dashboard.decodo.com/web-data/playground> (free account = up to 10K requests, no card).

A basic auth token works for `scrape`, `screenshot` and target commands, but `search`, `map` and
`crawl` need an API key and reject a basic token with exit code `3`. `decodo whoami` prints
`api key:` or `token:` so you can tell which one is set. If the user only has a basic token and
asks for search, map or crawl, tell them they need an API key from the dashboard.

**The user authenticates in their own terminal, outside this session. You never handle the
credential.** Tell them to run one of these and enter the key at the hidden prompt:

```bash
decodo setup              # validates against the API, saves only on success
# without a global install:
npx @decodo/cli@3 setup
```

It saves to the CLI config, which your shell reads too. Then retry the command.

- Never ask for a key or token in chat, and never use one pasted there: chat goes into the model
  context and session transcripts. If one is pasted, say it should be replaced in the dashboard
  and point back at `decodo setup`.
- Never put a credential in a command you run (`decodo setup --token ...`, `--token`,
  `export DECODO_AUTH_TOKEN=...`): it lands in tool-call logs, shell history and process
  arguments.
- Never run `decodo setup` yourself; its prompt is interactive and is the user's step. The CLI's
  auth errors include a hint to run `decodo setup`. Relay it to the user.
- Never `cat`, read, or print the token from a config file (e.g. `~/.config/decodo/config.json`)
  or the environment to work around missing auth.

Token precedence: `--token` flag → `DECODO_AUTH_TOKEN` env → saved config. So a stale exported
variable beats what `decodo setup` saved: if exit 3 persists and `decodo whoami` prints
`source: env`, tell the user to fix or unset it.

### 3. Install for repeat use (optional)

```bash
npm install -g @decodo/cli@3   # any platform with Node 22+
```

`npx -y @decodo/cli@3 <command>` works without a global install. Ask before either, as in step 1.

## Choosing a surface

Three surfaces, one credential. This plugin ships two of them — the MCP server (`mcp_config.json`) and this
CLI skill — so **both may be live at once**. When they are, decide by the task, in this order:

1. **Decodo MCP tools are in your tool list** (`scrape_as_markdown`, `search`, `map`, …) **and
   the task is a plain scrape, a search, or a map** → call the MCP tool. Fewer steps, no
   install, no token plumbing. This plugin enables the `web,search` toolsets only.
2. **A crawl, and a shell is available → the `decodo` CLI**, even when the MCP crawl tools are
   listed. `decodo crawl ... -o pages.ndjson` keeps the pages on disk so you read only the slices
   you need; MCP `crawl_results` returns up to ~50 KB per call straight into your context. With
   no shell, use the MCP crawl tools (see **Search, map and crawl over MCP**).
3. **Otherwise → the `decodo` CLI.** It covers the full target surface (every target,
   generated from the API schema at runtime) regardless of which MCP toolsets are enabled.
   Required for anything MCP cannot do: a target outside the enabled toolsets (Amazon, Walmart,
   Target, TikTok, YouTube when only `web,search` is on), writing binary output to a
   file (`screenshot -o`), batching many URLs, or piping into `jq`/a script. The rest of this
   skill assumes this lane.
4. **No shell and no MCP** (Claude Desktop, claude.ai, an MCP-only client not yet configured) →
   set up MCP from [`references/mcp-setup.md`](references/mcp-setup.md), or call the **raw HTTP
   API** with `curl` — recipes in [`references/api-curl.md`](references/api-curl.md). That means
   `curl` against Decodo's API (`https://data.decodo.com/v1/...` with an API key, or
   `https://scraper-api.decodo.com/v2/scrape` with a basic auth token). It is never permission to `curl` the target site directly; all three surfaces are
   Decodo.

Do not run the same request through both lanes to compare them — it bills twice.

If an MCP call fails on auth, the fix is the plugin variable `DECODO_AUTH_TOKEN`, not
`decodo setup`. The user sets it in Antigravity's plugin setup dialog: the `/plugin` menu in
the interactive `agy` CLI, or Customizations → Installed → Decodo in the app. The CLI and the MCP
server read their tokens from different places; see **Setup** above for the CLI's precedence.

The server verifies the credential when a client connects and caches the result for a few
minutes. A wrong token, or the literal placeholder `Bearer ${DECODO_AUTH_TOKEN}`, fails at
connect: Antigravity shows an auth error on the Decodo server or offers a sign-in, and lists no
Decodo tools. Listed tools are still not proof of auth: when the server cannot verify the
credential it lets the request through, and a key revoked mid-session keeps connecting while the
cached result lasts or until a tool call fails with it. A call can then fail with
`Scraper API request failed (401): Authentication failed.` Treat either one as an unset or wrong
token and tell the user to fix the plugin variable; do not fall back to the CLI silently, and
never fall back to fetching the target site directly.

## Usage (CLI)

### Core commands

```bash
decodo scrape https://example.com                  # markdown by default
decodo scrape https://example.com --country US     # geo-target the request
decodo search "best web scraping api" | jq -r '(.search_results // .organic)[].link'   # web search, JSON
decodo search "query" --geo DE --locale de-DE --page 2           # geo, locale, next page
decodo map https://example.com --limit 100                       # site URLs, one per line
decodo screenshot https://example.com -o shot.png                # PNG must go to a file
```

`search` always returns parsed JSON (the result list under `search_results` or `organic`,
whichever the response carries, plus `top_stories`, `people_also_ask`, …) and takes
only `--geo`, `--locale`, `--page`, `--pretty` and `-o`. It has no `--engine`, `--limit` or
`--parse` (CLI 2.0+ rejects them with exit `2`). For a specific engine or its full SERP, use the
`google-search` or `bing-search` target (below), e.g. `decodo bing-search "query" --geo DE --parse`.

### Search, map and crawl a site

`search`, `map` and `crawl` run on the Data API and need an **API key** (see Setup step 2).

**Map first.** `map` lists a site's URLs without fetching them: cheap, fast, small output.
Use it to see what exists, then either `scrape` the few pages you need or crawl a scoped
section. Don't crawl a whole site to find one page.

```bash
decodo map https://docs.example.com --limit 200 -o urls.txt
wc -l urls.txt; grep -i pricing urls.txt | head
decodo map https://example.com --select-paths "^/blog/" --exclude-paths "^/blog/tag/" --limit 100
```

**Scope every crawl.** Always pass `--limit`, and narrow with `--select-paths` /
`--exclude-paths` (regular expressions matched against the URL path, not globs; repeatable) or
`--max-depth`. Unscoped crawls are slow and burn requests.

**Confirm before a multi-page crawl.** Every crawled page is a billed request. Before
`decodo crawl` or MCP `crawl_start`, tell the user the start URL, the path filters and the page
limit (`--limit`, or `limit` on `crawl_start`) you will use, and wait for their go-ahead. A
request that already names the scope and the page count is that go-ahead; anything you had to
pick yourself needs a yes first.

| Flag (map and crawl) | Effect |
| --- | --- |
| `--limit <n>` | Max pages. Always set it |
| `--select-paths <regex>` | Only URLs whose path matches, e.g. `"^/docs/"`. Repeatable |
| `--exclude-paths <regex>` | Skip URLs whose path matches. Repeatable |
| `--sitemap include\|only\|skip` | Use the sitemap with page links, only it, or ignore it |
| `--domain-filter domain\|subdomain\|all` | Which hosts to follow |
| `--geo`, `--locale` | Geo-target the requests |
| `--max-depth <n>` | Crawl only: link depth from the start URL |
| `--max-duration <s>` | Crawl only: stop the crawl after this many seconds |
| `--content-format markdown\|html` | Crawl only: page content format |
| `--js-rendering` | Map only: render JS while discovering links |

**Start crawls async, collect later.** `decodo crawl <url>` returns at once and prints only the
crawl id. Keep working, then collect the pages with `crawl results --wait`, which polls until
the crawl finishes:

```bash
id=$(decodo crawl https://docs.example.com --select-paths "^/docs/" --limit 50)
# ... other work ...
decodo crawl status "$id"                                 # discovered/completed/failed, status
decodo crawl results "$id" --wait --progress -o pages.ndjson
decodo crawl cancel "$id"                                 # stop early; crawled pages stay readable
```

For a small crawl you'll wait on anyway, start and collect in one call:
`decodo crawl <url> --limit 20 --wait -o pages.ndjson` (the id goes to stderr).
`--wait` polls every `--poll-interval` seconds (default 5) and gives up after `--timeout`
seconds (default 3600, exit `6`); the crawl keeps running until you cancel it.
`truncated`/`cancelled` crawls print a warning; a `faulted` crawl writes its pages, then exits `7`.

**Never print crawl output into your context.** Always write it to a file with `-o`, then read
it in slices. Each NDJSON line is one page: `url`, `depth`, `status`, `content`, …

```bash
wc -l pages.ndjson                                        # how many pages
jq -r '[.status, .url] | @tsv' pages.ndjson | head -50    # page list, no content
jq -r 'select(.url | test("/pricing")) | .content' pages.ndjson | head -c 4000
jq -r 'select(.content_error) | .url' pages.ndjson        # pages that failed
decodo crawl results "$id" --no-content -o index.ndjson   # metadata only, no content
```

Don't `cat` the file, and don't `head -n` it either: one line can hold a whole page.

### Discover targets — don't guess

Target subcommands are generated from the live API schema, so **list and introspect them**
rather than memorizing them:

```bash
decodo targets                 # all targets, grouped (e.g. google-search, amazon-product, tiktok-post)
decodo google-search --help    # exact flags for a target (--parse, --geo, ...)
decodo amazon-product --help
```

**Prefer a dedicated target** (`amazon-product`, `youtube-metadata`, …) over a generic
`scrape <url>` when one exists — it returns parsed, cleaner data and avoids guesswork. Check
`decodo targets` first.

Then call a target directly:

```bash
decodo google-search "query" --parse        # structured JSON instead of raw SERP
decodo amazon-product B09H74FXNW --parse
decodo universal https://example.com         # generic target with the most flags — see --help
```

## Output handling (important for piping)

By default a command prints the first result's `content` (markdown for `scrape`, parsed
JSON for targets called with `--parse`). These modifiers apply to `scrape` and target commands.
`search`, `map` and `crawl` support a subset; check `decodo <command> --help`.

| Flag | Effect |
| --- | --- |
| `--parse` | Structured JSON for targets that support it — **only on target commands** (e.g. `google-search`), not on `scrape`/`search`. Check `--help`. |
| `--full` | Emit the full API response envelope (status, headers, task id, all results) |
| `--format ndjson` | One JSON object per result — best for streaming into `jq` |
| `--pretty` | Indented JSON |
| `-o, --output <path>` | Write to a file instead of stdout. Screenshots always write to a file (never stdout); `-o` sets the path, otherwise it defaults to `<host>.png` |
| `-v, --verbose` | Debug logs to **stderr** (stdout stays clean data) |

The parsed JSON shape is target-specific. Pipe to `jq 'keys'` (then drill down, e.g.
`jq '.results | keys'`) to discover the structure before writing a deeper query.

**Keep context small.** Pipe straight to `jq` and select only the fields you need; make one
request and extract from it. Don't dump raw, `--pretty`, or `--full` payloads just to "inspect"
— use `jq 'keys'`. `--full` includes the response envelope (large headers/cookies), so use it
only when you actually need status/headers.

```bash
# Parsed SERP → organic result titles (use a target command for --parse, not `search`)
decodo google-search "rust web scraping" --parse | jq -r '.results.results.organic[].title'

# Extract a field from a scraped JSON page (inspect with `jq keys` first if unsure)
decodo universal https://ip.decodo.com/json --no-markdown | jq -r '.proxy.ip'

# Stream results as NDJSON; each record nests the parsed payload under `.content`
decodo google-search "rust" --parse --format ndjson --full | jq -c '.content.results.results.organic'
```

stdout is data; logs and errors go to stderr — pipes stay clean.

## Exit codes (use these to self-correct)

| Code | Meaning | What to do |
| --- | --- | --- |
| 0 | Success | — |
| 1 | Generic error | Read stderr |
| 2 | Usage error (bad flags) | Re-check `--help` |
| 3 | Auth error | Key or token missing/rejected (`No API key or auth token found.`, `Invalid credentials`, `Incorrect username or password`), or a basic token on `search`/`map`/`crawl` → redo **Setup step 2** (with an API key for those three) |
| 4 | Validation error | Fix the argument/flag the message names |
| 5 | Rate limited | Back off and retry; reduce concurrency |
| 6 | Timeout | Retry with backoff |
| 7 | Network/server error, or a `faulted` crawl | Retry with backoff |

## Search, map and crawl over MCP

The plugin's MCP server has the same Data API tools in its default toolsets (`search` in
`search`; `map` and the crawl tools in `web`). They also need an API key, not a basic token.

- `search` — web search; `limit` caps the result list (10 by default).
- `map`: site URLs as a JSON list; `limit` defaults to 10, so set it and narrow with
  `select_paths` / `exclude_paths` (regular expressions, e.g. `^/blog/`). Then
  `scrape_as_markdown` only the pages you need.
- Crawl is async, in four tools. Prefer the CLI when you have a shell (see **Choosing a
  surface**); use these when you don't:
  1. `crawl_start` with `url`, a `limit` and path filters, once the user has confirmed the scope
     and limit (see **Confirm before a multi-page crawl**) → returns `crawl_id` at once.
  2. `crawl_status` with `crawl_id` → poll every 10–30 s, doing other work in between,
     until `status` is no longer `pending`.
  3. `crawl_results` with `crawl_id` → about 50 KB per call. Pass `nextCursor` back as `cursor`
     until it is missing. A long page is split across calls; `contentPart` gives the range.
  4. `crawl_cancel` with `crawl_id` → stop early; pages crawled so far stay readable.

Read one `crawl_results` page at a time and keep only what the task needs, rather than
collecting every page before you start.

## Raw API fallback (no CLI, no MCP)

```bash
curl -s https://data.decodo.com/v1/scrape \
  -H "Authorization: Bearer $DECODO_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-integration: antigravity-plugin" \
  -d '{"target":"universal","url":"https://example.com","markdown":true}'
```

That is the API key form. On older plans with a basic auth token, post to
`https://scraper-api.decodo.com/v2/scrape` with `-H "Authorization: Basic $DECODO_AUTH_TOKEN"`
instead. More recipes (parsed SERP, screenshots, target names, response shape) in
[`references/api-curl.md`](references/api-curl.md). Prefer the CLI or MCP when available.

## Links

- CLI: <https://github.com/Decodo/cli> · `@decodo/cli` on npm
- MCP server: <https://github.com/Decodo/mcp-server> · hosted at `https://mcp.decodo.com/mcp`
- Dashboard / API key / free tier: <https://dashboard.decodo.com/web-data/playground>
