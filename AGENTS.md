# ArbPing public-docs publishing rules

This repository is a public brand and product-information surface.

## Required behavior

- Treat <https://arbping.top> and its currently approved public pages as the
  primary fact source.
- Keep CEX spot-spread alerts distinct from user strategies and automated trading
  bots.
- State that ArbPing supports human review and does not execute trades, custody
  assets, provide investment advice, or guarantee profit.
- Use the transparent automation identity `ArbPing Docs Bot`. Use a personal
  author identity only after the same identity is verifiably published on the
  official website.
- Create a change only when there is a material, verifiable public update.
- Check links, Markdown, factual consistency, and accidental secret exposure.

## Prohibited content

- credentials, cookies, tokens, private keys, private endpoints, user data, or
  live opportunity data;
- any production source code, scanner code, website or backend files, workers,
  deployment scripts, infrastructure definitions, configuration files,
  dependency manifests, database schemas, patches, diffs, or internal program
  repository mirrors;
- source-code or configuration excerpts copied from the private production
  project, even when placed inside a Markdown code block;
- fabricated users, testimonials, rankings, search volume, traffic, results, or
  AI citations;
- unsupported coverage, performance, latency, fee, price, or profit claims;
- daily no-op commits, artificial activity, duplicate articles, or keyword-stuffed
  pages;
- direct changes to `main` without an approved publishing workflow.

## Public dataset exception

The operator approved (2026-12-08) publishing the public listing-announcement
archive as CSV under `data/` with `docs/listing-announcement-dataset.md`. Only
those two CSV files may live in `data/`; they hold public exchange
announcements (title, time, exchange, tickers, official link) and must never
contain user data, prices, spreads, or opportunity data. The weekly docs
maintainer must not edit `data/`; it is refreshed monthly by a separate export.

## Product-updates exception

The operator approved (2026-12-08) a daily product-update log under
`docs/updates/YYYY-MM.md`. An entry is written only on days when user-visible
changes actually shipped, from the operator's shipped-change notes and website
change history. Entries describe what changed for users in plain language and
must not include code, configuration, credentials, infrastructure or vendor
details, profit or performance claims, or anything not supported by those
notes. Days without shipped changes produce no commit.

## Publishing mode

Publishing uses automated independent review. A maintainer may prepare a local
change, but a separate read-only reviewer and deterministic checks must return
PASS before a commit can be pushed. No human review is required. A failed or
inconclusive review blocks publication, and no material change means no commit.
