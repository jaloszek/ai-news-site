<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-22 04:54 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2539
- **Enriched:** 478 (18%)
- **Taste-rated:** 478 (18%)
- **Researched:** 325 (12%)
- **Status (candidate / rejected / published / duplicate):** 580 / 1959 / 0 / 0
- **Published bullets (all-time):** 4795 (last 7d: 132)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-22 | 217 | 29 (13%) | 29 (13%) | 20 (9%) |
| 2026-12-21 | 93 | 25 (26%) | 25 (26%) | 13 (13%) |
| 2026-12-20 | 73 | 23 (31%) | 23 (31%) | 12 (16%) |
| 2026-12-19 | 197 | 34 (17%) | 34 (17%) | 26 (13%) |
| 2026-12-18 | 207 | 37 (17%) | 37 (17%) | 26 (12%) |
| 2026-12-17 | 185 | 24 (12%) | 24 (12%) | 19 (10%) |
| 2026-12-16 | 109 | 29 (26%) | 29 (26%) | 18 (16%) |
| 2026-12-15 | 260 | 36 (13%) | 36 (13%) | 22 (8%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-22 | 3 | 5 | 3 | 0 | 5 | 0 | 16 |
| 2026-12-21 | 2 | 5 | 3 | 0 | 4 | 0 | 14 |
| 2026-12-20 | 3 | 5 | 3 | 0 | 5 | 1 | 17 |
| 2026-12-19 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-18 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-17 | 3 | 5 | 3 | 0 | 4 | 3 | 18 |
| 2026-12-16 | 1 | 5 | 3 | 0 | 2 | 1 | 12 |
| 2026-12-15 | 3 | 5 | 3 | 0 | 4 | 2 | 17 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 764 |
| The Rundown AI | `email` | 432 |
| TechCrunch AI | `rss` | 236 |
| The Decoder | `rss` | 232 |
| Hacker News (points) | `rss` | 195 |
| Codex releases | `rss` | 144 |
| The Verge AI | `rss` | 129 |
| OpenClaw releases | `rss` | 127 |
| Hermes Agent releases | `rss` | 102 |
| HF Daily Papers | `rss` | 81 |
| Copilot CLI releases | `rss` | 80 |
| Qwen Code releases | `rss` | 77 |
| OpenAI blog | `rss` | 65 |
| @emollick.bsky.social | `bsky` | 63 |
| Help Net Security AI | `rss` | 60 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 64541 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
