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

### Today's Awarded Orders (2026-11-30 IST)

| Hour (IST) | Company | Code | Headline | Profit Outlook | Announced At |
| --- | --- | --- | --- | --- | --- |
| 2026-11-30 17:00 | Desco Infratech Ltd | 544387 | Received Order Confirmation from Adani Total Gas Limited for Laying of 3LPE Coated Carbon Steel Pipeline - DODO Bhadaj and BPCL Jahu SBR Road in Ahmedabad, Gujarat of approximately Rs. 9.67 Million ([Link](https://www.bseindia.com/stock-share-price/desco-infratech-ltd/desco/544387/)) | Likely Positive | 30 Nov 2026 - 17:00 |
| 2026-11-30 14:00 | OM Infra Ltd | 531092 | Om Infra hereby informs regarding receipt of letter of Acceptance for Andheri Medium Irrigation Project in Rajasthan from Water Resource Department (WRD), Rajasthan. ([Link](https://www.bseindia.com/stock-share-price/om-infra-ltd/ominfral/531092/)) | Likely Positive | 30 Nov 2026 - 14:06 |
| 2026-11-30 11:00 | Faalcon Concepts Ltd | 544164 | Received new work order from Modern Floor Mills Private Limited for Goodearth Capital Crest located at Plot No. 15, Block B, Lawrence Road, Industrial Area, Delhi - 110035, India for amounting .... ([Link](https://www.bseindia.com/stock-share-price/faalcon-concepts-ltd/faalcon/544164/)) | Likely Positive | 30 Nov 2026 - 11:47 |
| 2026-11-30 10:00 | BEML Ltd | 500048 | We hereby inform you that BEML Limited has received a Letter of Award valued around Rs. 320 Crs. from Coal India Limited for supply of 190 T Mining Dumpers along with maintenance ([Link](https://www.bseindia.com/stock-share-price/beml-ltd/beml/500048/)) | Neutral | 30 Nov 2026 - 10:14 |
| 2026-11-30 09:00 | Dee Development Engineers Ltd | 544198 | The Company has secured two Order of Heat Recovery Steam Generators (HRSG) Piping aggregating to US$ 3.330 million (apprx 30 Crore) ([Link](https://www.bseindia.com/stock-share-price/dee-development-engineers-ltd/deedev/544198/)) | Likely Positive | 30 Nov 2026 - 09:48 |
| 2026-11-30 09:00 | Dilip Buildcon Ltd | 540047 | Dilip Buildcon Limited has been declared as L-1 bidder for 'Development of Satellite Township Phase-l, Package- 2 (Group Housing 01) including allied works at Rakh Gund Aksha, Bemina, Srinagar .... ([Link](https://www.bseindia.com/stock-share-price/dilip-buildcon-ltd/dbl/540047/)) | Neutral | 30 Nov 2026 - 09:46 |

_Last updated: 30 Nov 2026 - 18:14 | Entries: 6 | Requests: 1 | Retries: 0 | [Raw JSON](data/2026-11-30.json)_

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
