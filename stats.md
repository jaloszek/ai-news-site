<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-12 13:11 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2283
- **Enriched:** 460 (20%)
- **Taste-rated:** 456 (19%)
- **Researched:** 317 (13%)
- **Status (candidate / rejected / published / duplicate):** 792 / 1491 / 0 / 0
- **Published bullets (all-time):** 4627 (last 7d: 140)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-12 | 137 | 27 (19%) | 27 (19%) | 14 (10%) |
| 2026-12-11 | 221 | 36 (16%) | 36 (16%) | 24 (10%) |
| 2026-12-10 | 226 | 41 (18%) | 41 (18%) | 30 (13%) |
| 2026-12-09 | 208 | 38 (18%) | 38 (18%) | 28 (13%) |
| 2026-12-08 | 210 | 36 (17%) | 36 (17%) | 23 (10%) |
| 2026-12-07 | 90 | 27 (30%) | 27 (30%) | 18 (20%) |
| 2026-12-06 | 83 | 26 (31%) | 26 (31%) | 17 (20%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-12 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-11 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-10 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-09 | 3 | 5 | 3 | 0 | 2 | 1 | 14 |
| 2026-12-08 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-12-07 | 2 | 5 | 3 | 0 | 5 | 3 | 18 |
| 2026-12-06 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |
| 2026-12-05 | 2 | 5 | 3 | 0 | 5 | 2 | 17 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 763 |
| The Rundown AI | `email` | 426 |
| TechCrunch AI | `rss` | 269 |
| The Decoder | `rss` | 223 |
| Hacker News (points) | `rss` | 204 |
| The Verge AI | `rss` | 150 |
| Codex releases | `rss` | 136 |
| OpenClaw releases | `rss` | 124 |
| Hermes Agent releases | `rss` | 105 |
| AlphaSignal | `email` | 77 |
| HF Daily Papers | `rss` | 77 |
| OpenAI blog | `rss` | 76 |
| Copilot CLI releases | `rss` | 75 |
| Qwen Code releases | `rss` | 70 |
| @emollick.bsky.social | `bsky` | 64 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 67279 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
