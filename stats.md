<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-08 09:26 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2129
- **Enriched:** 460 (21%)
- **Taste-rated:** 456 (21%)
- **Researched:** 316 (14%)
- **Status (candidate / rejected / published / duplicate):** 598 / 1531 / 0 / 0
- **Published bullets (all-time):** 4556 (last 7d: 136)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-08 | 210 | 35 (16%) | 35 (16%) | 19 (9%) |
| 2026-12-07 | 90 | 27 (30%) | 27 (30%) | 18 (20%) |
| 2026-12-06 | 83 | 26 (31%) | 26 (31%) | 17 (20%) |
| 2026-12-05 | 126 | 32 (25%) | 28 (22%) | 23 (18%) |
| 2026-12-04 | 89 | 27 (30%) | 27 (30%) | 18 (20%) |
| 2026-12-03 | 221 | 57 (25%) | 57 (25%) | 37 (16%) |
| 2026-12-02 | 234 | 44 (18%) | 44 (18%) | 32 (13%) |
| 2026-12-01 | 274 | 33 (12%) | 33 (12%) | 29 (10%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-08 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-12-07 | 2 | 5 | 3 | 0 | 5 | 3 | 18 |
| 2026-12-06 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |
| 2026-12-05 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |
| 2026-12-04 | 3 | 5 | 3 | 0 | 5 | 2 | 18 |
| 2026-12-03 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |
| 2026-12-02 | 2 | 5 | 3 | 0 | 3 | 0 | 13 |
| 2026-12-01 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 731 |
| The Rundown AI | `email` | 412 |
| TechCrunch AI | `rss` | 266 |
| The Decoder | `rss` | 221 |
| Hacker News (points) | `rss` | 203 |
| The Verge AI | `rss` | 153 |
| Codex releases | `rss` | 127 |
| OpenClaw releases | `rss` | 121 |
| Hermes Agent releases | `rss` | 98 |
| AlphaSignal | `email` | 96 |
| OpenAI blog | `rss` | 76 |
| HF Daily Papers | `rss` | 73 |
| Copilot CLI releases | `rss` | 67 |
| Qwen Code releases | `rss` | 65 |
| @emollick.bsky.social | `bsky` | 64 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 67354 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
