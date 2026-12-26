<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-26 03:55 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2157
- **Enriched:** 418 (19%)
- **Taste-rated:** 418 (19%)
- **Researched:** 279 (12%)
- **Status (candidate / rejected / published / duplicate):** 700 / 1457 / 0 / 0
- **Published bullets (all-time):** 4850 (last 7d: 121)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-26 | 78 | 18 (23%) | 18 (23%) | 8 (10%) |
| 2026-12-25 | 106 | 28 (26%) | 28 (26%) | 18 (16%) |
| 2026-12-24 | 134 | 22 (16%) | 22 (16%) | 15 (11%) |
| 2026-12-23 | 165 | 34 (20%) | 34 (20%) | 22 (13%) |
| 2026-12-22 | 217 | 33 (15%) | 33 (15%) | 26 (11%) |
| 2026-12-21 | 93 | 25 (26%) | 25 (26%) | 13 (13%) |
| 2026-12-20 | 73 | 23 (31%) | 23 (31%) | 12 (16%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-26 | 0 | 5 | 3 | 0 | 5 | 0 | 13 |
| 2026-12-25 | 2 | 5 | 3 | 0 | 3 | 0 | 13 |
| 2026-12-24 | 3 | 5 | 3 | 0 | 3 | 0 | 14 |
| 2026-12-23 | 3 | 5 | 3 | 0 | 4 | 0 | 15 |
| 2026-12-22 | 3 | 5 | 3 | 0 | 5 | 0 | 16 |
| 2026-12-21 | 2 | 5 | 3 | 0 | 4 | 0 | 14 |
| 2026-12-20 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-12-19 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 733 |
| The Rundown AI | `email` | 374 |
| The Decoder | `rss` | 238 |
| TechCrunch AI | `rss` | 221 |
| Hacker News (points) | `rss` | 197 |
| Codex releases | `rss` | 162 |
| The Verge AI | `rss` | 127 |
| OpenClaw releases | `rss` | 121 |
| Hermes Agent releases | `rss` | 106 |
| Qwen Code releases | `rss` | 85 |
| HF Daily Papers | `rss` | 84 |
| Copilot CLI releases | `rss` | 81 |
| Help Net Security AI | `rss` | 66 |
| @emollick.bsky.social | `bsky` | 63 |
| OpenAI blog | `rss` | 61 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 62946 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
