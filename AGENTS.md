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
