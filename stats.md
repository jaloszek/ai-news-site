<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-25 03:56 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2300
- **Enriched:** 439 (19%)
- **Taste-rated:** 439 (19%)
- **Researched:** 295 (12%)
- **Status (candidate / rejected / published / duplicate):** 622 / 1678 / 0 / 0
- **Published bullets (all-time):** 4837 (last 7d: 127)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-25 | 106 | 21 (19%) | 21 (19%) | 14 (13%) |
| 2026-12-24 | 134 | 17 (12%) | 17 (12%) | 11 (8%) |
| 2026-12-23 | 165 | 34 (20%) | 34 (20%) | 21 (12%) |
| 2026-12-22 | 217 | 33 (15%) | 33 (15%) | 26 (11%) |
| 2026-12-21 | 93 | 25 (26%) | 25 (26%) | 13 (13%) |
| 2026-12-20 | 73 | 23 (31%) | 23 (31%) | 12 (16%) |
| 2026-12-19 | 197 | 34 (17%) | 34 (17%) | 26 (13%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-25 | 2 | 5 | 3 | 0 | 3 | 0 | 13 |
| 2026-12-24 | 3 | 5 | 3 | 0 | 3 | 0 | 14 |
| 2026-12-23 | 3 | 5 | 3 | 0 | 4 | 0 | 15 |
| 2026-12-22 | 3 | 5 | 3 | 0 | 5 | 0 | 16 |
| 2026-12-21 | 2 | 5 | 3 | 0 | 4 | 0 | 14 |
| 2026-12-20 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-12-19 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-18 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 765 |
| The Rundown AI | `email` | 412 |
| The Decoder | `rss` | 239 |
| TechCrunch AI | `rss` | 233 |
| Hacker News (points) | `rss` | 197 |
| Codex releases | `rss` | 166 |
| The Verge AI | `rss` | 131 |
| OpenClaw releases | `rss` | 122 |
| Hermes Agent releases | `rss` | 108 |
| HF Daily Papers | `rss` | 85 |
| Copilot CLI releases | `rss` | 84 |
| Qwen Code releases | `rss` | 84 |
| Help Net Security AI | `rss` | 68 |
| OpenAI blog | `rss` | 66 |
| @emollick.bsky.social | `bsky` | 64 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 63037 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
