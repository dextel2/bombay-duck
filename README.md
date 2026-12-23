# Bombay Duck 🦆

[![BSE Award Watch](https://github.com/dextel2/bombay-duck/actions/workflows/bse-award-watch.yml/badge.svg)](https://github.com/dextel2/bombay-duck/actions/workflows/bse-award-watch.yml) ![License](https://img.shields.io/badge/license-ISC-blue.svg) ![Node](https://img.shields.io/badge/node-20.x-339933.svg) ![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6.svg) ![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E.svg) [![GitHub stars](https://img.shields.io/github/stars/dextel2/bombay-duck?style=social)](https://github.com/dextel2/bombay-duck/stargazers)

<!-- aim:start -->

## Aim 🎯

⚠️ **Caution:\*\*** This project does not recommend buying or selling any security; it simply tracks BSE "Award of Order / Receipt of Order" announcements for informational purposes.

Bombay Duck keeps a pulse on BSE's "Award of Order / Receipt of Order" announcements so traders can spot fresh bullish catalysts without refreshing the exchange site. The goal is a hands-free tracker that respects BSE rate limits, stores every intraday fetch in git, and keeps the repository's front page as a living dashboard.

<!-- aim:end -->

## Intraday Snapshot 📊

ℹ️ **Important:\*\*** The README snapshot is updated automatically by the scheduled GitHub Action. Always pull the latest changes (or rebase) before editing README content locally to avoid merge conflicts.

<!-- snapshot:start -->

### Today's Awarded Orders (2026-12-23 IST)

| Hour (IST) | Company | Code | Headline | Profit Outlook | Announced At |
| --- | --- | --- | --- | --- | --- |
| 2026-12-23 20:00 | ARCL Organics Ltd | 543993 | Receipt of the final order dated 22.12.2026 from the Hon''ble High Court at Calcutta regarding disposal of the Tara Properties Litigation. ([Link](https://www.bseindia.com/stock-share-price/arcl-organics-ltd/arcl/543993/)) | Likely Positive | 23 Dec 2026 - 20:42 |
| 2026-12-23 17:00 | Cranex Ltd | 522001 | Enclosed herewith is the Intimation of regarding the receipt of Letter of Awards (LOAs) and Purchase Order (PO) for new order valued at approximatively Rs. 6,80,59,220/- for manufacturing .... ([Link](https://www.bseindia.com/stock-share-price/cranex-ltd/cranex/522001/)) | Likely Positive | 23 Dec 2026 - 17:23 |
| 2026-12-23 16:00 | Bansal Roofing Products Ltd | 538546 | Intimation for Award of Receipt of Order under Regulation 30 of SEBI (LODR), 2015. ([Link](https://www.bseindia.com/stock-share-price/bansal-roofing-products-ltd/brpl/538546/)) | Likely Positive | 23 Dec 2026 - 16:37 |
| 2026-12-23 16:00 | Greenpanel Industries Ltd | 542857 | Greenpanel Industries Ltd. informed the exchange about receipt of the Assessment order from the Income Tax Department. ([Link](https://www.bseindia.com/stock-share-price/greenpanel-industries-ltd/greenpanel/542857/)) | Likely Positive | 23 Dec 2026 - 16:05 |
| 2026-12-23 15:00 | RailTel Corporation of India Ltd | 543265 | New Order Received ([Link](https://www.bseindia.com/stock-share-price/railtel-corporation-of-india-ltd/railtel/543265/)) | Likely Positive | 23 Dec 2026 - 15:01 |
| 2026-12-23 14:00 | Indobell Insulations Ltd | 544334 | Agreement with Foreign Entity ([Link](https://www.bseindia.com/stock-share-price/indobell-insulations-ltd/indobell/544334/)) | Neutral | 23 Dec 2026 - 14:48 |
| 2026-12-23 14:00 | Cubex Tubings Ltd | 526027 | Award / Receipt of Order ([Link](https://www.bseindia.com/stock-share-price/cubex-tubings-ltd/cubextub/526027/)) | Likely Positive | 23 Dec 2026 - 14:44 |
| 2026-12-23 14:00 | STL Networks Ltd | 544395 | Receipt of Contract ([Link](https://www.bseindia.com/stock-share-price/stl-networks-ltd/stlnetwork/544395/)) | Likely Positive | 23 Dec 2026 - 14:16 |
| 2026-12-23 11:00 | Knowledge Marine & Engineering Works Ltd | 543273 | Knowledge Marine & Engineering Works Limited has received a Letter of Award from Paradip Port Authority for maintenance dredging of approach channel, entrance channel, turning circles & .... ([Link](https://www.bseindia.com/stock-share-price/knowledge-marine--engineering-works-ltd/kmew/543273/)) | Neutral | 23 Dec 2026 - 11:46 |

_Last updated: 23 Dec 2026 - 22:28 | Entries: 9 | Requests: 2 | Retries: 1 | [Raw JSON](data/2026-12-23.json)_

<!-- snapshot:end -->

<!-- how-it-works:start -->

## How It Works ⚙️

1. Scheduled GitHub Action runs at the top of each hour from 09:00 to 16:00 IST, Monday through Friday.
2. Trading-window guard aborts early outside market hours or on weekends/holidays.
3. Node.js fetcher (with throttling and retries) polls the BSE API and archives the raw JSON response.
4. Intraday state manager deduplicates announcements per hour and rolls over automatically at the next market open.
5. Mustache-based renderer injects a fresh table into the README so the latest data is always visible.
6. If anything changed, the workflow commits the README and JSON state back to `main` using a bot token and uploads artifacts for auditing.

```mermaid
flowchart TD
  A[Scheduled Trigger] --> B{Within Trading Window?}
  B -- No --> Z[Exit Gracefully]
  B -- Yes --> C[Fetch BSE Awards]
  C --> D[Merge Intraday Buckets]
  D --> E[Render README]
  E --> F{Changes Detected?}
  F -- No --> Z
  F -- Yes --> G[Commit and Push]
  G --> H[Upload Artifacts]
  H --> Z
```

<!-- how-it-works:end -->

## Automation Timeline 🕒

- **09:00 IST**: First eligible run clears out yesterday's state, fetches fresh announcements, and resets the README snapshot.
- **09:15-15:00 IST**: At the top of each hour the workflow repeats the fetch->merge->render pipeline, committing only when new data appears.
- **After 15:00 IST**: Guard step exits successfully; the last intraday snapshot remains until markets reopen.

## Project Resources 📚

- 📘 [Contributing Guidelines](CONTRIBUTING.md)
- 🧾 [Pull Request Guide](PR_GUIDE.md)
- 🐞 [Known Issues](KNOWN_ISSUES.md)
- 👥 [Authors](AUTHORS.md)

## Appendix 📎

- **API Endpoint:** `https://api.bseindia.com/BseIndiaAPI/api/AnnSubCategoryGetData/w`
- **Query Parameters:** `strCat=Company Update`, `subcategory=Award of Order / Receipt of Order`; date fields align with the active IST trading day.
- **Outputs:** Exposes `trading_date`, `announcement_count`, and the JSON-encoded announcements via `GITHUB_OUTPUT` for downstream jobs.
- **Logs & Summaries:** Fetch step writes a Markdown table to the GitHub Step Summary for quick triage.
