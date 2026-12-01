<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-01 13:08 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2212
- **Enriched:** 501 (22%)
- **Taste-rated:** 501 (22%)
- **Researched:** 343 (15%)
- **Status (candidate / rejected / published / duplicate):** 568 / 1644 / 0 / 0
- **Published bullets (all-time):** 4439 (last 7d: 149)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-01 | 274 | 29 (10%) | 29 (10%) | 24 (8%) |
| 2026-11-30 | 79 | 18 (22%) | 18 (22%) | 11 (13%) |
| 2026-11-29 | 85 | 18 (21%) | 18 (21%) | 13 (15%) |
| 2026-11-28 | 130 | 25 (19%) | 25 (19%) | 19 (14%) |
| 2026-11-27 | 143 | 38 (26%) | 38 (26%) | 27 (18%) |
| 2026-11-26 | 149 | 43 (28%) | 43 (28%) | 28 (18%) |
| 2026-11-25 | 216 | 37 (17%) | 37 (17%) | 25 (11%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-01 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-30 | 3 | 5 | 3 | 0 | 4 | 3 | 18 |
| 2026-11-29 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-28 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-27 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-26 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-25 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-11-24 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 736 |
| The Rundown AI | `email` | 439 |
| TechCrunch AI | `rss` | 276 |
| The Decoder | `rss` | 221 |
| Hacker News (points) | `rss` | 198 |
| The Verge AI | `rss` | 169 |
| AlphaSignal | `email` | 133 |
| OpenClaw releases | `rss` | 113 |
| Hermes Agent releases | `rss` | 96 |
| OpenAI blog | `rss` | 87 |
| Codex releases | `rss` | 83 |
| HF Daily Papers | `rss` | 83 |
| @emollick.bsky.social | `bsky` | 66 |
| Qwen Code releases | `rss` | 64 |
| Copilot CLI releases | `rss` | 60 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 69931 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
