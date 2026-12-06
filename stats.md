<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-06 05:05 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2143
- **Enriched:** 462 (21%)
- **Taste-rated:** 462 (21%)
- **Researched:** 322 (15%)
- **Status (candidate / rejected / published / duplicate):** 753 / 1390 / 0 / 0
- **Published bullets (all-time):** 4521 (last 7d: 138)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-06 | 83 | 24 (28%) | 24 (28%) | 15 (18%) |
| 2026-12-05 | 126 | 28 (22%) | 28 (22%) | 21 (16%) |
| 2026-12-04 | 89 | 27 (30%) | 27 (30%) | 16 (17%) |
| 2026-12-03 | 221 | 57 (25%) | 57 (25%) | 37 (16%) |
| 2026-12-02 | 234 | 44 (18%) | 44 (18%) | 32 (13%) |
| 2026-12-01 | 274 | 33 (12%) | 33 (12%) | 29 (10%) |
| 2026-11-30 | 79 | 18 (22%) | 18 (22%) | 11 (13%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-06 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |
| 2026-12-05 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |
| 2026-12-04 | 3 | 5 | 3 | 0 | 5 | 2 | 18 |
| 2026-12-03 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |
| 2026-12-02 | 2 | 5 | 3 | 0 | 3 | 0 | 13 |
| 2026-12-01 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-30 | 3 | 5 | 3 | 0 | 4 | 3 | 18 |
| 2026-11-29 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 719 |
| The Rundown AI | `email` | 415 |
| TechCrunch AI | `rss` | 268 |
| The Decoder | `rss` | 220 |
| Hacker News (points) | `rss` | 198 |
| The Verge AI | `rss` | 163 |
| OpenClaw releases | `rss` | 116 |
| Codex releases | `rss` | 113 |
| AlphaSignal | `email` | 103 |
| Hermes Agent releases | `rss` | 89 |
| OpenAI blog | `rss` | 78 |
| HF Daily Papers | `rss` | 72 |
| Copilot CLI releases | `rss` | 66 |
| @emollick.bsky.social | `bsky` | 63 |
| Qwen Code releases | `rss` | 62 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 68500 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
