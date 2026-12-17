---
trigger: model_decision
description: Recover from a Decodo failure on the MCP server or the decodo CLI. Use on "Authentication failed" from a Decodo MCP tool, a Decodo MCP server that shows an auth error, asks for a sign-in or lists no tools, or a decodo CLI install, PATH, or auth error.
---

# Decodo failure recovery

The MCP server and the `decodo` CLI read the credential from separate stores. Setting one does
not set the other.

- **The Decodo MCP server shows an auth error or a sign-in prompt, lists no tools, or a tool
  call returned `Authentication failed.`**: see **MCP auth recovery**.
- **The `decodo` CLI failed to install, is not on `PATH`, or exits 3**: everything from **CLI
  install** onward.

## MCP auth recovery

Two symptoms, one cause: a missing or wrong `DECODO_AUTH_TOKEN`. The server verifies the
credential when a client connects and caches the result for a few minutes.

- **At connect.** A wrong token, or the literal `Bearer ${DECODO_AUTH_TOKEN}` placeholder, gets
  401 `invalid_token`. Antigravity shows an auth error on the Decodo server or offers a
  sign-in, and lists no Decodo tools.
- **On a tool call.** When the server cannot verify the credential it lets the request through,
  and a key revoked mid-session keeps connecting while the cached result lasts or until a tool
  call fails with it. So the tools can be listed and a call can still fail with:

  ```
  Scraper API request failed (401): Authentication failed.
  ```

Read either one as a credential problem, never as a Decodo outage, and never as a reason to
retry the same call. Match on `Authentication failed.`.

No Decodo tools and no error usually means the plugin is still disabled: Antigravity keeps it
off until `DECODO_AUTH_TOKEN` is filled in. The placeholder case happens when the plugin was
switched on some other way (for example in `config.json`) without the variable.

The fix is the **plugin variable**, not `decodo setup`, also when a sign-in is offered. Tell the
user:

> Start `agy`, open `/plugin`, select Decodo, turn it on and enter your key in the
> **DECODO_AUTH_TOKEN** field, or in the app open Customizations → Installed → Decodo. Then
> start a new session.

You cannot do this for the user: `agy plugin enable decodo` refuses while the variable is unset,
and `/plugin` is interactive. Do not ask for the key in chat: it goes into that dialog and
nowhere else. API keys come from <https://dashboard.decodo.com/web-data/playground> (free
account = up to 10K requests, no card).

**While MCP is unauthenticated, the `decodo` CLI is the working lane** if a shell is available:
it has its own token and covers every target. Fall back to it and say so. Never fall back to
fetching the target site directly with `curl`, `requests`, or a headless browser: see the
substitution ban in the `decodo` skill.

If a Decodo MCP tool you need is missing while others are present, it is outside the enabled
toolsets (`web,search`). Use the CLI for that target.

## CLI install

`npx` needs no global install but downloads `@decodo/cli` from npm on its first run, and
`npm install -g` installs it. Both need Node 22 or newer. Ask the user before the first download
or install in a session.
Always pin the major version (`@decodo/cli@3`), never a bare `@decodo/cli` or `@latest`.

```bash
npx -y @decodo/cli@3 whoami          # no install; every skill command works with this prefix
npm install -g @decodo/cli@3         # only when the user wants a persistent `decodo` command
decodo --version && decodo whoami    # verify the install
```

## Authentication (CLI)

**You never handle the credential.** Chat goes into the model context and the session
transcript; commands you run go into tool-call logs, shell history and process arguments. So:

- Never ask the user to paste a key or token into chat, and never use one that was pasted. If
  it happens, say it is now in the session transcript and should be replaced in the dashboard,
  then point at the steps below.
- Never put a credential in a command you run: no `decodo setup --token ...`, no `--token`, no
  `export DECODO_AUTH_TOKEN=...`.
- Never `cat`, read, or echo it from a config file or the environment.
- Never run `decodo setup` yourself: its prompt is interactive, and typing the credential is
  the user's step.

The user authenticates **in their own terminal, outside this session**:

```bash
decodo setup              # hidden prompt; validates against the API, saves only on success
npx @decodo/cli@3 setup   # the same, without a global install
```

That saves to the CLI config (`~/.config/decodo`), which your shell reads too, so nothing has to
be passed back to you. `export DECODO_AUTH_TOKEN=...` in their shell profile also works, but only
when Antigravity is started from a shell that has it, so prefer `decodo setup`.

Precedence: `--token` → `DECODO_AUTH_TOKEN` → saved config. If exit 3 persists after the user ran
`decodo setup` and `decodo whoami` prints `source: env`, a stale exported variable is winning:
tell the user to fix or unset it.

## Failure recovery (CLI)

### `decodo: command not found` after install

The npm global bin directory is not on `PATH`. Use `npx -y @decodo/cli@3 <command>`, which does
not depend on it; prefer it over debugging. To fix properly, add `$(npm prefix -g)/bin` to `PATH`
(on Windows the prefix itself; `npm bin -g` was removed in npm 9).

### `EACCES` / permission denied during `npm install -g`

Common on managed machines where Node lives in `/usr/local/lib` without sudo.
Do **not** suggest `sudo npm install -g`. Use `npx -y @decodo/cli@3`, which needs no global
install. For a persistent command, the npm prefix can move to a user-owned directory. That
writes `prefix` to `~/.npmrc` and changes where every later `npm install -g` lands, so ask the
user before running it. Not for nvm: nvm is incompatible with a `prefix` setting and its global
installs need no sudo. On Windows the bin directory is the prefix itself, not `<prefix>/bin`.

```bash
mkdir -p "$HOME/.npm-global"
npm config set prefix "$HOME/.npm-global"
export PATH="$HOME/.npm-global/bin:$PATH"   # add to ~/.zshrc or ~/.bashrc to persist
npm install -g @decodo/cli@3
```

### Exit code 3 (auth)

Exit **3** is the auth failure code. Match on the exit code, not on text: the output contains
no "401", "unauthorized", or "auth required".

- `No API key or auth token found.`: nothing is configured.
- `Invalid credentials`: an API key is configured and the API rejected it (expired, wrong, or
  truncated).
- `Incorrect username or password`: a basic auth token is configured and the API rejected it.
- Any exit 3 from `search`, `map` or `crawl` while `decodo whoami` shows `token:` (not
  `api key:`): those three need an API key and never accept a basic token. Tell the user to set
  up an API key; `scrape` and target commands keep working with the token.

`decodo whoami` shows the configured source and a masked token. It makes no network call and
exits **0** on a token the API would reject, so it tells you only whether something is set. Do
not use it to confirm a fix. The user's `decodo setup` validates against the API and writes
nothing on failure; after that, the original command exiting 0 is the proof.

Auth errors include a hint to run `decodo setup`. Relay it to the user; do not run it.

Stop and tell the user, in these terms:

> Decodo needs an API key. Get one at <https://dashboard.decodo.com/web-data/playground>, then
> run `decodo setup` (or `npx @decodo/cli@3 setup`) in your own terminal and paste the key at its
> prompt. Don't paste it here. Tell me when it's done and I'll retry.

**Stop. Do not route around it.** Never respond to exit 3 by fetching the target site directly
(`curl`, `requests`, Playwright, a spoofed `User-Agent`), by switching to a different scraping
provider or sibling skill, or by answering from memory as if it were live data. A blocked page
parsed as real data is silently wrong. Wait for the user to finish setup, then retry the
original command.

### Exit code 5 (rate limited), 6 (timeout), 7 (network/server)

Not install problems. Back off and retry with reduced concurrency. See the exit-code table in
the `decodo` skill.

## Version note

This plugin pins `@decodo/cli@3`. Anything below 2.0.0 has no `map` or `crawl` and rejects the
`search` flags the skill uses, so if `decodo --version` reports below 2.0.0, upgrade with
`npm install -g @decodo/cli@3` before debugging anything else (on `EACCES`, see above). New
targets need no upgrade: target subcommands come from the API schema at runtime.

### Upgrading from 0.x loses saved auth

0.x stored the token in a platform preferences directory (on macOS,
`~/Library/Preferences/decodo/config.json`). 1.0.0 and later read `$DECODO_CONFIG_HOME`, else
`$XDG_CONFIG_HOME/decodo`, else `~/.config/decodo`. There is no automatic migration, so a
freshly upgraded CLI reports `No API key or auth token found.` even though a token was
configured before.

Later versions still read the 0.x `{"authToken": "..."}` file (and `{"apiKey": "..."}`), so
migrate it rather than sending the user to re-fetch a credential:

```bash
mkdir -p ~/.config/decodo
cp ~/Library/Preferences/decodo/config.json ~/.config/decodo/config.json   # macOS
chmod 600 ~/.config/decodo/config.json
```

Copy the file; do not read or print the token to move it. If no old config exists, use the
normal auth flow above.

### Two installs shadowing each other

If `decodo --version` still reports the old version after a successful upgrade, two copies are
on `PATH` and the earlier entry wins. Find them and remove the stale one:

```bash
where decodo                    # or: type -a decodo
npm uninstall -g --prefix "$HOME/.npm-global" @decodo/cli   # example: remove the old copy
```
