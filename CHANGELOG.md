## 1.0.3
- Minecraft / Paper 26.4 support: built against the Paper 26.4 API and smoke-tested on 26.3 and 26.4 in CI. The same jar runs on both versions (api-version stays 26.3)

## 1.0.2
- bStats anonymous statistics are now active (plugin id 35312); charts: language and storage type. Opt out with `metrics: false` in `config.yml` or globally in `plugins/bStats/config.yml`

## 1.0.1
- Fix: clickable chat links ([click to vote], [vote], [results]) ran the literal text `/<label> vote <id>`; the "new version" link had the same problem

## 1.0.0
- First version: timed polls (seconds to weeks), created in a dialog menu, with `/justpolls quick` or from `config.yml`
- Voting menu built on Minecraft's dialog screens; one vote per player and poll (optional vote change)
- Automatic opening of the menu after a poll starts, on join and as reminders; per-player opt-out
- SQLite (default) and MariaDB/MySQL storage, asynchronous; pseudonymous vote storage
- Results in chat and as a formatted Discord webhook embed (percentages, totals, winner), with retry and rate-limit handling
- Staff menu: extend, shorten, end, cancel, delete, open for everybody, resend to Discord
- Scheduled and repeating polls in `config.yml`
- English and Czech translation
