# Portfolio index

Existing profile README and docs/PROJECTS.md remain the public catalog. Featured Java/backend evidence: YangSlots, RunwayStudio, CourtMate and Yang. Full-stack: YangHomestay, ApplyFlow, CampusDesk, YangRent, PocketLedger. Integration: YangHooks, YangQueue, YangDocs, YangData. Working shortlist, not a claim of completeness or authorship.

| Project | Feature and branch | Commit | Draft PR | CI evidence |
|---|---|---|---|---|
| ApplyFlow | Browser-only skill matching with explicit lists, no AI service or persistence; `feat/skill-gap-20261204` | `12d71035a6be59d2af70d50852f0e16c89e6d114` | [#3](https://github.com/nguyenhonggiang2407/ApplyFlow/pull/3) | [30 API/unit + 4 browser; build, format and Docker persistence passed](https://github.com/nguyenhonggiang2407/ApplyFlow/actions/runs/47337198291) |
| CampusDesk | Priority and due-date queue filters, scoped by user permissions; responsive filter layout; `feat/queue-triage-20261204` | `89123dd342d2bf327710fc3c9ed2e493ec6ea7cf` | [#5](https://github.com/nguyenhonggiang2407/CampusDesk/pull/5) | [29 API/unit + 8 browser; build, format and non-root Docker persistence passed](https://github.com/nguyenhonggiang2407/CampusDesk/actions/runs/47338443053) |
| Yang | Manual UTF-8 export of visible chat transcript; create-new only, no overwrite; `feat/yangchat-transcript-20261204` | `6edc8bf2f77580f39dd023d926d7ace53c7ced61` | [#2](https://github.com/nguyenhonggiang2407/Yang/pull/2) | [19 Maven tests passed; Java 17 ZIP built](https://github.com/nguyenhonggiang2407/Yang/actions/runs/47337760716) |
| YangDocs | Document-scoped search and Markdown export, combined with pinned filter and workspace ownership; `feat/document-scope-20261204` | `335c7f3b616bc2ed608795869f52d150ee4bbffe` | [#2](https://github.com/nguyenhonggiang2407/YangDocs/pull/2) | [29 API + 4 browser passed (one warning each); pip check, Ruff check/format passed](https://github.com/nguyenhonggiang2407/YangDocs/actions/runs/47338364586) |

These four draft improvements have verified CI but are not public releases. Each project should retain source credits, architecture, evidence, demo limitations and interview walkthrough. No numerical quality score assigned without full rubric evidence.

## Session 02 — additional draft evidence

| Project | Feature / limits | Commit | Draft PR | CI |
|---|---|---|---|---|
| YangLingo | 365-day cap for new SRS intervals; no date migration, DB/browser checks pending; `feat/srs-bounds-ci-20261204` | `5af3e7180793c42807b267b28b00af92f346db86` | [#1](https://github.com/nguyenhonggiang2407/YangLingo/pull/1) | [Both PHP 8.0/8.4 jobs green: 63 PHP syntax checks per job, 21 SRS assertions, adaptive test and JS syntax](https://github.com/nguyenhonggiang2407/YangLingo/actions/runs/47343528289) |
| YangSlots | Shared quarter-hour capacity grid and exact fallback; 500 seeded equivalence schedules; no speed benchmark; `feat/availability-grid-20261204` | `fcca4c0c3c89464c0d0b79a7b3b74393319e4fc4` | [#6](https://github.com/nguyenhonggiang2407/YangSlots/pull/6) | [26 Java + 7 browser passed; Maven, formatting and Docker passed](https://github.com/nguyenhonggiang2407/YangSlots/actions/runs/47343805494) |
| YangData | Stable pagination ties and literal suffix filter; mobile saved report/export acceptance; `feat/stable-pages-suffix-20261204` | `43fdcd32ed3d61844a05f33c61adbdead988fb74` | [#2](https://github.com/nguyenhonggiang2407/YangData/pull/2) | [38 API/unit + 7 browser passed; CI formatting step and Docker smoke passed](https://github.com/nguyenhonggiang2407/YangData/actions/runs/47344116049) |

No new releases. Full source and asset provenance, scores and deployment checks pending.

## Session 03 — draft evidence

| Project | Feature / limits | Commit | Draft PR | CI |
|---|---|---|---|---|
| YangHooks | Owner-scoped metadata-only JSON export, no payload/header/preview/checksum/client identifiers; not anonymization; `feat/metadata-export-20261205` | `dcde1c3c8a55e014f8dfdb202daf989e0861aa82` | [#3](https://github.com/nguyenhonggiang2407/YangHooks/pull/3) | [23 API/unit + 5 browser passed; Docker smoke passed](https://github.com/nguyenhonggiang2407/YangHooks/actions/runs/47461001354) |
| YangQueue | Whitespace/full-width CSV formula protection, recursive finite JSON number validation; not universal spreadsheet safety; `feat/export-data-integrity-20261205` | `522015da02eb939e26763df08f4d50812d5fd8cf` | [#3](https://github.com/nguyenhonggiang2407/YangQueue/pull/3) | [36 API/unit + 5 browser passed; real worker/checksum and Docker smoke passed](https://github.com/nguyenhonggiang2407/YangQueue/actions/runs/47461112577) |
| YangAtlas | Actual-expense category and payer totals, NFC name grouping, unknown payer separate; no debt inference or schema change; `feat/expense-breakdown-20261205` | `1955fb56af6712374f3d596ec5135872b86fee52` | [#2](https://github.com/nguyenhonggiang2407/YangAtlas/pull/2) | [51 native + 21 browser passed; assets and build passed; Pages publishing skipped](https://github.com/nguyenhonggiang2407/YangAtlas/actions/runs/47461257523) |

No release claims. Prior public versions unchanged.
