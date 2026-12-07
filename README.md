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

### Today's Awarded Orders (2026-12-07 IST)

| Hour (IST) | Company | Code | Headline | Profit Outlook | Announced At |
| --- | --- | --- | --- | --- | --- |
| 2026-12-07 17:00 | Apana Logistics Ltd | 544910 | Work order from Reputed Domestic Logistic Company of Value Rs. 32.28 lakhs. Service period 6 months. ([Link](https://www.bseindia.com/stock-share-price/apana-logistics-ltd/apana/544910/)) | Likely Positive | 07 Dec 2026 - 17:53 |
| 2026-12-07 16:00 | Harish Textile Engineers Ltd | 542682 | Please find enclosed herewith Intimation for Order from GST received. ([Link](https://www.bseindia.com/stock-share-price/harish-textile-engineers-ltd/harish/542682/)) | Likely Positive | 07 Dec 2026 - 16:43 |
| 2026-12-07 15:00 | JD Cables Ltd | 544524 | BSE Intimation under regulation 30 of SEBI LODR 2015 for receipt of order of Approx. Rs. 20 Crores (inclusive GST) by private entities ([Link](https://www.bseindia.com/stock-share-price/jd-cables-ltd/jdcables/544524/)) | Likely Positive | 07 Dec 2026 - 15:26 |
| 2026-12-07 14:00 | Ahluwalia Contracts (India) Ltd | 532811 | Recent Award of Rs. 252 Crores ([Link](https://www.bseindia.com/stock-share-price/ahluwalia-contracts-(india)-ltd/ahlucont/532811/)) | Neutral | 07 Dec 2026 - 14:51 |
| 2026-12-07 14:00 | Novus Loyalty Ltd | 544735 | Service agreement with Sarswat cO- Operative Bank Limited ([Link](https://www.bseindia.com/stock-share-price/novus-loyalty-ltd/novus/544735/)) | Neutral | 07 Dec 2026 - 14:14 |
| 2026-12-07 12:00 | United Drilling Tools Ltd | 522014 | PO received for supply of connector(s) ([Link](https://www.bseindia.com/stock-share-price/united-drilling-tools-ltd/unidt/522014/)) | Neutral | 07 Dec 2026 - 12:59 |
| 2026-12-07 12:00 | Admach Systems Ltd | 544669 | Admach Systems Limited has informed the Exchange regarding receipt of Purchase Order. ([Link](https://www.bseindia.com/stock-share-price/admach-systems-ltd/admach/544669/)) | Likely Positive | 07 Dec 2026 - 12:25 |
| 2026-12-07 12:00 | Panabyte Technologies Ltd | 538742 | We are pleased to inform you that Panabyte Technologies Limited has received a Letter of Intent for Award of Work from Advanced Centre for Treatment, Research and Education in Cancer (ACTREC), .... ([Link](https://www.bseindia.com/stock-share-price/panabyte-technologies-ltd/panabyte/538742/)) | Neutral | 07 Dec 2026 - 12:22 |

_Last updated: 07 Dec 2026 - 17:58 | Entries: 8 | Requests: 1 | Retries: 0 | [Raw JSON](data/2026-12-07.json)_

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
