<div align="center">

<img src=".github/assets/logo.jpg" alt="The Sports Newsroom logo" width="112" height="112" />

# The Sports Newsroom

**Sports and games knowledge for Telegram.**

Evergreen sports and games knowledge with relevant photos.

[![Live](https://img.shields.io/badge/Live-@TheSportsNewsroom-111111?style=for-the-badge&logo=vercel&logoColor=white)](https://t.me/TheSportsNewsroom)
[![Telegram%20Newsroom](https://img.shields.io/badge/Telegram%20Newsroom-111111?style=for-the-badge)](#tech-stack)

**[Open The Sports Newsroom](https://t.me/TheSportsNewsroom)**

</div>

## Screenshots

<div align="center">

<img src=".github/assets/screenshot-desktop.png" alt="The Sports Newsroom desktop screenshot" width="820" />

| Phone |
| :---: |
| <img src=".github/assets/screenshot-phone.png" alt="The Sports Newsroom phone screenshot" width="300" /> |

</div>

## 1. Production engine

There is one production engine. Scheduled runs, `--dry-run`, diagnostics, and self-tests share the same operational entrypoint.

```text
Evergreen

RSS feeds + Google News RSS (normal web search fills gaps)
   ↓
Sports/scope gate + source normalization
   ↓
20-sector reservoir + duplicate protection
   ↓
Cerebras ranking
   ↓
Direct source-page evidence retrieval
   ↓
Cerebras editorial generation
   ↓
40–60 word deterministic validation
   ↓
Relevant image discovery + local verification
   ↓
Telegram publication
```

The former live schedule/results pair was removed on 2026-10-21. The channel is evergreen-only; each run retires any leftover live-pair messages and never posts new ones.

## 2. Evergreen discovery

RSS is the default discovery layer: Google News RSS answers each sector query and mapped publisher feeds add a topical pool, while normal web search only fills remaining gaps. Discovery is entirely free and uses no paid search API.

The 20 sectors are:

1. Sport Discovery
2. Game Discovery
3. Interesting Sports Fact
4. Interesting Game Fact
5. Rule Check
6. How to Play
7. Sport Origin
8. Game Origin
9. On This Date
10. First / Last / Only
11. Records & Milestones
12. Forgotten Sport
13. Forgotten Game
14. Equipment / Measurement
15. Why Does This Happen?
16. Then vs Now
17. New Sport Discovery
18. New Tabletop Game Discovery
19. Traditional / Regional Game
20. Sports & Games People

A sector can remain uncovered without aborting the run. Only candidates that pass sports-scope and evidence gates are eligible for Cerebras editorial generation.

## 3. Evergreen quality gates

The discovery layer rejects dictionary/definition pages, obvious non-sports sources, gaming/esports, betting/rumours, invalid source URLs, current-news framing, and duplicate knowledge already present in the coverage index.

Verification requires readable evidence fetched directly from a real source page. The bot never publishes an unverified search result.

## 4. Cerebras handling

Cerebras is used for ranking and editorial generation only.

- Primary model: configured `gpt-oss-120b` by default
- Ranking: medium reasoning when supported
- Editorial: low reasoning when supported
- Ranking budget: 768 completion tokens by default
- Editorial budget: 512 completion tokens by default
- Proactive spacing: 12.5 seconds between attempts
- Per-run provider-attempt cap: 16
- HTTP 429: honor provider reset information, with a 60-second minimum fallback and adaptive backoff
- HTTP 402: stop AI work for the run, do not retry credits/payment failures
- Three consecutive failed logical AI operations open the circuit

The run continues with partial evergreen output instead of allowing AI throttling to abort the run.

## 5. Evergreen post format

One renderer assembles the final Telegram HTML. The public structure is fixed:

```text
[Photo]

<b>Headline</b>

One short context paragraph of 40–60 words.

<b><a href="https://t.me/TheSportsNewsroom">Sports News</a></b> #TagOne #TagTwo

Source: <a href="URL">Source Name</a>
```

The channel name is bold and clickable on the same line as exactly two topic-relevant hashtags. The handle is not printed separately. Only one source is shown publicly, even when multiple sources were used internally. The source name is clickable and the raw URL is never visible. Every anchor-bearing Telegram text/caption is required to use `parse_mode=HTML`. The editorial body is 40–60 words, written in plain human language with concrete facts and natural sentence flow; em dashes and en dashes are rejected by the validator.

## 6. Image system

The bot tries source-page lead images first, then ordinary Bing Images search. Every external image is downloaded and verified before Telegram receives it.

Checks include HTTP 200, supported image MIME type, maximum file size, decodability, minimum dimensions, blank/near-blank detection, and a reasonable aspect ratio. Verified JPEGs keep their original bytes; PNG/WebP candidates are normalized to JPEG before upload. No cropping is applied. If Telegram rejects an otherwise verified external image, the post is retried once with the branded card. Obvious low-quality/repost hosts are penalized or rejected. If no relevant verified image survives, the bot uses the branded 1200×675 fallback card.

## 7. Live pair (removed 2026-10-21)

The rotating schedule/results pair no longer exists. The channel publishes evergreen posts only.

Removal is permanent and self-cleaning: at the end of every run, any message IDs still recorded as the active pair — plus any IDs waiting in the live retirement queue — are batch-deleted through Telegram `deleteMessages`, and the pair slots are cleared. Failed deletions stay queued and are retried on the next run. Once the queue is empty, this step is a no-op.

## 8. State management

`coverage_index.json` is the durable evergreen duplicate/coverage index and is bounded to 20,000 records.

`news_state.json` stores operational state. Mutable run history, daily records, publication state, and old post records are pruned using `STATE_RETENTION_DAYS`. Live retirement IDs are preserved until deletion succeeds.

## 9. GitHub Actions

`.github/workflows/newbot.yml`:

- pins the production application version to `1.4.0`
- runs repository structure and compile checks
- runs the offline self-test suite before production
- uses a 25-minute application deadline inside the 40-minute job
- uses RSS (Google News RSS + publisher feeds) as the primary discovery path, with normal web search as the gap filler
- commits state changes back to `main`

Workflow-dispatch modes are `run`, `diagnose`, `dry-run`, and `self-test`.

## 10. Local setup

```bash
python -m pip install -r requirements.txt
python main.py --self-test
python main.py --version
python main.py --validate-config
python main.py --dry-run
```

Required production secrets are `TELEGRAM_BOT_TOKEN` and `CEREBRAS_API_KEY`. `CRICKETDATA_API_KEY` is optional. No paid search API key is used.

## 11. Repository tree

```text
.
├── .github/
│   └── workflows/
│       ├── import-zip.yml
│       └── newbot.yml
├── prompts/
│   ├── cerebras_editorial_v1.txt
│   └── cerebras_rank_v1.txt
├── tests/
│   ├── __init__.py
│   └── test_v1.py
├── coverage_index.json
├── main.py
├── news_state.json
├── posted_urls.txt
├── README.md
└── requirements.txt
```

## 12. Version

**The Sports Newsroom V1 1.4.0**

## V1.4.0 hotfix

The GitHub Actions regression-test step now runs with external provider credentials cleared. Unit tests also isolate provider keys for deterministic card-fallback tests.

## Privacy and safety

- Bot tokens and API keys live in GitHub Actions secrets, never in the repository.
- Only public channel posts are published; no reader data is collected.

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | GitHub Actions |
| Language | Python |
| Publishing | Telegram Bot API |
| Editorial AI | Cerebras |

## Author

**Sudipto Kumar (Karn)**

[Portfolio](https://sudiptokumar.vercel.app) · [GitHub](https://github.com/SudiptoKumar) · [LinkedIn](https://www.linkedin.com/in/sudipto-kumar) · [Support](https://buymeacoffee.com/sudiptokumar)

## Features

| Feature | What it does |
| --- | --- |
| Discovery | Finds fresh the sports newsroom stories from trusted sources |
| Editorial ranking | Scores and selects only high-value items |
| Verification | Checks facts and sources before publishing |
| Image cards | Clean photo cards with source branding |
| Scheduling | Runs automatically on GitHub Actions |
| Deduplication | Never repeats the same story |

## How it works

1. **Discover** — collect candidate stories from trusted sources.
2. **Rank** — score relevance, freshness and materiality.
3. **Verify** — check the facts against the source.
4. **Publish** — post the selected stories to Telegram with image cards.

## Setup

Add the required secrets in GitHub Actions settings (bot token, channel and
API keys named in the workflow file), then enable the workflow. Never commit
secret values to the repository.

## Project structure

```text
.github/workflows/   Scheduled publishing workflow
*.py                 Discovery, ranking and publishing code
README.md            This file
```

