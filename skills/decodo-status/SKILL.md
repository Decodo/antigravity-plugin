---
name: decodo-status
description: Report which Decodo surfaces are live in this session (MCP tools, CLI version and auth, enabled toolsets) without scraping anything. Run only when the user invokes /decodo-status. Don't use for scraping, setup, or non-Decodo checks.
disable-model-invocation: true
license: MIT
---

# Decodo status

Diagnose, do not fix. Report what is true, then name the single next step if something is off.

## MCP lane

Check your own tool list for Decodo tools. Report:

- **Tools present?** yes / no
- **Which ones**, and therefore which toolsets are enabled. The plugin ships `web,search`.
  - `scrape_as_markdown`, `screenshot`, `map`, `crawl_*` → `web`
  - `search`, `google_search`, `google_ads`, `google_lens`, `google_travel_hotels`,
    `bing_search` → `search`
  - `amazon_*`, `walmart_*`, `target_*`, `tiktok_shop_*` → `ecommerce`
  - `tiktok_post`, `youtube_*` → `social_media`
  - `chatgpt`, `google_ai_mode` → `ai`

  The hosted server hides some of these, so a toolset can be on with fewer tools than listed.

Do not call a tool just to test it: that is /decodo-setup's job, and it uses the free probe.
Presence in the tool list is the check.

**No Decodo tools at all** usually means the plugin is still disabled: Antigravity keeps it off
until `DECODO_AUTH_TOKEN` is filled in. Check with:

```bash
agy plugin list 2>&1
```

**Plugin enabled, but the Decodo server shows an auth error or a sign-in prompt and no tools**
means a wrong or unset `DECODO_AUTH_TOKEN`. The server verifies the credential when a client
connects and answers 401 to a wrong token or to the literal `Bearer ${DECODO_AUTH_TOKEN}`
placeholder.

**Listed tools are not proof of auth.** When the server cannot verify the credential it lets the
request through, and it caches an accepted result for a few minutes, so a tool call can still
fail with:

```
Scraper API request failed (401): Authentication failed.
```

So report listed tools as "connected, token not tested by a call", and if the user has seen
`Authentication failed.`, treat it as a wrong or unset `DECODO_AUTH_TOKEN`, not as a Decodo
outage.

## CLI lane

The `npx` branch downloads the package from npm. If `decodo` is not on `PATH`, ask the user
before running it; if they decline, report the CLI as "not installed".

```bash
if command -v decodo >/dev/null 2>&1; then
  decodo --version 2>&1; decodo whoami 2>&1
else
  npx -y @decodo/cli@3 --version 2>&1; npx -y @decodo/cli@3 whoami 2>&1
fi
```

Report version and auth source. Things to state plainly rather than paper over:

- **`whoami` does not validate.** It reads local config, makes no network call, and exits 0 on a
  token the API would reject. Report it as "a token is configured", never as "authenticated".
- **Version below 1.0.0** → flag it. 0.x stored config in a different directory and has no
  migration, so an upgrade looks like lost auth.
- **Version below 2.0.0** → flag it. It has no `map` or `crawl`, and its `search` flags differ
  from the skill's; `npm install -g @decodo/cli@3` or `npx -y @decodo/cli@3` gets a supported
  version.

Exit 3 means no usable credential (`No API key or auth token found.`) or a rejected one
(`Invalid credentials` for an API key, `Incorrect username or password` for a basic auth token).

## Report

Give the user a short table — surface, state, next step — and nothing else:

| Surface | State |
|---|---|
| MCP | tools present, toolsets `web,search` |
| CLI | v3.0.0, API key configured (unvalidated) |

If both lanes are live, say so and note that plain scrape, search and map will go through MCP while
crawls and everything else go through the CLI. If neither is, point at `/decodo-setup`.

Never print, echo, or partially reveal the token, even masked output copied from `whoami`.
