<!-- date: stats dashboard -->

<div class="daily-nav daily-nav-dev"><a href="index.html">← index</a> &nbsp;·&nbsp; <a href="state-of-ai.html">🌐 state of AI</a> &nbsp;·&nbsp; <a href="sources.html">📚 sources</a></div>

# AI News — Stats

_Generated 2026-12-16 11:01 UTC. Snapshot of the daily ingestion + enrichment + publication pipeline._

## At a glance

- **Discovery items (in retention window):** 2410
- **Enriched:** 513 (21%)
- **Taste-rated:** 509 (21%)
- **Researched:** 346 (14%)
- **Status (candidate / rejected / published / duplicate):** 702 / 1708 / 0 / 0
- **Published bullets (all-time):** 4692 (last 7d: 136)


## Ingestion & enrichment (last 7 days)

Daily throughput from scanners through the pipeline. **Enriched** = body written by `/enrich-bullets`. **Taste-rated** = scored 0.0-1.0 by `/taste-bullets`. **Researched** = body rewritten by `/research-bullets` (skipped items where research adds nothing useful are not counted).

| Date | Scanned | Enriched | Taste-rated | Researched |
|---|---:|---:|---:|---:|
| 2026-12-16 | 109 | 26 (23%) | 26 (23%) | 14 (12%) |
| 2026-12-15 | 260 | 33 (12%) | 33 (12%) | 19 (7%) |
| 2026-12-14 | 132 | 26 (19%) | 26 (19%) | 17 (12%) |
| 2026-12-13 | 64 | 10 (15%) | 10 (15%) | 8 (12%) |
| 2026-12-12 | 137 | 39 (28%) | 39 (28%) | 28 (20%) |
| 2026-12-11 | 221 | 51 (23%) | 51 (23%) | 33 (14%) |
| 2026-12-10 | 226 | 41 (18%) | 41 (18%) | 31 (13%) |


## Published (last 7 days)

What the picker actually shipped to the site, by section.

| Date | Coding Agents | AI World | YouTube | Reddit | Community | Newsletters | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-12-16 | 1 | 5 | 3 | 0 | 2 | 1 | 12 |
| 2026-12-15 | 3 | 5 | 3 | 0 | 4 | 2 | 17 |
| 2026-12-14 | 3 | 5 | 3 | 0 | 4 | 2 | 17 |
| 2026-12-13 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-12 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-11 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-10 | 3 | 5 | 3 | 0 | 5 | 3 | 19 |
| 2026-12-09 | 3 | 5 | 3 | 0 | 2 | 1 | 14 |


## Top creators (last 30 days)

Sources contributing the most items into the discovery pool. Subreddits dominate today; YouTube channels and RSS feeds will rise as more sources land in `data/ai_channels.txt` / `data/rss_feeds.txt`.

| Creator | Source | Items (30d) |
|---|---|---:|
| TLDR | `email` | 772 |
| The Rundown AI | `email` | 432 |
| TechCrunch AI | `rss` | 259 |
| The Decoder | `rss` | 222 |
| Hacker News (points) | `rss` | 198 |
| The Verge AI | `rss` | 146 |
| Codex releases | `rss` | 139 |
| OpenClaw releases | `rss` | 129 |
| Hermes Agent releases | `rss` | 104 |
| HF Daily Papers | `rss` | 84 |
| Copilot CLI releases | `rss` | 80 |
| OpenAI blog | `rss` | 80 |
| Qwen Code releases | `rss` | 75 |
| @emollick.bsky.social | `bsky` | 67 |
| Help Net Security AI | `rss` | 62 |


## Rejection reasons (all-time)

What got filtered out before reaching the picker. `stale` is the auto-reject for items >72h since first-seen (`scripts/db/cleanup.py`).

| Reason | Count |
|---|---:|
| `stale` | 65719 |


---

_Reference pages: [state of AI](state-of-ai.html) · [sources](sources.html) · [index](index.html)_
