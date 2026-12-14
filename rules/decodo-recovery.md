---
trigger: model_decision
description: Recover from any Decodo failure — a 401 or "Authentication failed" from a Decodo MCP tool, missing Decodo MCP tools, or a Decodo CLI install, PATH, or auth error. Covers both the MCP server and the decodo CLI.
---

# Decodo failure recovery

Two ways to reach Decodo, two different auth stores. Use this rule when either one fails.

- **A Decodo MCP tool returned an error** → **MCP auth recovery**, immediately below.
- **The `decodo` CLI failed to install, is not on `PATH`, or exits 3** → everything from
  **Zero-install first** onward.

## MCP auth recovery

Symptom, returned from a Decodo MCP tool call rather than a shell command:

```
Scraper API request failed (401): Authentication failed.
```

**The server being connected tells you nothing.** It accepts `initialize` and `tools/list` with
any `Authorization` header — a wrong token, or the literal `Bearer ${DECODO_AUTH_TOKEN}`
placeholder — so the tools are listed and only the first real call fails. Read a 401 here as a
missing or wrong credential, never as a Decodo outage, and never as a reason to retry the same
call.

Antigravity normally keeps this plugin disabled until `DECODO_AUTH_TOKEN` is filled in. The
placeholder case happens when the plugin was switched on some other way (for example in
`config.json`) without the variable.

The fix is the **plugin variable**, not `decodo setup` — the CLI's config is a separate store and
writing to it will not help. Tell the user:

> Start `agy`, open `/plugin`, select Decodo, turn it on and enter your key in the
> **DECODO_AUTH_TOKEN** field — or in the app, open Customizations → Installed → Decodo. Then
> start a new session.

You cannot do this for the user: `agy plugin enable decodo` refuses while the variable is unset,
and `/plugin` is interactive. Do not ask for the key in chat either: it goes into that dialog
and nowhere else. API keys come from
<https://dashboard.decodo.com/web-data/playground> (free account = up to 10K requests, no card).

**No Decodo MCP tools at all** usually means the plugin is still disabled waiting for that
variable — the same fix applies. If the server has no `Authorization` header at all, it answers
with an OAuth challenge that Decodo cannot complete; that also means the variable is missing.

**While MCP is unauthenticated, the `decodo` CLI is the working lane** if a shell is available:
it has its own token and covers every target. Fall back to it and say so. What you must not do is
fall back to fetching the target site directly with `curl`, `requests`, or a headless browser —
see the substitution ban in the `decodo` skill. A blocked page parsed as if it were real data is
worse than reporting the failure.

If a Decodo MCP tool you need is missing while others are present, it is outside the enabled
toolsets (`web,search`). Use the CLI for that target instead — it covers all of them at no
context cost.

## Zero-install first

No global install is needed to try a command. `npx` downloads `@decodo/cli` from npm the first
time it runs, and `npm install -g` installs it, so ask the user before the first download or
install in a session:

```bash
npx -y @decodo/cli@3 whoami
```

Always pin the major version (`@decodo/cli@3`), never a bare `@decodo/cli` or `@latest`.

If that works, every command in the skill works with the `npx -y @decodo/cli@3` prefix. Only
install when the user wants a persistent `decodo` command.

## Install

```bash
npm install -g @decodo/cli@3   # any platform
```

Verify:

```bash
decodo --version && decodo whoami
```

## Authentication (CLI)

This section is the **CLI's** token store, which is separate from the MCP plugin variable above —
setting one does not affect the other.

The user needs a Web Data API key (or, on older plans, a basic auth token) from
<https://dashboard.decodo.com/web-data/playground> (free account = up to 10K requests, no card).

**You never handle the credential.** Chat messages go into the model context and the session
transcript; shell commands you run go into tool-call logs, shell history and process arguments.
So:

- Never ask the user to paste a key or token into chat, and never use one that was pasted. If
  it happens, say it is now in the session transcript and should be replaced in the dashboard,
  then point at the steps below.
- Never put a credential in a command you run: no `decodo setup --token ...`, no `--token`, no
  `export DECODO_AUTH_TOKEN=...`.
- Never `cat`, read, or echo it from a config file or the environment.

The user authenticates **in their own terminal, outside this session**. Tell them to run:

```bash
decodo setup              # hidden prompt; validates against the API, saves only on success
# without a global install:
npx @decodo/cli@3 setup
```

That saves to the CLI config (`~/.config/decodo`), which your shell reads too, so nothing has to
be passed back to you. The alternative is `export DECODO_AUTH_TOKEN=...` in their shell profile;
your shell only sees it when Antigravity is started from a shell that has it, so prefer
`decodo setup`.

Do not run `decodo setup` yourself: its prompt is interactive, and typing the credential is the
user's step.

Precedence: `--token` → `DECODO_AUTH_TOKEN` → saved config.

An exported `DECODO_AUTH_TOKEN` beats the saved config. If exit 3 persists after the user ran
`decodo setup` and `decodo whoami` prints `source: env`, a stale variable is winning: tell the
user to fix or unset it.

## Failure recovery (CLI)

### `decodo: command not found` after install

The npm global bin directory is not on `PATH`.

1. Fall back to `npx -y @decodo/cli@3 <command>` — this always works, prefer it over debugging.
2. To fix properly: `npm bin -g` was removed in npm 9+; use `npm prefix -g` and add
   `<prefix>/bin` to `PATH`.

### `EACCES` / permission denied during `npm install -g`

Common on company-managed machines where Node lives in `/usr/local/lib` without sudo access.
Do **not** suggest `sudo npm install -g`. Relocate the npm prefix to a user-owned directory:

```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH   # add to ~/.zshrc or ~/.bashrc to persist
npm install -g @decodo/cli@3
```

If that does not work either, use `npx -y @decodo/cli@3` and move on — it needs no global install.

### Exit code 3 — `No API key or auth token found.`, `Invalid credentials` or `Incorrect username or password`

Exit **3** is the auth failure code. Match on the exit code, not on text: the output contains
no "401", "unauthorized", or "auth required". The messages mean different things:

- `No API key or auth token found.` — nothing is configured.
- `Invalid credentials` — an API key *is* configured, and the API rejected it (expired, wrong,
  or truncated).
- `Incorrect username or password` — a basic auth token *is* configured, and the API rejected it.
- Any exit 3 from `search`, `map` or `crawl` while `decodo whoami` shows `token:` (not
  `api key:`) — those three commands need an API key, and a basic token is never accepted there.
  Tell the user to set up an API key; `scrape` and target commands keep working with the token.

```bash
decodo whoami        # shows the CONFIGURED source + masked token — does NOT validate it
```

`whoami` makes no network call and exits **0** on a token the API would reject, so it tells you
only whether something is set, never whether it works. Do not use it to confirm a fix. The
user's `decodo setup` validates against the API and writes nothing on failure; after that, the
original command exiting 0 is the proof.

Both auth errors end with the hint `Run 'decodo setup' to configure your API key or auth token`.
That hint is for the user, not for you: relay it, do not run it (see **Authentication (CLI)**).

Stop and tell the user, in these terms:

> Decodo needs an API key. Get one at <https://dashboard.decodo.com/web-data/playground>, then
> run `decodo setup` (or `npx @decodo/cli@3 setup`) in your own terminal and paste the key at its
> prompt. Don't paste it here. Tell me when it's done and I'll retry.

**Stop — do not route around it.** An auth failure is fixable by the user in seconds. Never
respond to exit 3 by fetching the target site directly (`curl`, `requests`, Playwright, a
spoofed `User-Agent`), by switching to a different scraping provider or sibling skill, or by
answering from memory as if it were live data. A raw fetch of an anti-bot-protected page
returns blocked HTML or a CAPTCHA, so any value parsed out of it is silently wrong — worse
than reporting the failure. Stop, wait for the user to finish setup, then retry the original
command.

### Exit code 5 (rate limited), 6 (timeout), 7 (network/server)

Not install problems. Back off and retry with reduced concurrency. See the exit-code table in
the `decodo` skill.

## Version note

Target `@decodo/cli` v2.0.0 or newer; this plugin pins `@3`. Anything below 2.0.0 has no `map`
or `crawl` and rejects the `search` flags the skill uses. Target subcommands are generated from
the API schema at runtime, so new targets appear without upgrading; the version matters for the
command surface and flags, not the target list. If `decodo --version` reports anything below
2.0.0, upgrade before debugging anything else:

```bash
npm install -g @decodo/cli@3
```

On `EACCES`, relocate the npm prefix as described under Failure recovery, or skip the install
and use `npx -y @decodo/cli@3`.

### Upgrading from 0.x loses saved auth

0.x stored the token in a platform preferences directory (on macOS,
`~/Library/Preferences/decodo/config.json`). 1.0.0 and later read `$DECODO_CONFIG_HOME`, else
`$XDG_CONFIG_HOME/decodo`, else `~/.config/decodo`. There is no automatic migration, so a
freshly upgraded CLI reports `No API key or auth token found.` even though a token was configured before.

A 0.x config holds `{"authToken": "..."}`, which later versions still read (they also accept
`{"apiKey": "..."}`), so migrate the file rather than sending the user to re-fetch a credential:

```bash
mkdir -p ~/.config/decodo
cp ~/Library/Preferences/decodo/config.json ~/.config/decodo/config.json   # macOS
chmod 600 ~/.config/decodo/config.json
```

Copy the file; do not read or print the token to move it. If no old config exists, fall back
to the normal auth flow above.

### Two installs shadowing each other

If `decodo --version` still reports the old version after a successful upgrade, there are two
copies on `PATH` and the earlier `PATH` entry wins. Find them and remove the stale one:

```bash
where decodo                    # or: type -a decodo
npm uninstall -g --prefix "$HOME/.npm-global" @decodo/cli   # example: remove the old copy
```

### Simulating a fresh install (for testing)

`DECODO_CONFIG_HOME` points the CLI at a different config directory. Use it to test the
unauthenticated path without touching real credentials — safer than `decodo reset`:

```bash
DECODO_CONFIG_HOME=$(mktemp -d) decodo whoami   # behaves like a brand-new install
```
