<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Nguyễn Hồng Giang — Java Backend / Full-stack Intern · Hanoi, Vietnam" />
</p>

# Hi, I'm Nguyễn Hồng Giang

I'm an IT student in **Hanoi, Vietnam**, seeking a **part-time Java Backend / Full-stack internship**. I work with **Java 17, Spring Boot, REST APIs, and SQL**.

My portfolio focuses on transaction boundaries, concurrency, validation, authorization and automated tests. **YangHomestay** and **RunwayStudio** are my two flagship development priorities: hospitality booking and fashion commerce. My Java work uses Spring Boot; YangHomestay currently preserves its PHP/PostgreSQL application while Java migration candidates remain separate. **CourtMate** adds Android Java experience.

[Email](mailto:nguyenhonggiang.profile@gmail.com) · [Featured projects](#featured-projects) · [More projects](docs/PROJECTS.md)

## Featured projects

| Project | Technical focus |
| --- | --- |
| [YangHomestay](#1-yanghomestay) | PostgreSQL booking RPC, server-side pricing, customer-scoped retries |
| [RunwayStudio](#2-runwaystudio) | Spring Boot, inventory transactions, order returns, MySQL |
| [YangSlots](#3-yangslots) | Spring JDBC, reservation concurrency, idempotency |
| [CourtMate](#courtmate) | Android Java, SQLite, FastAPI integration |
| [YangRent](https://github.com/nguyenhonggiang2407/YangRent) | FastAPI, record ownership, rental workflows |
| [DeskCraft](#deskcraft) | React, TypeScript, accessible browser interactions |


### 1. YangHomestay

Hanoi homestay booking with availability by date, server-side pricing, and booking history. PostgreSQL locks the unit when accepting a booking, rechecks availability, and stores the price of each night at the time of booking.

PHP · JavaScript · Supabase PostgreSQL

[Repository](https://github.com/nguyenhonggiang2407/YangHomestay) · [Booking walkthrough](https://github.com/nguyenhonggiang2407/YangHomestay/blob/main/docs/architecture.md) · [Verification and limits](https://github.com/nguyenhonggiang2407/YangHomestay/blob/main/docs/verification.md) · [Demo](https://yanghomestay.helioho.st/)

The current [upgrade candidate](https://github.com/nguyenhonggiang2407/YangHomestay/pull/15) adds customer-scoped retry receipts, a 90-night work limit, quote/booking rule parity and an accessible room gallery. The disposable PHP/PostgREST/PostgreSQL checks and remaining deployment limits are documented with the candidate.

### 2. RunwayStudio

Fashion storefront with a private wardrobe and cash-on-delivery checkout. The backend locks inventory rows before writing the order, inventory changes, and order history in one transaction. MySQL acceptance tests cover buyers competing for the last item, checkout retries, and stock restoration after cancellation.

Java 17 · Spring Boot · Spring Data JPA · Flyway · MySQL / H2

[Repository](https://github.com/nguyenhonggiang2407/RunwayStudio) · [Checkout walkthrough](https://github.com/nguyenhonggiang2407/RunwayStudio/blob/main/docs/ARCHITECTURE.md#checkout-đường-đọc-mã-và-bằng-chứng) · [MySQL tests](https://github.com/nguyenhonggiang2407/RunwayStudio/blob/main/src/test/java/vn/runway/store/MySqlAcceptanceIT.java) · [CI](https://github.com/nguyenhonggiang2407/RunwayStudio/actions/workflows/ci.yml) · [Demo](https://runwaystudio-portfolio-demo.onrender.com)

The project builds on an inherited storefront. Unverified inherited catalog images have been retired from the current source; attribution documents the inherited code and the replacement illustrations. [Attribution](https://github.com/nguyenhonggiang2407/RunwayStudio/blob/main/docs/ATTRIBUTION.md)

The current [upgrade candidate](https://github.com/nguyenhonggiang2407/RunwayStudio/pull/29) adds a full-order return workflow, exactly-once stock restoration, simulated refund records and paged order history. Refunds do not move money. Candidate verification and public deployment are recorded separately.

### 3. YangSlots

Resource booking with five-minute holds. When time windows overlap, the backend checks peak concurrent usage before accepting a hold. Tests cover competing requests, expired holds, and retries with the same request key.

Java 17 · Spring Boot · Spring JDBC · H2 · Docker

[Repository and local setup](https://github.com/nguyenhonggiang2407/YangSlots) · [Booking service](https://github.com/nguyenhonggiang2407/YangSlots/blob/main/src/main/java/vn/yang/slots/BookingService.java) · [Reservation tests](https://github.com/nguyenhonggiang2407/YangSlots/blob/main/src/test/java/vn/yang/slots/ReservationsTest.java) · [CI](https://github.com/nguyenhonggiang2407/YangSlots/actions/workflows/ci.yml) · Public deployment not verified; use local setup

The repository preserves the original DTDD branch history and credits its MIT reference. [Source credits](https://github.com/nguyenhonggiang2407/YangSlots/blob/main/NOTICE.md)

## Full-stack and integration projects

| Project | Stack and review focus | Evidence and demo |
| --- | --- | --- |
| **[YangRent](https://github.com/nguyenhonggiang2407/YangRent)** | React, FastAPI, SQLAlchemy, PostgreSQL / SQLite. Rental requests, backend role checks and record ownership. | [CI](https://github.com/nguyenhonggiang2407/YangRent/actions/workflows/ci.yml) · [Demo](https://yangrent-portfolio-demo.onrender.com/) |
| **[CampusDesk](https://github.com/nguyenhonggiang2407/CampusDesk)** | React, TypeScript, Express, SQLite. Student/staff ticket workflows, private notes and version-based edit conflict checks. | [CI](https://github.com/nguyenhonggiang2407/CampusDesk/actions/workflows/ci.yml) · [Demo](https://giang-campusdesk.onrender.com) |
| **[YangHooks](https://github.com/nguyenhonggiang2407/YangHooks)** | Node.js, SQLite. Local webhook lab with HMAC verification, replay checks, and signing key rotation. | [CI](https://github.com/nguyenhonggiang2407/YangHooks/actions/workflows/ci.yml) · [Source credits](https://github.com/nguyenhonggiang2407/YangHooks/blob/main/NOTICE.md) |
| **[PocketLedger](https://github.com/nguyenhonggiang2407/PocketLedger)** | React, TypeScript, Express, SQLite. Personal income, expenses, category budgets and CSV export. Integer USD cents, account-scoped records and transactional budget copying. | [Setup](https://github.com/nguyenhonggiang2407/PocketLedger#chạy-ở-máy-cá-nhân) · [CI](https://github.com/nguyenhonggiang2407/PocketLedger/actions/runs/41666708368) · [Verification](https://github.com/nguyenhonggiang2407/PocketLedger/blob/main/docs/portfolio-verification.md) |

Render demos can take time to start. Use fictional details because temporary H2 and SQLite data can reset. YangRent uses mock payments. The repositories document test coverage and the scope of the demos. [YangRent source and image credits](https://github.com/nguyenhonggiang2407/YangRent/blob/main/docs/source-notice.md) · [YangHomestay image credits](https://github.com/nguyenhonggiang2407/YangHomestay/blob/main/docs/image-sources.md)

## Android Java project

### [CourtMate](https://github.com/nguyenhonggiang2407/CourtMate)

Java/XML/SQLite Android court-management app with a separate Python/FastAPI booking API. The published 2.2.0 demo has a checked APK: **39 Android unit tests and 16 API tests passed**. Installed and opened first-time Admin setup on an Android 15/API 35 emulator; sign-in, checkout and cloud end-to-end flows were not tested in this smoke run.

[Download demo APK](https://github.com/nguyenhonggiang2407/CourtMate/releases/download/android-demo-2.2.0-20261203/CourtMate-2.2.0-demo-debug.apk) · [Release and installation guide](https://github.com/nguyenhonggiang2407/CourtMate/releases/tag/android-demo-2.2.0-20261203) · [CI](https://github.com/nguyenhonggiang2407/CourtMate/actions/runs/47061285822) · [Scope and evidence](https://github.com/nguyenhonggiang2407/CourtMate/blob/main/docs/ANDROID_CI_RELEASE.md)

<details>
<summary>CourtMate — actual first launch on an isolated emulator</summary>

<img src="https://raw.githubusercontent.com/nguyenhonggiang2407/CourtMate/b42b3c326435e5dd2f0d999e1e96af9b83c20a6a/docs/screenshots/android-first-launch-api35-20261203.jpg" width="300" alt="CourtMate first Admin setup running on an Android 15 emulator, with empty account fields">

Unedited emulator capture; no account created or physical phone tested. Debug demo, with offline/cloud schedules still separate and no real banking integration. [Screenshot provenance](docs/SCREENSHOTS.md).

</details>

A subsequent [webhook buffering fix](https://github.com/nguyenhonggiang2407/CourtMate/pull/6) was merged on 7 December 2026 after [API and Android CI](https://github.com/nguyenhonggiang2407/CourtMate/actions/runs/47344173020) passed. The previously published APK is unchanged; no new banking integration or release is claimed.

## Desktop Java project

### [YangChat · Yang](https://github.com/nguyenhonggiang2407/Yang)

Java 17 Swing and TCP single-room chat with a member list and manual reconnect. The server supports up to 16 connected clients and defaults to localhost. This desktop networking project has no authentication, TLS, persistent history or cloud service.

[Download demo](https://github.com/nguyenhonggiang2407/Yang/releases/tag/yangchat-v1.0.0) · [Windows x64 ZIP](https://github.com/nguyenhonggiang2407/Yang/releases/download/yangchat-v1.0.0/YangChat-1.0.0-windows-x64.zip) · [Source and setup](https://github.com/nguyenhonggiang2407/Yang) · [CI](https://github.com/nguyenhonggiang2407/Yang/actions/runs/47054433036) · [Verification](https://github.com/nguyenhonggiang2407/Yang/blob/master/docs/VALIDATION.md)

Developed in the existing Yang repository, retaining its earlier Java coursework and history. The Windows portable demo includes its Java runtime and is unsigned; the alternative Java ZIP needs a Java 17+ desktop runtime. This is a desktop download, not a web demo.

<details>
<summary>YangChat — real Windows portable app with three local clients</summary>

[![YangChat client Chi receiving local test messages with three connected members](https://raw.githubusercontent.com/nguyenhonggiang2407/Yang/2c1cce0137d7bab3d0b51d0234acc8affd2211ac/docs/screenshots/client-chi-three-members.jpg)](https://github.com/nguyenhonggiang2407/Yang/releases/tag/yangchat-v1.0.0)

Unedited native capture from the extracted portable app, using fictional local names/messages. [Screenshot provenance](docs/SCREENSHOTS.md) · [Actual executable and CI checks](https://github.com/nguyenhonggiang2407/Yang/blob/2c1cce0137d7bab3d0b51d0234acc8affd2211ac/docs/VALIDATION.md)

</details>

## Frontend projects

### [DeskCraft](https://github.com/nguyenhonggiang2407/DeskCraft)

A browser-local 2D workspace planner built with React, TypeScript and SVG. Two editable layouts, furniture library, direct pointer/touch movement, resize/rotation handles, grid snapping, placement warnings, undo/redo, JSON backups and PNG export. Mobile library/inspector drawers support keyboard focus and reduced motion.

[Live app](https://nguyenhonggiang2407.github.io/DeskCraft/) · [Source and local setup](https://github.com/nguyenhonggiang2407/DeskCraft) · [CI](https://github.com/nguyenhonggiang2407/DeskCraft/actions/runs/47667497174) · [Verification](https://github.com/nguyenhonggiang2407/DeskCraft/blob/main/docs/VERIFICATION.md)

14 unit tests and 20 Chromium acceptance cases cover geometry, import/storage/history and actual desktop/emulated-touch interactions. It is illustrative 2D planning in pixels, without a Java backend, physical measurements, accounts or cloud sync. Layouts stay in the browser; JSON is the portable backup.

<details>
<summary>DeskCraft — actual running application</summary>

[![DeskCraft workspace with original SVG furniture, captured from the running app](https://raw.githubusercontent.com/nguyenhonggiang2407/DeskCraft/e5b925c4020daf057e471ff46582b7c1bd549b5e/docs/screenshots/deskcraft-desktop.png)](https://nguyenhonggiang2407.github.io/DeskCraft/)

Captured locally by Playwright on 6 December 2026; no generated mockup or product photograph. [Mobile capture and source notices](https://github.com/nguyenhonggiang2407/DeskCraft/blob/main/docs/THIRD_PARTY.md).

</details>

### [REEL · St4](https://github.com/nguyenhonggiang2407/St4)

Personal film watchlist and viewing journal built with JavaScript, HTML and CSS. Add films, record repeat viewings and personal ratings, search/filter the library, and back up or restore JSON. Data stays in the browser; offline support follows a complete first load. This is frontend work, without streaming or cloud synchronization.

[Run locally and features](https://github.com/nguyenhonggiang2407/St4#chạy-trên-máy) · [Live app](https://nguyenhonggiang2407.github.io/St4/) · [CI](https://github.com/nguyenhonggiang2407/St4/actions/runs/47051821391) · [Verification](https://github.com/nguyenhonggiang2407/St4/blob/main/docs/VALIDATION.md) · [Preserved original interface](https://github.com/nguyenhonggiang2407/St4/blob/main/legacy/README.md) · [Media credits](https://github.com/nguyenhonggiang2407/St4/blob/main/docs/MEDIA.md)

The existing St4 repository and its history are retained. New code has a scoped MIT license; the historical interface and external assets retain their original licensing status.

<details>
<summary>REEL — actual public app, empty personal library</summary>

[![REEL personal film journal running on GitHub Pages with an empty library](https://raw.githubusercontent.com/nguyenhonggiang2407/St4/b1f0f580f98d9e2a7834241793787eddbabeaa21/docs/screenshots/reel/live-welcome-desktop.png)](https://nguyenhonggiang2407.github.io/St4/)

Captured from the public app on 3 December 2026. The Spring film frame retains its credited CC BY 4.0 license; the library starts empty. [Screenshot provenance](docs/SCREENSHOTS.md) · [Recorded public checks](https://github.com/nguyenhonggiang2407/St4/blob/b1f0f580f98d9e2a7834241793787eddbabeaa21/docs/VALIDATION.md)

</details>

<details>
<summary>RunwayStudio storefront screenshot</summary>

[![RunwayStudio storefront showing demo products](https://raw.githubusercontent.com/nguyenhonggiang2407/RunwayStudio/6df46211cc4bf6c28f8c850068a189d3c2b38acc/docs/screenshots/home-desktop-1440.png)](https://github.com/nguyenhonggiang2407/RunwayStudio)

</details>

<details>
<summary>PocketLedger budget workspace — real application screenshot</summary>

[![PocketLedger desktop budget interface with fictional local test data](https://raw.githubusercontent.com/nguyenhonggiang2407/PocketLedger/d51f4ae06c75832c8edbb549b02b67d34ec8c7b1/docs/screenshots/budgets-desktop.png)](https://github.com/nguyenhonggiang2407/PocketLedger)

Captured from the running local application, with fictional test data. The linked CI passed at `d51f4ae`; it does not establish the hosted demo's source revision. PocketLedger currently uses USD and has no bank integration, currency conversion or recurring transactions. [Mobile screenshot and provenance](docs/SCREENSHOTS.md) · [Project review](docs/PROJECTS.md#pocketledger-personal-budgeting)

</details>

[See other projects, coursework, and source history](docs/PROJECTS.md)
