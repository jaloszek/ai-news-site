<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-13 11:04 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2262
- **Enriched:** 477 (21%)
- **Taste-rated:** 473 (20%)
- **Researched:** 331 (14%)
- **Status (candidate / rejected / published / duplicate):** 648 / 1614 / 0 / 0
- **Published bullets (all-time):** 4646 (last 7d: 142)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-13 | 64 | 8 (12%) | 8 (12%) | 6 (9%) |
| 2026-12-12 | 137 | 39 (28%) | 39 (28%) | 26 (18%) |
| 2026-12-11 | 221 | 51 (23%) | 51 (23%) | 32 (14%) |
| 2026-12-10 | 226 | 41 (18%) | 41 (18%) | 31 (13%) |
| 2026-12-09 | 208 | 38 (18%) | 38 (18%) | 28 (13%) |
| 2026-12-08 | 210 | 36 (17%) | 36 (17%) | 23 (10%) |
| 2026-12-07 | 90 | 27 (30%) | 27 (30%) | 18 (20%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-13 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-12 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-11 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-10 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-09 | 3 | 5 | 3 | 0 | 2 | 1 | 14 |
| 2026-12-08 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-12-07 | 2 | 5 | 3 | 0 | 5 | 3 | 18 |
| 2026-12-06 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 725 |
| The Rundown AI | `email` | 409 |
| TechCrunch AI | `rss` | 253 |
| The Decoder | `rss` | 218 |
| Hacker News (points) | `rss` | 206 |
| The Verge AI | `rss` | 143 |
| Codex releases | `rss` | 135 |
| OpenClaw releases | `rss` | 124 |
| Hermes Agent releases | `rss` | 108 |
| Copilot CLI releases | `rss` | 74 |
| HF Daily Papers | `rss` | 74 |
| OpenAI blog | `rss` | 72 |
| AlphaSignal | `email` | 70 |
| @emollick.bsky.social | `bsky` | 66 |
| Qwen Code releases | `rss` | 65 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 67084 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
