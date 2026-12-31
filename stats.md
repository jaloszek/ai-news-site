<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-31 04:19 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 1825
- **Enriched:** 408 (22%)
- **Taste-rated:** 408 (22%)
- **Researched:** 266 (14%)
- **Status (candidate / rejected / published / duplicate):** 474 / 1351 / 0 / 0
- **Published bullets (all-time):** 4926 (last 7d: 116)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-31 | 128 | 31 (24%) | 31 (24%) | 17 (13%) |
| 2026-12-30 | 148 | 35 (23%) | 35 (23%) | 25 (16%) |
| 2026-12-29 | 119 | 36 (30%) | 36 (30%) | 26 (21%) |
| 2026-12-28 | 79 | 23 (29%) | 23 (29%) | 10 (12%) |
| 2026-12-27 | 81 | 21 (25%) | 21 (25%) | 12 (14%) |
| 2026-12-26 | 78 | 21 (26%) | 21 (26%) | 11 (14%) |
| 2026-12-25 | 106 | 33 (31%) | 33 (31%) | 23 (21%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-31 | 2 | 5 | 3 | 0 | 5 | 3 | 18 |
| 2026-12-30 | 3 | 5 | 3 | 0 | 4 | 3 | 18 |
| 2026-12-29 | 2 | 5 | 3 | 0 | 3 | 3 | 16 |
| 2026-12-28 | 1 | 4 | 3 | 0 | 3 | 0 | 11 |
| 2026-12-27 | 3 | 5 | 3 | 0 | 2 | 0 | 13 |
| 2026-12-26 | 0 | 5 | 3 | 0 | 5 | 0 | 13 |
| 2026-12-25 | 2 | 5 | 3 | 0 | 3 | 0 | 13 |
| 2026-12-24 | 3 | 5 | 3 | 0 | 3 | 0 | 14 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 651 |
| The Rundown AI | `email` | 425 |
| The Decoder | `rss` | 241 |
| TechCrunch AI | `rss` | 218 |
| Hacker News (points) | `rss` | 201 |
| Codex releases | `rss` | 170 |
| The Verge AI | `rss` | 128 |
| OpenClaw releases | `rss` | 121 |
| Hermes Agent releases | `rss` | 103 |
| Qwen Code releases | `rss` | 91 |
| HF Daily Papers | `rss` | 78 |
| Copilot CLI releases | `rss` | 77 |
| Help Net Security AI | `rss` | 66 |
| @emollick.bsky.social | `bsky` | 63 |
| OpenAI blog | `rss` | 61 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 59999 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
