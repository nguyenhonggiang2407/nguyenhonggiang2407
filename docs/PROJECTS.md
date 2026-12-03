# More projects and source history

The [profile README](../README.md#featured-projects) starts with YangHomestay and its Java/Spring Boot booking backend under review, followed by RunwayStudio and YangSlots for Java backend work. This catalog covers other projects, coursework, and source history.

The [YangHomestay 2.0 interface review](https://github.com/nguyenhonggiang2407/YangHomestay/pull/7) includes real local browser evidence and separates verified behavior from hosting and performance work still pending. It is stacked on [integration PR #6](https://github.com/nguyenhonggiang2407/YangHomestay/pull/6); neither is merged into the default branch.

YangHomestay's default branch currently contains PHP/Supabase. Its [Java migration PR](https://github.com/nguyenhonggiang2407/YangHomestay/pull/3) and [Java demo source](https://github.com/nguyenhonggiang2407/YangHomestay/tree/deploy/java-portfolio-demo-2026-11-19/java-backend) are separate review branches. The [Java demo](https://yanghomestay-java-demo.onrender.com/customer/) and [PHP demo](https://yanghomestay.helioho.st/customer/) use separate runtimes and databases. The Java portfolio demo resets on server restart and disables public reception access; see its [deployment scope](https://github.com/nguyenhonggiang2407/YangHomestay/blob/deploy/java-portfolio-demo-2026-11-19/docs/java-demo-deployment.md) and [recorded Java/PostgreSQL CI](https://github.com/nguyenhonggiang2407/YangHomestay/actions/runs/44436759513).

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

## Earlier work and coursework

| Repository | Context |
| --- | --- |
| [DTDD / YangCareer](https://github.com/nguyenhonggiang2407/DTDD) | FastAPI/SQLite CV and job-matching application derived from [TalentBridge](https://github.com/Trinhvhao/TalentBridge); original related project branches remain available. |
| [Yang](https://github.com/nguyenhonggiang2407/Yang) | Java Swing TCP chat coursework using NetBeans / Ant. |
| [Doanwebbangiayphp](https://github.com/nguyenhonggiang2407/Doanwebbangiayphp) | Legacy PHP/MySQL shoe-store coursework; security and database setup require review. |
| [St4](https://github.com/nguyenhonggiang2407/St4) | Static HTML/CSS/JavaScript movie-browsing interface study, without a streaming backend. |

These repositories remain available as learning history. Their scope and limitations should be evaluated from their own documentation rather than treated as production experience.
