<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-11-29 04:40 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2213
- **Enriched:** 549 (24%)
- **Taste-rated:** 549 (24%)
- **Researched:** 379 (17%)
- **Status (candidate / rejected / published / duplicate):** 723 / 1490 / 0 / 0
- **Published bullets (all-time):** 4402 (last 7d: 148)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-11-29 | 85 | 17 (20%) | 17 (20%) | 11 (12%) |
| 2026-11-28 | 130 | 25 (19%) | 25 (19%) | 19 (14%) |
| 2026-11-27 | 143 | 38 (26%) | 38 (26%) | 27 (18%) |
| 2026-11-26 | 149 | 43 (28%) | 43 (28%) | 27 (18%) |
| 2026-11-25 | 216 | 37 (17%) | 37 (17%) | 25 (11%) |
| 2026-11-24 | 231 | 45 (19%) | 45 (19%) | 33 (14%) |
| 2026-11-23 | 83 | 25 (30%) | 25 (30%) | 16 (19%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-29 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-28 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-27 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-26 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-25 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-11-24 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-11-23 | 1 | 5 | 3 | 0 | 5 | 3 | 17 |
| 2026-11-22 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 769 |
| The Rundown AI | `email` | 408 |
| TechCrunch AI | `rss` | 277 |
| The Decoder | `rss` | 216 |
| Hacker News (points) | `rss` | 195 |
| The Verge AI | `rss` | 171 |
| AlphaSignal | `email` | 137 |
| OpenClaw releases | `rss` | 111 |
| Hermes Agent releases | `rss` | 87 |
| OpenAI blog | `rss` | 87 |
| HF Daily Papers | `rss` | 82 |
| Codex releases | `rss` | 77 |
| @emollick.bsky.social | `bsky` | 63 |
| Copilot CLI releases | `rss` | 60 |
| Qwen Code releases | `rss` | 60 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 69663 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
