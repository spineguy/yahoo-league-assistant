# Yahoo League Assistant

A personal, single-league fantasy football assistant for my own Yahoo Fantasy
team. Not a product, not a service — one user (me), one private 12-team league.

## What it does

- Reads my own team and league data via the official Yahoo Fantasy Sports API:
  roster, weekly matchup, free agents, transactions, and league standings.
- Generates weekly **lineup suggestions** from that data plus public
  injury/status news, tuned to my league's scoring settings.
- Surfaces **waiver-wire candidates** before my league's Tuesday waiver run.
- Sends the suggestions to me as a private message. I review them and make any
  changes myself in the official Yahoo app.

## Requested write access (if granted)

With read/write access, the assistant would additionally perform — **on my own
team only, and only after I approve each action** — the same operations I
already do by hand in the Yahoo app:

- Set my weekly starting lineup.
- Submit or cancel my waiver claims and free-agent add/drops.

Read-only access is still valuable to me if write access is unavailable; the
assistant simply stays advisory and I enter every move manually.

## What it does not do

- No public access, no other users, no hosting — it runs on my own computer.
- No redistribution, resale, or display of Yahoo data to anyone but me.
- No scraping and no automation of the Yahoo website or apps — data access is
  exclusively through the official API, within published rate limits.
- No commercial use of any kind.

## How it's built

Python, using the community `yahoo_fantasy_api` and `yahoo_oauth` libraries,
authenticated via OAuth 2.0 against my own Yahoo account. Requests are
infrequent (a few dozen per day at most) and confined to my league.

Fantasy data provided by Yahoo Fantasy.

## Status

In development for the 2026 season, pending Yahoo Fantasy Sports API access
approval.
