# Nguyễn Hồng Giang

Final-year IT student in **Hanoi, Vietnam**, looking for a **part-time Java Backend or Full-stack internship**. I work with Java, Spring Boot, REST APIs and SQL, and use TypeScript and React for web interfaces.

[Email](mailto:nguyenhonggiang.profile@gmail.com) · [Featured projects](#featured-projects) · [Project catalog](docs/PROJECTS.md)

## Featured projects

**YangHomestay** is my flagship product. For Java Backend roles, **RunwayStudio** and **YangSlots** provide direct evidence of Spring Boot, transactions and concurrency testing.

### 1. [YangHomestay](https://github.com/nguyenhonggiang2407/YangHomestay) · PHP, JavaScript, Supabase PostgreSQL

Hanoi homestay booking with server-side prices and availability checks. The PostgreSQL booking function locks the unit before checking overlaps and writing nightly prices. The published PHP architecture is distinct from the [Java Android client under review](https://github.com/nguyenhonggiang2407/YangHomestay/pull/8); the authenticated hosted booking flow has not been verified. In isolated review builds, a PostgreSQL race test verified that only one booking succeeded. A separate PHP/PostgREST test verified session/CSRF, server-side pricing, booking ownership and cancellation/rebooking.

[Architecture](https://github.com/nguyenhonggiang2407/YangHomestay/blob/main/docs/architecture.md) · [Main PHP checks](https://github.com/nguyenhonggiang2407/YangHomestay/actions/runs/42628541499) · [Limits](https://github.com/nguyenhonggiang2407/YangHomestay/blob/main/docs/verification.md) · [Hosted guest catalog](https://yanghomestay.helioho.st/) · [PostgreSQL review](https://github.com/nguyenhonggiang2407/YangHomestay/pull/10) · [PHP booking test](https://github.com/nguyenhonggiang2407/YangHomestay/actions/runs/47743688191/job/146380497461) · [Guest video](https://github.com/nguyenhonggiang2407/YangHomestay/pull/12)

### 2. [RunwayStudio](https://github.com/nguyenhonggiang2407/RunwayStudio) · Java, Spring Boot, MySQL

An inherited fashion storefront extended with checkout and inventory safeguards. The backend locks inventory rows and writes the order, stock changes and history in one transaction. MySQL tests cover the last item, request retries and restoring stock after cancellation.

[Checkout architecture](https://github.com/nguyenhonggiang2407/RunwayStudio/blob/main/docs/ARCHITECTURE.md) · [MySQL tests](https://github.com/nguyenhonggiang2407/RunwayStudio/blob/main/src/test/java/vn/runway/store/MySqlAcceptanceIT.java) · [CI](https://github.com/nguyenhonggiang2407/RunwayStudio/actions/runs/42038940707) · [Source and media rights](https://github.com/nguyenhonggiang2407/RunwayStudio/blob/main/docs/ATTRIBUTION.md) · [Local video on media review branch](https://github.com/nguyenhonggiang2407/RunwayStudio/pull/25)

### 3. [YangSlots](https://github.com/nguyenhonggiang2407/YangSlots) · Java, Spring Boot, JDBC, H2

Resource reservations with five-minute holds. An integration test submits 20 requests for four places and checks for four successful holds, 16 conflicts and four stored reservations. For a reliable walkthrough, run locally, load the sample schedule, and hold the 10:00 slot in Phòng họp Lotus. The hosted booking page opened after a cold start on 7 December; a hosted hold was not tested.

[Local setup](https://github.com/nguyenhonggiang2407/YangSlots#chạy-thử) · [Hosted entry (cold start)](https://yangslots-demo.onrender.com/) · [Concurrency test](https://github.com/nguyenhonggiang2407/YangSlots/blob/main/src/test/java/vn/yang/slots/ReservationsTest.java#L179-L213) · [CI](https://github.com/nguyenhonggiang2407/YangSlots/actions/workflows/ci.yml) · [Source credits](https://github.com/nguyenhonggiang2407/YangSlots/blob/main/NOTICE.md) · [Local booking video](https://github.com/nguyenhonggiang2407/YangSlots/pull/8)

### 4. [CourtMate](https://github.com/nguyenhonggiang2407/CourtMate) · Android Java, SQLite, FastAPI

Six-person pickleball court management project. My assigned work was SQLite and data handling. The **2.2.0 demo** passed 39 Android unit tests and 16 backend tests; Android 15 emulator verification covered installation and first setup, not the whole checkout flow. The Android and cloud schedules are separate in this release, and the QR does not transfer real money.

[APK and setup](https://github.com/nguyenhonggiang2407/CourtMate/releases/tag/android-demo-2.2.0-20261203) · [CI](https://github.com/nguyenhonggiang2407/CourtMate/actions/runs/47061285822) · [Verification scope](https://github.com/nguyenhonggiang2407/CourtMate/blob/main/docs/ANDROID_CI_RELEASE.md)

A subsequent [webhook buffering fix](https://github.com/nguyenhonggiang2407/CourtMate/pull/6) was merged on 7 December 2026 after [API and Android CI](https://github.com/nguyenhonggiang2407/CourtMate/actions/runs/47344173020) passed. The previously published APK is unchanged; no new banking integration or release is claimed.

### 5. [DeskCraft](https://github.com/nguyenhonggiang2407/DeskCraft) · React, TypeScript, SVG

A 2D workspace planner with drag, keyboard controls, undo/redo and JSON/PNG export. Layouts stay in the browser. Published verification records 14 unit tests and 20 Chromium acceptance cases; no account or backend is required.

[Open app](https://nguyenhonggiang2407.github.io/DeskCraft/) · [CI and Pages](https://github.com/nguyenhonggiang2407/DeskCraft/actions/runs/47667497174) · [Verification](https://github.com/nguyenhonggiang2407/DeskCraft/blob/main/docs/VERIFICATION.md) · [Video](https://github.com/nguyenhonggiang2407/DeskCraft/pull/1)

### 6. [YangRent](https://github.com/nguyenhonggiang2407/YangRent) · React, FastAPI, SQLAlchemy

Rental listings and reservation requests with server-side role and ownership checks. The local SQLite integration test covers two competing holds for one room. Payments are simulated; SQLite test results do not establish PostgreSQL production behavior.

[Ownership and setup](https://github.com/nguyenhonggiang2407/YangRent) · [CI](https://github.com/nguyenhonggiang2407/YangRent/actions/workflows/ci.yml) · [Verification](https://github.com/nguyenhonggiang2407/YangRent/blob/main/docs/verification.md) · [Hosted guest catalog](https://yangrent-portfolio-demo.onrender.com/) · [Guest video](https://github.com/nguyenhonggiang2407/YangRent/pull/6)

## Other backend and full-stack work

[CampusDesk](https://github.com/nguyenhonggiang2407/CampusDesk) · [YangHooks](https://github.com/nguyenhonggiang2407/YangHooks) · [PocketLedger](https://github.com/nguyenhonggiang2407/PocketLedger) · [All projects and source history](docs/PROJECTS.md)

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

## Other frontend work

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
<summary>PocketLedger budget workspace — real application screenshot</summary>

[![PocketLedger desktop budget interface with fictional local test data](https://raw.githubusercontent.com/nguyenhonggiang2407/PocketLedger/d51f4ae06c75832c8edbb549b02b67d34ec8c7b1/docs/screenshots/budgets-desktop.png)](https://github.com/nguyenhonggiang2407/PocketLedger)

Captured from the running local application, with fictional test data. The linked CI passed at `d51f4ae`; it does not establish the hosted demo's source revision. PocketLedger currently uses USD and has no bank integration, currency conversion or recurring transactions. [Mobile screenshot and provenance](docs/SCREENSHOTS.md) · [Project review](docs/PROJECTS.md#pocketledger-personal-budgeting)

</details>

[See other projects, coursework, and source history](docs/PROJECTS.md)
