# WekI

An offline Wikipedia reader that can catch up when you're back online.

You download a [Kiwix](https://kiwix.org) ZIM file once, which holds a full snapshot of a Wikipedia in one file. WekI reads it with no network. When you're connected again, it fetches what changed since the snapshot and keeps that in a small SQLite database next to the archive. The archive itself is never modified.

It's an early release (0.1.0-alpha.1) for one person on one machine. It works with Simple English Wikipedia. Full English is too large to keep current through the public API, and I haven't solved that yet.

![Home page with 400,061 local articles](assets/screenshots/home.png)

## Run it

You need Python 3.11 or newer, [uv](https://docs.astral.sh/uv/) and about 1 GB of free disk for the Simple English archive.

```bash
git clone https://github.com/aymane-amounas/WekI.git
cd WekI
uv sync --locked
uv run --locked python scripts/download_zim.py
uv run --locked python run.py
```

Open http://127.0.0.1:8787. Reading works right away. To pull newer content, choose **Sync**, then **Sync now**.

If you started WekI before the download finished, restart it. To use another port, add `--port <port>`.

## How it works

When you open an article, WekI checks the SQLite database first (newer text, redirects, deletions) and falls back to the ZIM file. So you see the newest version it has.

A sync puts every change it finds in a queue and fetches them in batches. If it gets interrupted, the rest of the queue is picked up next time. It sends its own User-Agent, limits concurrent requests, respects `maxlag` and backs off on retries.

The reasoning is in [docs/architecture.md](docs/architecture.md), the decision records in [docs/adr](docs/adr/), and [docs/recovery.md](docs/recovery.md) covers interrupted syncs.

![An article updated after the snapshot date](assets/screenshots/article.png)

![Sync status page](assets/screenshots/status.png)

## Measurements

Measured on an Apple Silicon Mac. Method and caveats are in [docs/benchmarks.md](docs/benchmarks.md), raw reports in [benchmarks](benchmarks/).

| Test | Result |
|---|---:|
| Article lookup in the real ZIM, p50 / p95 | 0.002 / 0.013 ms |
| Full-text search in the real ZIM, p50 / p95 | 1.40 / 1.64 ms |
| Writing updated articles with search index, 100k articles | 68,151 per second |
| Search over updated articles, p50 / p95 | 0.42 / 0.48 ms |
| Peak memory in that benchmark | 37.7 MiB |

There's also a [live sync report](benchmarks/live-sync-2026-11-10.md) against simple.wikipedia.org. It was a short run to check the request path, so don't read it as a speed test.

## Development

```bash
uv sync --locked --all-groups
uv run --locked pytest
uv run --locked ruff check .
uv run --locked ruff format --check .
```

The tests use local fixtures and mocked network responses.

## Backups

The database is the part worth backing up:

```bash
uv run --locked python scripts/backup_overlay.py backups/overlay.db
```

Keep the matching ZIM file and `config.toml` with it. The database is useless without the archive it was built against.

## What doesn't work yet

- Keeping full English Wikipedia current. For now it only refreshes the pages you read.
- I've only tested on macOS with APFS. Removable drives, exFAT, NTFS and ext4 are unverified ([details](benchmarks/filesystem-compatibility.md)).
- No image sync, AI search, packaged installer or other languages.

## License

The code is GPL-3.0-or-later. Wikipedia content has its own license, including CC BY-SA 4.0.

Issues and pull requests are welcome.

---
<sub>Built by [lethebyte](https://github.com/aymane-amounas)</sub>
