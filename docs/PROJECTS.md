# More projects and source history

The [profile README](../README.md#featured-projects) starts with YangHomestay, followed by RunwayStudio and YangSlots for Java backend work. This catalog covers other projects, coursework, and source history.

## Backend companions

| Repository | Focus | Credits |
| --- | --- | --- |
| [YangDocs](https://github.com/nguyenhonggiang2407/YangDocs) | FastAPI, SQLite FTS5; Vietnamese document search, page citations and Markdown export. | [Source notice](https://github.com/nguyenhonggiang2407/YangDocs/blob/main/NOTICE.md) |
| [YangQueue](https://github.com/nguyenhonggiang2407/YangQueue) | Node.js, SQLite; worker threads, leases, bounded retries and private result downloads. | [Source notice](https://github.com/nguyenhonggiang2407/YangQueue/blob/main/NOTICE.md) |
| [YangData](https://github.com/nguyenhonggiang2407/YangData) | Node.js, SQLite; typed CSV imports, parameterized queries and saved reports. | [Source notice](https://github.com/nguyenhonggiang2407/YangData/blob/main/NOTICE.md) |
| [YangLab](https://github.com/nguyenhonggiang2407/YangLab) | Node.js, SQLite; meeting notes, content planning and API specification tools in a shared workspace. | [Source notice](https://github.com/nguyenhonggiang2407/YangLab/blob/main/NOTICE.md) |

YangSlots, YangDocs, YangQueue, YangData, YangHooks and YangLab were extracted from DTDD branches into separate repositories. Their source notices and [migration catalog](https://github.com/nguyenhonggiang2407/DTDD/blob/main/docs/branch-catalog.md) document the original branches, preserved history and reference sources. A new repository does not imply a project was built entirely from scratch.

## Other web applications

| Repository | Scope |
| --- | --- |
| [YangAtlas](https://github.com/nguyenhonggiang2407/YangAtlas) | Browser-based travel planner with reusable trips, offline itineraries, expenses and JSON/CSV/ICS export. |
| [FORME](https://github.com/nguyenhonggiang2407/FORME) | Browser-local wardrobe, outfit builder, weekly planner and packing list. |
| [ApplyFlow](https://github.com/nguyenhonggiang2407/ApplyFlow) | React, TypeScript, Express and SQLite internship application tracker. |
| [PocketLedger](https://github.com/nguyenhonggiang2407/PocketLedger) | React, TypeScript, Express and SQLite personal budgeting application. |
| [YangLingo](https://github.com/nguyenhonggiang2407/YangLingo) | PHP/MySQL vocabulary, spaced review and practice workspace. |
| [YangLocal](https://github.com/nguyenhonggiang2407/YangLocal) | Hanoi city-guide study with a WordPress theme and plugin; fictional demo data. |

Open each repository for its own setup instructions, deployment links, media sources and verification record. Screenshots and recorded test results describe the documented environment and revision, not continuous availability.

### PocketLedger: personal budgeting

[Existing repository and setup](https://github.com/nguyenhonggiang2407/PocketLedger#chạy-ở-máy-cá-nhân) · [Verified source revision](https://github.com/nguyenhonggiang2407/PocketLedger/tree/d51f4ae06c75832c8edbb549b02b67d34ec8c7b1) · [Successful CI](https://github.com/nguyenhonggiang2407/PocketLedger/actions/runs/41666708368) · [Test record and limitations](https://github.com/nguyenhonggiang2407/PocketLedger/blob/main/docs/portfolio-verification.md)

React, TypeScript, Express and SQLite application for income, expenses and category budgets. Account-scoped queries, integer USD cents, full-filter CSV export and transactional copying of budget limits into an empty month are implemented in this repository. It is an existing independent project, separate from the six DTDD extractions listed above.

Requires Node.js 24 or newer. Run `npm ci` and `npm run dev`, then open `http://127.0.0.1:5174`. The repository documents `npm test`, `npm run build` and `npm run test:browser`; its recorded checks cover 19 API/logic tests and five browser tests. The exact source revision above still has successful CI when checked on 3 December 2026; those application tests were not rerun for this profile-only change.

[Desktop screenshot](https://raw.githubusercontent.com/nguyenhonggiang2407/PocketLedger/d51f4ae06c75832c8edbb549b02b67d34ec8c7b1/docs/screenshots/budgets-desktop.png) · [Mobile screenshot](https://raw.githubusercontent.com/nguyenhonggiang2407/PocketLedger/d51f4ae06c75832c8edbb549b02b67d34ec8c7b1/docs/screenshots/budgets-mobile.png) · [MIT license](https://github.com/nguyenhonggiang2407/PocketLedger/blob/main/LICENSE)

The screenshots show the running application with fictional local fixtures. The application currently uses USD; bank integration, currency conversion and recurring transactions are not implemented. The repository's Render Free demo uses temporary SQLite data; this review does not establish its current deployment SHA or a complete production workflow.

## Earlier work and coursework

| Repository | Context |
| --- | --- |
| [DTDD / YangCareer](https://github.com/nguyenhonggiang2407/DTDD) | FastAPI/SQLite CV and job-matching application derived from [TalentBridge](https://github.com/Trinhvhao/TalentBridge); original related project branches remain available. |
| [Yang](https://github.com/nguyenhonggiang2407/Yang) | Java Swing TCP chat coursework using NetBeans / Ant. |
| [Doanwebbangiayphp](https://github.com/nguyenhonggiang2407/Doanwebbangiayphp) | Legacy PHP/MySQL shoe-store coursework; security and database setup require review. |
| [St4](https://github.com/nguyenhonggiang2407/St4) | Static HTML/CSS/JavaScript movie-browsing interface study, without a streaming backend. |

These repositories remain available as learning history. Their scope and limitations should be evaluated from their own documentation rather than treated as production experience.
