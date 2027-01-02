<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2027-01-02 04:08 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 1680
- **Enriched:** 418 (24%)
- **Taste-rated:** 418 (24%)
- **Researched:** 267 (15%)
- **Status (candidate / rejected / published / duplicate):** 654 / 1026 / 0 / 0
- **Published bullets (all-time):** 4962 (last 7d: 125)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2027-01-02 | 129 | 27 (20%) | 27 (20%) | 16 (12%) |
| 2027-01-01 | 130 | 40 (30%) | 40 (30%) | 29 (22%) |
| 2026-12-31 | 128 | 45 (35%) | 45 (35%) | 25 (19%) |
| 2026-12-30 | 148 | 35 (23%) | 35 (23%) | 25 (16%) |
| 2026-12-29 | 119 | 36 (30%) | 36 (30%) | 26 (21%) |
| 2026-12-28 | 79 | 23 (29%) | 23 (29%) | 10 (12%) |
| 2026-12-27 | 81 | 21 (25%) | 21 (25%) | 12 (14%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2027-01-02 | 1 | 5 | 3 | 0 | 5 | 3 | 17 |
| 2027-01-01 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-31 | 2 | 5 | 3 | 0 | 5 | 3 | 18 |
| 2026-12-30 | 3 | 5 | 3 | 0 | 4 | 3 | 18 |
| 2026-12-29 | 2 | 5 | 3 | 0 | 3 | 3 | 16 |
| 2026-12-28 | 1 | 4 | 3 | 0 | 3 | 0 | 11 |
| 2026-12-27 | 3 | 5 | 3 | 0 | 2 | 0 | 13 |
| 2026-12-26 | 0 | 5 | 3 | 0 | 5 | 0 | 13 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 549 |
| The Rundown AI | `email` | 436 |
| The Decoder | `rss` | 231 |
| Hacker News (points) | `rss` | 196 |
| TechCrunch AI | `rss` | 188 |
| Codex releases | `rss` | 153 |
| OpenClaw releases | `rss` | 125 |
| The Verge AI | `rss` | 113 |
| Hermes Agent releases | `rss` | 94 |
| Qwen Code releases | `rss` | 90 |
| HF Daily Papers | `rss` | 83 |
| Copilot CLI releases | `rss` | 75 |
| @emollick.bsky.social | `bsky` | 62 |
| Help Net Security AI | `rss` | 57 |
| OpenAI blog | `rss` | 56 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 59917 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
