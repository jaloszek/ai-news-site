<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-27 03:28 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2101
- **Enriched:** 404 (19%)
- **Taste-rated:** 404 (19%)
- **Researched:** 269 (12%)
- **Status (candidate / rejected / published / duplicate):** 564 / 1537 / 0 / 0
- **Published bullets (all-time):** 4863 (last 7d: 115)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-27 | 81 | 17 (20%) | 17 (20%) | 10 (12%) |
| 2026-12-26 | 78 | 21 (26%) | 21 (26%) | 11 (14%) |
| 2026-12-25 | 106 | 33 (31%) | 33 (31%) | 21 (19%) |
| 2026-12-24 | 134 | 22 (16%) | 22 (16%) | 17 (12%) |
| 2026-12-23 | 165 | 34 (20%) | 34 (20%) | 22 (13%) |
| 2026-12-22 | 217 | 33 (15%) | 33 (15%) | 26 (11%) |
| 2026-12-21 | 93 | 25 (26%) | 25 (26%) | 13 (13%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-27 | 3 | 5 | 3 | 0 | 2 | 0 | 13 |
| 2026-12-26 | 0 | 5 | 3 | 0 | 5 | 0 | 13 |
| 2026-12-25 | 2 | 5 | 3 | 0 | 3 | 0 | 13 |
| 2026-12-24 | 3 | 5 | 3 | 0 | 3 | 0 | 14 |
| 2026-12-23 | 3 | 5 | 3 | 0 | 4 | 0 | 15 |
| 2026-12-22 | 3 | 5 | 3 | 0 | 5 | 0 | 16 |
| 2026-12-21 | 2 | 5 | 3 | 0 | 4 | 0 | 14 |
| 2026-12-20 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 711 |
| The Rundown AI | `email` | 358 |
| The Decoder | `rss` | 238 |
| TechCrunch AI | `rss` | 214 |
| Hacker News (points) | `rss` | 200 |
| Codex releases | `rss` | 163 |
| The Verge AI | `rss` | 122 |
| OpenClaw releases | `rss` | 119 |
| Hermes Agent releases | `rss` | 107 |
| Qwen Code releases | `rss` | 87 |
| HF Daily Papers | `rss` | 82 |
| Copilot CLI releases | `rss` | 76 |
| @emollick.bsky.social | `bsky` | 64 |
| Help Net Security AI | `rss` | 64 |
| OpenAI blog | `rss` | 61 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 62693 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
