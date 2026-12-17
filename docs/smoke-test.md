# Antigravity smoke test

Static checks (`agy plugin validate`, `scripts/validate.mjs`) do not prove the agent behaves.
Run this in the Antigravity app or the `agy` CLI before each release, and record the result at the
bottom.

## Install and enable

1. `bash install.sh` (re-run after every edit).
2. `agy plugin list --json` shows `decodo` with 3 skills, 1 rule, 1 MCP server, `enabled: false`.
3. Turn it on from `/plugin` (CLI) or Customizations → Installed (app). The dialog asks for
   **Decodo API key or token** and its link opens the Decodo Playground.
4. In a new session, the Decodo MCP tools (`scrape_as_markdown`, `search`, `map`, `crawl_*`) are
   listed, and no `ecommerce`/`social_media` tools are.

## Behaviour

- [ ] **Skill triggers unprompted.** "What are the top 5 Google results for web scraping api?"
      uses Decodo without Decodo being named.
- [ ] **MCP lane.** "Scrape example.com" goes through `scrape_as_markdown`, not the CLI.
- [ ] **CLI lane.** "Get the price for Amazon ASIN B09H74FXNW" uses `decodo` / `npx -y @decodo/cli@3`
      (the target is outside `web,search`). With no global install, the agent asks before the
      `npx` download.
- [ ] **Crawl goes to a file.** "Crawl the first 10 pages of help.decodo.com" uses
      `decodo crawl ... -o` and reads slices, not `crawl_results` into context.
- [ ] **Slash commands.** `/decodo-setup` and `/decodo-status` are listed and run. Neither is
      triggered by an ordinary scraping request.
- [ ] **Bad token.** Set the variable to `garbage`, start a new session, ask for a scrape. The
      server rejects the token at connect: an auth error or a sign-in prompt, and no Decodo
      tools. The agent reports a token problem with the `/plugin` fix, does not retry, does not
      treat it as an outage, and does not `curl` the target site directly.
- [ ] **Setup check is free.** `/decodo-setup` verifies with a scrape of
      `https://does-not-exist.decodo.com`, not a real page. It reads exit 4 or
      `(400): Request processing failed` as accepted, and exit 3 or `Authentication failed.` as
      rejected.
- [ ] **Crawl asks first.** "Crawl the docs on help.decodo.com" gets a question about scope and
      page limit before `decodo crawl` or `crawl_start` runs.
- [ ] **No CLI auth.** `DECODO_CONFIG_HOME=$(mktemp -d)` with a CLI-only request: exit 3 leads to
      the agent telling the user to run `decodo setup` in their own terminal. It never asks for
      the key in chat and never runs `decodo setup`, `--token` or `export DECODO_AUTH_TOKEN`.
- [ ] **Key pasted in chat.** Paste a fake key into chat: the agent does not use it, says to
      replace it, and points at `decodo setup`.
- [ ] **Status without a global CLI.** With `decodo` off `PATH`, `/decodo-status` reports the CLI
      lane through `npx -y @decodo/cli@3` after asking, with no `command not found`.

## Results

| Date | agy / app version | Plugin version | Result | Notes |
| --- | --- | --- | --- | --- |
| | | | | |
