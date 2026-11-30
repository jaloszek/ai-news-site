<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-11-30 05:14 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2185
- **Enriched:** 532 (24%)
- **Taste-rated:** 532 (24%)
- **Researched:** 366 (16%)
- **Status (candidate / rejected / published / duplicate):** 586 / 1599 / 0 / 0
- **Published bullets (all-time):** 4420 (last 7d: 147)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-11-30 | 79 | 17 (21%) | 17 (21%) | 9 (11%) |
| 2026-11-29 | 85 | 18 (21%) | 18 (21%) | 13 (15%) |
| 2026-11-28 | 130 | 25 (19%) | 25 (19%) | 19 (14%) |
| 2026-11-27 | 143 | 38 (26%) | 38 (26%) | 27 (18%) |
| 2026-11-26 | 149 | 43 (28%) | 43 (28%) | 28 (18%) |
| 2026-11-25 | 216 | 37 (17%) | 37 (17%) | 25 (11%) |
| 2026-11-24 | 231 | 45 (19%) | 45 (19%) | 33 (14%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-30 | 3 | 5 | 3 | 0 | 4 | 3 | 18 |
| 2026-11-29 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-28 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-27 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-26 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-25 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-11-24 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-23 | 1 | 5 | 3 | 0 | 5 | 3 | 17 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 681 |
| The Rundown AI | `email` | 394 |
| TechCrunch AI | `rss` | 267 |
| The Decoder | `rss` | 217 |
| Hacker News (points) | `rss` | 198 |
| The Verge AI | `rss` | 162 |
| AlphaSignal | `email` | 132 |
| OpenClaw releases | `rss` | 107 |
| Hermes Agent releases | `rss` | 90 |
| OpenAI blog | `rss` | 84 |
| HF Daily Papers | `rss` | 81 |
| Codex releases | `rss` | 76 |
| @emollick.bsky.social | `bsky` | 66 |
| Qwen Code releases | `rss` | 63 |
| Copilot CLI releases | `rss` | 60 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 69744 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
