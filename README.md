# Indiana legislature: 2025 Regular Session, raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of the one OpenStates scrape of this finished
session, run on 2026-11-29 after the session had ended. It is not the data most people want:
**for the bills, votes and text, use [`govbot-archive/in-2025`](https://github.com/govbot-archive/in-2025)**, which was formatted from this scrape.
Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/in-2025/blob/HEAD/PROVENANCE.md) says how the
scrape was run, formatted and checked.

## What this repo is
- The scrape: run [46249214210](https://github.com/govbot-archive/in-2025-scraper/actions/runs/46249214210), 2026-11-29, on a GitHub-hosted runner through Govbot's proxy: OpenStates' `in` scraper, `bills`. Its output is commit [`a11575ca`](https://github.com/govbot-archive/in-2025-scraper/tree/a11575ca33bae5b38b7fbff6b537856a13f032a0); nothing was scraped after it.
- It was `govbot-openstates-scrapers/in-2025-scraper` until 2026-12-06, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/in/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrape (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
