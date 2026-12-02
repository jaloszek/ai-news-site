<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-02 19:17 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2255
- **Enriched:** 489 (21%)
- **Taste-rated:** 489 (21%)
- **Researched:** 334 (14%)
- **Status (candidate / rejected / published / duplicate):** 672 / 1583 / 0 / 0
- **Published bullets (all-time):** 4452 (last 7d: 143)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-02 | 234 | 20 (8%) | 20 (8%) | 12 (5%) |
| 2026-12-01 | 274 | 33 (12%) | 33 (12%) | 29 (10%) |
| 2026-11-30 | 79 | 18 (22%) | 18 (22%) | 11 (13%) |
| 2026-11-29 | 85 | 18 (21%) | 18 (21%) | 13 (15%) |
| 2026-11-28 | 130 | 25 (19%) | 25 (19%) | 19 (14%) |
| 2026-11-27 | 143 | 38 (26%) | 38 (26%) | 27 (18%) |
| 2026-11-26 | 149 | 43 (28%) | 43 (28%) | 28 (18%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-02 | 2 | 5 | 3 | 0 | 3 | 0 | 13 |
| 2026-12-01 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-30 | 3 | 5 | 3 | 0 | 4 | 3 | 18 |
| 2026-11-29 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-28 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-27 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-26 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-25 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 777 |
| The Rundown AI | `email` | 454 |
| TechCrunch AI | `rss` | 294 |
| The Decoder | `rss` | 225 |
| Hacker News (points) | `rss` | 199 |
| The Verge AI | `rss` | 179 |
| AlphaSignal | `email` | 134 |
| OpenClaw releases | `rss` | 115 |
| Hermes Agent releases | `rss` | 102 |
| Codex releases | `rss` | 91 |
| OpenAI blog | `rss` | 89 |
| HF Daily Papers | `rss` | 83 |
| @emollick.bsky.social | `bsky` | 67 |
| Copilot CLI releases | `rss` | 66 |
| Qwen Code releases | `rss` | 65 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 68802 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
