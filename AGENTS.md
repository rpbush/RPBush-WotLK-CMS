# AGENTS.md

## What this is
A fork of SahtoutCMS (upstream: https://github.com/blodyiheb/SahtoutCMS): a PHP website for
AzerothCore WotLK 3.3.5 servers (SRP6 auth) with an installer, shop, news, account management,
admin panel and armory. All history on `main` so far is upstream's; there are no local changes yet.

## Fork rules
- Keep local changes minimal and self-contained. Do not restructure, rename, reformat or re-indent
  upstream files; that makes pulling upstream updates painful.
- Keep each local change in its own clearly described commit, so it can be told apart from
  upstream history and rebased or dropped later.
- No `upstream` remote is configured; add one only if you are asked to sync with upstream.

## Layout
- Everything deployable lives under `Sahtout/`: `pages/`, `includes/`, `install/` (web installer),
  `languages/<lang>/` (en, de, es, fr, pt, ru), `SQL/` (schema/update dumps), `vendor/` (committed
  Composer deps; do not edit by hand).
- There is no build step, test suite or CI. Verify changes by running the site under a local PHP 8.3+
  web server against an AzerothCore database (see README "Installation"/"Requirements").

## Gotchas
- `Sahtout/includes/config*.php` are committed with empty values; the installer fills them in on the
  server. Never commit filled-in DB credentials, SMTP passwords or reCAPTCHA keys.
- A new UI string needs an entry in every language under `Sahtout/languages/`; otherwise
  `translate()` silently falls back to its `$default` argument (often blank) in that language.

## Workflow
- Public GitHub repo. Work on a branch and open a PR to `main`; never commit secrets or server logs
  (`Sahtout/logs/`).

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
