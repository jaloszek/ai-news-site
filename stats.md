<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-21 03:09 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2412
- **Enriched:** 476 (19%)
- **Taste-rated:** 476 (19%)
- **Researched:** 321 (13%)
- **Status (candidate / rejected / published / duplicate):** 755 / 1657 / 0 / 0
- **Published bullets (all-time):** 4779 (last 7d: 133)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-21 | 93 | 25 (26%) | 25 (26%) | 12 (12%) |
| 2026-12-20 | 73 | 23 (31%) | 23 (31%) | 11 (15%) |
| 2026-12-19 | 197 | 34 (17%) | 34 (17%) | 26 (13%) |
| 2026-12-18 | 207 | 37 (17%) | 37 (17%) | 26 (12%) |
| 2026-12-17 | 185 | 24 (12%) | 24 (12%) | 19 (10%) |
| 2026-12-16 | 109 | 29 (26%) | 29 (26%) | 18 (16%) |
| 2026-12-15 | 260 | 36 (13%) | 36 (13%) | 22 (8%) |
| 2026-12-14 | 132 | 26 (19%) | 26 (19%) | 18 (13%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-21 | 2 | 5 | 3 | 0 | 4 | 0 | 14 |
| 2026-12-20 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-12-19 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-18 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-17 | 3 | 5 | 3 | 0 | 4 | 3 | 18 |
| 2026-12-16 | 1 | 5 | 3 | 0 | 2 | 1 | 12 |
| 2026-12-15 | 3 | 5 | 3 | 0 | 4 | 2 | 17 |
| 2026-12-14 | 3 | 5 | 3 | 0 | 4 | 2 | 17 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 750 |
| The Rundown AI | `email` | 450 |
| The Decoder | `rss` | 238 |
| TechCrunch AI | `rss` | 234 |
| Hacker News (points) | `rss` | 201 |
| Codex releases | `rss` | 139 |
| The Verge AI | `rss` | 130 |
| OpenClaw releases | `rss` | 125 |
| Hermes Agent releases | `rss` | 105 |
| Copilot CLI releases | `rss` | 82 |
| Qwen Code releases | `rss` | 81 |
| HF Daily Papers | `rss` | 80 |
| @emollick.bsky.social | `bsky` | 64 |
| OpenAI blog | `rss` | 63 |
| Help Net Security AI | `rss` | 59 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 64149 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
