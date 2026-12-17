# Changelog

## 1.5.5

### Patch Changes

- [#473](https://github.com/pkallos/wan-monitor/pull/473) [`4f1a5a5`](https://github.com/pkallos/wan-monitor/commit/4f1a5a50ad6a22f66310e0d1af20c47a6aff4db8) Thanks [@pkallos](https://github.com/pkallos)! - Update Effect to 4.2, Foldkit to 0.171, Vite to 8.4 and lucide to 1.91.

## 1.5.4

### Patch Changes

- [#451](https://github.com/pkallos/wan-monitor/pull/451) [`c666aa8`](https://github.com/pkallos/wan-monitor/commit/c666aa8e794dbdbe2d0192cbc2e1443dbe010887) Thanks [@pkallos](https://github.com/pkallos)! - Update Effect to 4.1 and Foldkit to 0.170.

## 1.5.3

### Patch Changes

- [#448](https://github.com/pkallos/wan-monitor/pull/448) [`ee5c9d2`](https://github.com/pkallos/wan-monitor/commit/ee5c9d2a22cbbb2e25f0829c7d6fe83fe426e02e) Thanks [@pkallos](https://github.com/pkallos)! - Update Effect to 4.0.7, which stops the server from hanging when a client disconnects before the response is written.

## 1.5.2

### Patch Changes

- [#438](https://github.com/pkallos/wan-monitor/pull/438) [`d95bbdc`](https://github.com/pkallos/wan-monitor/commit/d95bbdc6d2bd67a503aafed129ac86b5e478331d) Thanks [@pkallos](https://github.com/pkallos)! - The Docker image build no longer hangs on arm64, so releases publish to Docker Hub again.

- [#435](https://github.com/pkallos/wan-monitor/pull/435) [`d1be7fe`](https://github.com/pkallos/wan-monitor/commit/d1be7fef4c5ffbd7a1ab0e84a4fa76a96e15e864) Thanks [@pkallos](https://github.com/pkallos)! - A QuestDB error that reaches the server after its connection was replaced no longer disconnects the new connection.

- [#436](https://github.com/pkallos/wan-monitor/pull/436) [`e9eaa41`](https://github.com/pkallos/wan-monitor/commit/e9eaa410976e657d0958289e1c1cb1000a47a1a1) Thanks [@pkallos](https://github.com/pkallos)! - Read server time through the Effect Clock and replace placebo tests and fixed test sleeps with real assertions.

## 1.5.1

### Patch Changes

- [#433](https://github.com/pkallos/wan-monitor/pull/433) [`9bb32dc`](https://github.com/pkallos/wan-monitor/commit/9bb32dc8c996f2dfa3207edff12925c65984e620) Thanks [@pkallos](https://github.com/pkallos)! - Update effect to 4.0.5 and build the server with tsup 9.

## 1.5.0

### Minor Changes

- [#429](https://github.com/pkallos/wan-monitor/pull/429) [`67a46fb`](https://github.com/pkallos/wan-monitor/commit/67a46fb9578ce567e6ded95a620fc9f96ad5c9f2) Thanks [@pkallos](https://github.com/pkallos)! - Outages, uptime and the availability ribbon are now computed from each host's pings over time, so ping history recorded before 1.1.0 no longer shows thousands of zero-second outages. Uptime is now a share of monitored time. Each ping records its duration in a new `duration_ms` column, and `meta.observedCycles` (a cycle count) is replaced by `meta.observedSeconds`. `/api/summary` no longer returns the range's uptime, availability and coverage; `/api/connectivity-status` returns all three.

## 1.4.0

### Minor Changes

- [#421](https://github.com/pkallos/wan-monitor/pull/421) [`a1efae4`](https://github.com/pkallos/wan-monitor/commit/a1efae43fe2d5041a3d56ddd351fdd84326bfc70) Thanks [@pkallos](https://github.com/pkallos)! - Apply LOG_LEVEL, keep the password and JWT secret out of logs, and ping once at boot instead of twice; startup now fails on an invalid LOG_LEVEL or a JWT_EXPIRES_IN with no unit (use 24h or 3600s, not 86400000)

- [#427](https://github.com/pkallos/wan-monitor/pull/427) [`3e2e5af`](https://github.com/pkallos/wan-monitor/commit/3e2e5afe908e234469080bf491a6cfb9f7dee7a2) Thanks [@pkallos](https://github.com/pkallos)! - Treat speed tests that older versions stored as 0 as missing readings in averages, the speed chart and the last-test label, and add DB_QUERY_TIMEOUT (25 seconds by default) so long date ranges over a large history no longer fail at 5 seconds

- [#422](https://github.com/pkallos/wan-monitor/pull/422) [`e527478`](https://github.com/pkallos/wan-monitor/commit/e527478f7b5fbd83c3a5cc6e448e4991a0b110b1) Thanks [@pkallos](https://github.com/pkallos)! - Return data endpoint errors as tagged JSON bodies (a 503 is now `{ _tag: "DbUnavailable", message }`, and a 500 is `InternalError` without database error text), and fail a query whose stored rows don't match the declared schema instead of coercing them

### Patch Changes

- [#418](https://github.com/pkallos/wan-monitor/pull/418) [`34e482d`](https://github.com/pkallos/wan-monitor/commit/34e482d5a706d8ddf97885c1deaa8aaa887286fe) Thanks [@pkallos](https://github.com/pkallos)! - Stop redrawing the dashboard on every mouse move, scroll and key press, and keep the "Updated" and "Last checked" times counting up on their own

- [#425](https://github.com/pkallos/wan-monitor/pull/425) [`856b9e7`](https://github.com/pkallos/wan-monitor/commit/856b9e781cdded52874662dc611a112de2b6489c) Thanks [@pkallos](https://github.com/pkallos)! - Send the security headers on every response, including static assets and errors, and drop X-XSS-Protection and the forced upgrade header on /api

- [#426](https://github.com/pkallos/wan-monitor/pull/426) [`c63c55b`](https://github.com/pkallos/wan-monitor/commit/c63c55b7742fb79c0f7cef1180e4cafd5d23d444) Thanks [@pkallos](https://github.com/pkallos)! - Stop sending an empty `Authorization` header with every request when sign-in is disabled

## 1.3.2

### Patch Changes

- [#408](https://github.com/pkallos/wan-monitor/pull/408) [`4fb6401`](https://github.com/pkallos/wan-monitor/commit/4fb6401394d364a6b79d80f2125d89a56078a02e) Thanks [@pkallos](https://github.com/pkallos)! - Stop the server crashing when QuestDB comes back after an outage, and resume pings within the write timeout instead of stalling

- [#406](https://github.com/pkallos/wan-monitor/pull/406) [`8ade49f`](https://github.com/pkallos/wan-monitor/commit/8ade49f5da81ebf969d5ed89a5946984b4967586) Thanks [@pkallos](https://github.com/pkallos)! - Sign sessions with a random secret generated at each start, instead of a public default, when JWT_SECRET is unset; installs that set a password without JWT_SECRET now log users out on every restart until it is set. Login credentials are compared in constant time.

- [#407](https://github.com/pkallos/wan-monitor/pull/407) [`86dd044`](https://github.com/pkallos/wan-monitor/commit/86dd044e42d8c0541c4d1dc107e4be0802ca3f12) Thanks [@pkallos](https://github.com/pkallos)! - Keep reconnecting to QuestDB after repeated connection loop crashes.

- [#410](https://github.com/pkallos/wan-monitor/pull/410) [`48b0567`](https://github.com/pkallos/wan-monitor/commit/48b0567b782c7540f117c80149868ce9f0f7becd) Thanks [@pkallos](https://github.com/pkallos)! - Retry failed chart loads on the next refresh, keep you signed in and offer Retry when the server is unreachable on reload, and fail the Docker build on a bad QuestDB download

- [#415](https://github.com/pkallos/wan-monitor/pull/415) [`092b586`](https://github.com/pkallos/wan-monitor/commit/092b5862b7d9fb42278540fe3baa0548afe18c61) Thanks [@pkallos](https://github.com/pkallos)! - Stop slow queries from taking the API offline, keep pinging when QuestDB drops mid-write, flush pending metrics when the server is stopped, and log lost ping writes instead of counting them as failed pings.

- [#414](https://github.com/pkallos/wan-monitor/pull/414) [`605af39`](https://github.com/pkallos/wan-monitor/commit/605af3914587c178a405fea2da91357a4065660c) Thanks [@pkallos](https://github.com/pkallos)! - Reject malformed or reversed time ranges and bad limits with a 400 on the metrics, speed test history and connectivity status routes, run speed tests one at a time and stop the speedtest CLI when a test times out, and leave a missing speed test measurement empty instead of storing 0.

## 1.3.1

### Patch Changes

- [#365](https://github.com/pkallos/wan-monitor/pull/365) [`9a3c1d3`](https://github.com/pkallos/wan-monitor/commit/9a3c1d3cebb93f9ed95102f8441c9e872595305a) Thanks [@pkallos](https://github.com/pkallos)! - Fix outage durations that ran about a thousand ping cycles too long on databases whose metrics table has nanosecond timestamps, end each outage at the ping cycle that recorded its recovery, and add versioned startup migrations that rebuild such a table into the declared schema.

## 1.3.0

### Minor Changes

- [#352](https://github.com/pkallos/wan-monitor/pull/352) [`708c6b3`](https://github.com/pkallos/wan-monitor/commit/708c6b34f846408a937425b801e10bc78182b0da) Thanks [@pkallos](https://github.com/pkallos)! - Add read-only summary and outage log endpoints, and report the ping and speed test intervals from `/api/ping/hosts`.

### Patch Changes

- [#353](https://github.com/pkallos/wan-monitor/pull/353) [`5968f59`](https://github.com/pkallos/wan-monitor/commit/5968f59250e9b1d8145c3d5a7720adbfe799937a) Thanks [@pkallos](https://github.com/pkallos)! - Add a live status field, an availability ribbon with lettered incident chips, a stat rail, an incidents log, per-host stats, and 24h/7d/30d uptime to the dashboard.

- [#351](https://github.com/pkallos/wan-monitor/pull/351) [`6387bb8`](https://github.com/pkallos/wan-monitor/commit/6387bb84ed3f2f8be6b43fa14a14f9809f90fa4b) Thanks [@pkallos](https://github.com/pkallos)! - Add quick range buttons, an overflow menu with Light, Dark and System themes, loading skeletons, and a single error banner with Retry to the dashboard.

- [#354](https://github.com/pkallos/wan-monitor/pull/354) [`12960fd`](https://github.com/pkallos/wan-monitor/commit/12960fdb7841eb360e3a2cc01971deedf164d7ea) Thanks [@pkallos](https://github.com/pkallos)! - Draw packet loss as bars, show the latency p50 with a p95 band and an optional line per host, brush the latency chart to narrow the page's range, plot speed tests as points with medians and describe the newest speed test or bucket average as a sentence, describe each chart to screen readers and say so when it has no data, and compute the /api/metrics bucket averages for latency, jitter and packet loss as means of per-cycle means, which changes the figures aggregated rows return.

- [#350](https://github.com/pkallos/wan-monitor/pull/350) [`9e4556f`](https://github.com/pkallos/wan-monitor/commit/9e4556fe33f89d3a89ba1ff70d3d58bf2aad3880) Thanks [@pkallos](https://github.com/pkallos)! - Refresh the dashboard look with a new light and dark palette, Figtree typography, lucide icons, and charts themed from the same color tokens.

## 1.2.5

### Patch Changes

- [#336](https://github.com/pkallos/wan-monitor/pull/336) [`98acc96`](https://github.com/pkallos/wan-monitor/commit/98acc96f958659f6175c028aea19a0a0950f1608) Thanks [@pkallos](https://github.com/pkallos)! - Upgrade to Effect 4.0.0 stable and Foldkit 0.165.0.

## 1.2.4

### Patch Changes

- [#328](https://github.com/pkallos/wan-monitor/pull/328) [`1850176`](https://github.com/pkallos/wan-monitor/commit/18501764dfaa8af77ad326e2a8c51f794e0bd83d) Thanks [@pkallos](https://github.com/pkallos)! - Upgrade Effect ecosystem to 4.0.0-rc.115, Foldkit to 0.160.0, Vitest to 5.0.1, and update workspace dependencies.

## 1.2.3

### Patch Changes

- [#298](https://github.com/pkallos/wan-monitor/pull/298) [`fbf7e80`](https://github.com/pkallos/wan-monitor/commit/fbf7e80727b6117e235a2b485659d9fbff3a0fd5) Thanks [@pkallos](https://github.com/pkallos)! - Upgrade TypeScript to 7.0.2 across the workspace, removing the now-deprecated `baseUrl` tsconfig option and adding explicit `@types/node` to apps/web for the new empty-by-default `types` array.

## 1.2.2
### Patch Changes



- [#282](https://github.com/pkallos/wan-monitor/pull/282) [`d5932dd`](https://github.com/pkallos/wan-monitor/commit/d5932dd6fb87401702609d39cf1637a4ce934ae8) Thanks [@pkallos](https://github.com/pkallos)! - Switch release automation from release-please to Changesets, and retire Turborepo in favor of `pnpm -r`. Release tags now use the `vX.Y.Z` format going forward.

## [1.2.1](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v1.2.0...wan-monitor-v1.2.1) (2026-08-04)


### Bug Fixes

* **web:** make chart x-axis labels adapt to window size and tick tier ([#277](https://github.com/pkallos/wan-monitor/issues/277)) ([ec2ae48](https://github.com/pkallos/wan-monitor/commit/ec2ae480b41b0237fa70c2e280bf2a23b4247e46))

## [1.2.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v1.1.1...wan-monitor-v1.2.0) (2026-08-04)


### Features

* **web:** add a live connectivity indicator decoupled from the date range ([#275](https://github.com/pkallos/wan-monitor/issues/275)) ([7eaa61c](https://github.com/pkallos/wan-monitor/commit/7eaa61c2a7a362375c6f9745979cc17416ece9bd))


### Bug Fixes

* **web:** stop drawing a point marker on every packet loss sample ([#274](https://github.com/pkallos/wan-monitor/issues/274)) ([fee4cef](https://github.com/pkallos/wan-monitor/commit/fee4cefb6daf8a2f2fdedfdc5bfc46df4d5508b3))

## [1.1.1](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v1.1.0...wan-monitor-v1.1.1) (2026-08-03)


### Bug Fixes

* **monitoring:** require a minimum share of degraded cycles per bucket ([#266](https://github.com/pkallos/wan-monitor/issues/266)) ([ff09a29](https://github.com/pkallos/wan-monitor/commit/ff09a299ed41d3c4a54542499958559c9279fa08))
* **web:** plot 0% packet loss as a visible point, not a bare line ([#268](https://github.com/pkallos/wan-monitor/issues/268)) ([78861e8](https://github.com/pkallos/wan-monitor/commit/78861e8296721fc7428668d723325831f208b561))
* **web:** support tap-to-show on the connectivity segment tooltip ([#267](https://github.com/pkallos/wan-monitor/issues/267)) ([6b5379a](https://github.com/pkallos/wan-monitor/commit/6b5379a2ba27c35251079bd73427ec3f5eb61da1))
* **web:** use 1h rollup granularity for 30-day windows ([#265](https://github.com/pkallos/wan-monitor/issues/265)) ([c41d5cd](https://github.com/pkallos/wan-monitor/commit/c41d5cd35ca6c7c44109ff6350e676fa61864be0))

## [1.1.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v1.0.0...wan-monitor-v1.1.0) (2026-08-03)


### Features

* **web:** replace the fixed time-range buttons with a calendar date range picker ([#256](https://github.com/pkallos/wan-monitor/issues/256)) ([76c0c4f](https://github.com/pkallos/wan-monitor/commit/76c0c4f06187d6bccce521854ce14e790ad6ebe3))


### Bug Fixes

* bootstrap fresh worktrees in the post-checkout hook ([#252](https://github.com/pkallos/wan-monitor/issues/252)) ([1e7c94d](https://github.com/pkallos/wan-monitor/commit/1e7c94d90d77569f53a7e94835068925148f9954))
* **deps:** fully ignore vitest in dependabot, ungrouping wasn't enough ([2412d04](https://github.com/pkallos/wan-monitor/commit/2412d0458fc238301df53f69a2b8235288e8281e))
* **deps:** stop grouping vitest across mismatched workspace majors ([bdde72c](https://github.com/pkallos/wan-monitor/commit/bdde72c29013e0a104e745d773d10c21e4920663))
* **monitoring:** quorum-based connectivity classification and average latency ([#253](https://github.com/pkallos/wan-monitor/issues/253)) ([d620613](https://github.com/pkallos/wan-monitor/commit/d62061317ebc597e33bd427e186ca443f9977058))
* **server:** bind the HTTP listener to the configured host, raise test coverage across the monorepo ([#257](https://github.com/pkallos/wan-monitor/issues/257)) ([76b3c9d](https://github.com/pkallos/wan-monitor/commit/76b3c9df3da65dbff0892c8fa9fe5d53226c3357))
* **web:** float the connectivity segment tooltip instead of pushing content down ([#255](https://github.com/pkallos/wan-monitor/issues/255)) ([ae7e669](https://github.com/pkallos/wan-monitor/commit/ae7e66914220553eec27bb27f5640cf43301d6a3))
* **web:** honor SERVER_PORT and PORT in the dev server ([#254](https://github.com/pkallos/wan-monitor/issues/254)) ([12ec4f5](https://github.com/pkallos/wan-monitor/commit/12ec4f56ee1953c14b848a6642802f1d300e18e4))
* **web:** stop the speed chart legend from overlapping the x-axis ([9bbc04a](https://github.com/pkallos/wan-monitor/commit/9bbc04a1c60675bac84ee33e670a3b4dcbfae08c))

## [1.0.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.9.0...wan-monitor-v1.0.0) (2026-07-27)


### ⚠ BREAKING CHANGES

* release with effect-ts and foldkit

### Features

* release with effect-ts and foldkit ([a6c024a](https://github.com/pkallos/wan-monitor/commit/a6c024a42784545e3edd1d482a89192ec223317a))

## [0.9.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.8.1...wan-monitor-v0.9.0) (2026-07-06)


### Features

* replace mutable let state with Ref&lt;Stats&gt; and fold Config into ConfigService ([#212](https://github.com/pkallos/wan-monitor/issues/212)) ([1326d1f](https://github.com/pkallos/wan-monitor/commit/1326d1f27298a1e648b98a7c9608775f29e95d07))
* replace string HTTP errors with typed Schema.TaggedError in auth/health/ping ([#210](https://github.com/pkallos/wan-monitor/issues/210)) ([d3105f3](https://github.com/pkallos/wan-monitor/commit/d3105f3d8f8958a2e56f11b9cc9a461f5f66f9a8))


### Bug Fixes

* make speedtest isRunning guard atomic and interruption-safe ([#208](https://github.com/pkallos/wan-monitor/issues/208)) ([358abeb](https://github.com/pkallos/wan-monitor/commit/358abeb266f26d720ceec095835aecd8443e6130))
* replace _tag comparisons with type guards (PHI-148) and direct clock reads with Clock service (PHI-156) ([#214](https://github.com/pkallos/wan-monitor/issues/214)) ([16e0f09](https://github.com/pkallos/wan-monitor/commit/16e0f09db5836077171ced81759c62283a08d0eb))


### Performance Improvements

* reuse single ManagedRuntime in web Effect bridge ([#207](https://github.com/pkallos/wan-monitor/issues/207)) ([fba233f](https://github.com/pkallos/wan-monitor/commit/fba233f54f052415cfb6ddcaabebd90d34fa14ad))

## [0.8.1](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.8.0...wan-monitor-v0.8.1) (2026-07-04)


### Bug Fixes

* harden worktree bootstrap pnpm and PATH resolution ([0c58937](https://github.com/pkallos/wan-monitor/commit/0c58937a622ddd06f41b0b04d01f477ad888b8ff))
* harden worktree bootstrap pnpm and PATH resolution ([0987f8f](https://github.com/pkallos/wan-monitor/commit/0987f8f76679a48e66f66095481cbd425a048cd6))
* use native process.loadEnvFile instead of bundled dotenv ([#202](https://github.com/pkallos/wan-monitor/issues/202)) ([d6bc2a5](https://github.com/pkallos/wan-monitor/commit/d6bc2a5e1adaeb8cc9257ccdb80809ab4dac2219))

## [0.8.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.7.0...wan-monitor-v0.8.0) (2026-07-04)


### Features

* add Playwright E2E + local integration test infrastructure with isolated QuestDB ([9398cbc](https://github.com/pkallos/wan-monitor/commit/9398cbc4a553adf2b5a5f12cd52899d7a9dea986))
* bootstrap and migrate QuestDB schema from a single source of truth ([77306f3](https://github.com/pkallos/wan-monitor/commit/77306f327572ccf3ebf40d86ee131736595d85b1))
* bootstrap and migrate QuestDB schema from a single source of truth ([10cbfec](https://github.com/pkallos/wan-monitor/commit/10cbfec8d0dad46248bb783b3ce8f6bb6f869a7f))
* bootstrap worktrees via Windsurf post_setup_worktree hook ([843ce6e](https://github.com/pkallos/wan-monitor/commit/843ce6e1014d7bce30e73ad7ec2076e9b2cd1a14))
* bootstrap worktrees via Windsurf post_setup_worktree hook ([7051cf8](https://github.com/pkallos/wan-monitor/commit/7051cf8cce3b508930ba3635d2ed6ac4b9b719fd))
* Playwright E2E + local integration test infrastructure with isolated QuestDB ([86e29b9](https://github.com/pkallos/wan-monitor/commit/86e29b93e17251b54974b2b6fbf8d1c02486d30c))


### Bug Fixes

* correct connectivity status classification and document uptime semantics (PHI-140) ([10ddf0b](https://github.com/pkallos/wan-monitor/commit/10ddf0bc07659c50df067a2441f058a13ae11d6f))
* correct connectivity status classification and document uptime semantics (PHI-140) ([8db9f59](https://github.com/pkallos/wan-monitor/commit/8db9f59d19f72419e1a03adb74aee025a77a10c6))
* override lzma-native to skip native build (PHI-145) ([81906f3](https://github.com/pkallos/wan-monitor/commit/81906f3617e95a04f72e0ff8dc5507a108060ad2))
* override lzma-native to skip native build (PHI-145) ([1a3025a](https://github.com/pkallos/wan-monitor/commit/1a3025afde7af36aa0c48ff0c203864c09d28962))
* persist theme selection across page reloads ([5a40247](https://github.com/pkallos/wan-monitor/commit/5a40247888e20c6796b84a07cdef3cc75e6a933e))
* persist theme selection across page reloads ([a6471e7](https://github.com/pkallos/wan-monitor/commit/a6471e7c1bbaf1ebf03fea816f43571ec7fdacbb))
* scope last-updated e2e locator to avoid strict-mode violation ([defebe9](https://github.com/pkallos/wan-monitor/commit/defebe9207cc216a121c62b5e5d265d052d1dcb4))
* scope last-updated e2e locator to avoid strict-mode violation ([b2cbd68](https://github.com/pkallos/wan-monitor/commit/b2cbd68d1a19fb401c0b84113b568b4957d7b91f))
* surface DB-unavailable banner via real 503 contract ([5783c19](https://github.com/pkallos/wan-monitor/commit/5783c19f82286b7ee0047608072bd3d2b74b9558))
* surface DB-unavailable banner via real 503 contract ([bf28448](https://github.com/pkallos/wan-monitor/commit/bf28448a7baa8e987c17005e58c905edb368a6e3))
* use pg.Pool for concurrent QuestDB reads; add PHI-93 smoke test ([55ec077](https://github.com/pkallos/wan-monitor/commit/55ec07787af9ed34589606b6deb7d949d50fd82c))
* use pg.Pool for concurrent QuestDB reads; add PHI-93 smoke test ([618b02c](https://github.com/pkallos/wan-monitor/commit/618b02c056f907a063c83bb1f38ecd2331ed261d))

## [0.7.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.6.2...wan-monitor-v0.7.0) (2026-07-02)


### Features

* add integration tests for /metrics endpoint aggregation (PHI-97) ([#146](https://github.com/pkallos/wan-monitor/issues/146)) ([4b6270b](https://github.com/pkallos/wan-monitor/commit/4b6270b88a82b9eb1b973820ddc82dbca464044d))
* add integration tests for connectivity-status endpoint ([6875fac](https://github.com/pkallos/wan-monitor/commit/6875facfbf13bf70bfba8b0b2912f06dd6d861ac))
* add integration tests for connectivity-status endpoint ([0cd5cf2](https://github.com/pkallos/wan-monitor/commit/0cd5cf28d29e06c09c6c33969fb03ee123b94cc8))
* automate Docker publishing on release-please tag creation ([210e9d2](https://github.com/pkallos/wan-monitor/commit/210e9d26d16fa7767a31070cd8e4acf7134793cd))


### Bug Fixes

* adjust integration test expectations for QuestDB SAMPLE BY behavior ([0eca631](https://github.com/pkallos/wan-monitor/commit/0eca631c51fc7bd3871ac34132e014cf1bf0f230))
* make integration seed deterministic by polling row count ([ec706cf](https://github.com/pkallos/wan-monitor/commit/ec706cf765753a8d9f835776e9cafc5a765e1e34))
* make integration seed deterministic by polling row count ([39c1d60](https://github.com/pkallos/wan-monitor/commit/39c1d6057df9b07ea3363f6be914cea5d3ebe4ab))
* make QuestDB integration tests reliable and fast ([c18818b](https://github.com/pkallos/wan-monitor/commit/c18818b03e5c7a9e8842950690686d525187d5a2))
* relax integration test assertions for QuestDB timing ([1da6edc](https://github.com/pkallos/wan-monitor/commit/1da6edc66743f33fe22b1774bd7847bef62db482))

## [0.6.2](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.6.1...wan-monitor-v0.6.2) (2026-01-07)


### Bug Fixes

* improve type safety in usePersistedTimeRange validation ([#132](https://github.com/pkallos/wan-monitor/issues/132)) ([6b3063a](https://github.com/pkallos/wan-monitor/commit/6b3063a68c2f2c25aa93ea852316c0ce94b30d75))
* optimize Docker build cache for cross-runner persistence ([#129](https://github.com/pkallos/wan-monitor/issues/129)) ([e043999](https://github.com/pkallos/wan-monitor/commit/e043999ca9854cebc0676df16d663c261ebf0ce1))
* remove NullOr from metrics schema and redundant manual types ([#127](https://github.com/pkallos/wan-monitor/issues/127)) ([201dccb](https://github.com/pkallos/wan-monitor/commit/201dccb9f646c8aef123c24690b79273b5d774ce))
* remove unnecessary typecasts in speedtest.test.ts after instanceof checks ([#134](https://github.com/pkallos/wan-monitor/issues/134)) ([21ae903](https://github.com/pkallos/wan-monitor/commit/21ae9032cd0e170cbb112c6dc3e1dbfb725e514d))
* replace DOM element typecast with proper null handling in main.tsx ([#131](https://github.com/pkallos/wan-monitor/issues/131)) ([bd9c10e](https://github.com/pkallos/wan-monitor/commit/bd9c10ea83933c278f7c1709e54e773c83260ac0))
* replace unsafe DB_PROTOCOL typecast with runtime validation ([#133](https://github.com/pkallos/wan-monitor/issues/133)) ([9928091](https://github.com/pkallos/wan-monitor/commit/9928091b1c36980663e04aa67ca4c375412b24ae))
* resolve Effect typecheck warnings from effect-language-service ([#136](https://github.com/pkallos/wan-monitor/issues/136)) ([f61d632](https://github.com/pkallos/wan-monitor/commit/f61d632c915a37971de14219c216c994bff65c7e))
* update server index path references after directory refactor ([#137](https://github.com/pkallos/wan-monitor/issues/137)) ([3f303a7](https://github.com/pkallos/wan-monitor/commit/3f303a760bab2d7c8866cfe4ee682fc76d3982af))

## [0.6.1](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.6.0...wan-monitor-v0.6.1) (2026-01-06)


### Bug Fixes

* convert null to undefined for optional speedtest fields ([#125](https://github.com/pkallos/wan-monitor/issues/125)) ([b06902a](https://github.com/pkallos/wan-monitor/commit/b06902a13eeaff806d7971710b989c7bd4b79026))

## [0.6.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.5.6...wan-monitor-v0.6.0) (2026-01-06)


### Features

* migrate web API client to Effect-TS HttpApiClient ([a126783](https://github.com/pkallos/wan-monitor/commit/a126783ed474bc6dc693b16bbd57d179a3bb879c))
* migrate web API client to Effect-TS HttpApiClient ([bd8162c](https://github.com/pkallos/wan-monitor/commit/bd8162c4bb463f4d02e96f942030e9b17fdb38ff))


### Bug Fixes

* reduce ping interval from 60s to 30s for better granularity ([#124](https://github.com/pkallos/wan-monitor/issues/124)) ([da369eb](https://github.com/pkallos/wan-monitor/commit/da369ebd940370109c8ef6cbb48c9d755a4b5cca))

## [0.5.6](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.5.5...wan-monitor-v0.5.6) (2026-01-03)


### Bug Fixes

* optimize Docker build with pnpm deploy cache mount to avoid rebuilding native modules ([#114](https://github.com/pkallos/wan-monitor/issues/114)) ([fafcf92](https://github.com/pkallos/wan-monitor/commit/fafcf9239f50de69115fa68bad89c626ce77b8c9)), closes [#103](https://github.com/pkallos/wan-monitor/issues/103)

## [0.5.5](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.5.4...wan-monitor-v0.5.5) (2026-01-03)


### Bug Fixes

* chain release-please and docker-publish workflows explicitly ([c31e48e](https://github.com/pkallos/wan-monitor/commit/c31e48ebfd5798ac049d31a77df68444bbf45830))
* chain release-please and docker-publish workflows explicitly ([efe1e4d](https://github.com/pkallos/wan-monitor/commit/efe1e4d060cb07a8948de3327769ba3535471dcf))

## [0.5.4](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.5.3...wan-monitor-v0.5.4) (2026-01-03)


### Bug Fixes

* use environment variables for QuestDB logging with proper inheritance ([#103](https://github.com/pkallos/wan-monitor/issues/103)) ([5300ae8](https://github.com/pkallos/wan-monitor/commit/5300ae8bde38b6ebbfe255236f2d545a5ee6ff82))


### Performance Improvements

* reduce DOM overhead in ConnectivityStatusChart and add dynamic granularity ([#106](https://github.com/pkallos/wan-monitor/issues/106)) ([f4b072c](https://github.com/pkallos/wan-monitor/commit/f4b072c3790fdad39457638e07c44c15719fe87c))
* remove per-point toLocaleTimeString in ping chart data shaping ([#105](https://github.com/pkallos/wan-monitor/issues/105)) ([e2bd2dc](https://github.com/pkallos/wan-monitor/commit/e2bd2dcbd36bb3db1277e7b9d458c37b270dc84a))

## [0.5.3](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.5.2...wan-monitor-v0.5.3) (2026-01-03)


### Performance Improvements

* optimize Docker build caching by restructuring layer order ([28d9cf4](https://github.com/pkallos/wan-monitor/commit/28d9cf4bf0e4ac94befb125e49cdde77cecc36bc))
* optimize Docker build caching by restructuring layer order ([6fd0985](https://github.com/pkallos/wan-monitor/commit/6fd0985a4e75739b9aac1fd3118c227b41549e5c))

## [0.5.2](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.5.1...wan-monitor-v0.5.2) (2026-01-03)


### Bug Fixes

* suppress QuestDB INFO logs via log.conf file ([dce2510](https://github.com/pkallos/wan-monitor/commit/dce2510d5ac2aea11ffac5aee9dc146173775981))
* suppress QuestDB INFO logs via log.conf file ([2cc4c7d](https://github.com/pkallos/wan-monitor/commit/2cc4c7df5a756c210518f9d43452bccbface5341))

## [0.5.1](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.5.0...wan-monitor-v0.5.1) (2026-01-03)


### Bug Fixes

* use QDB_LOG_W_STDOUT_LEVEL env var for QuestDB log suppression ([#80](https://github.com/pkallos/wan-monitor/issues/80)) ([e61cd25](https://github.com/pkallos/wan-monitor/commit/e61cd25d885a867443da2a253f178781a764ef96))


### Performance Improvements

* improve Docker build caching to avoid repeated native recompiles ([#79](https://github.com/pkallos/wan-monitor/issues/79)) ([6e489c0](https://github.com/pkallos/wan-monitor/commit/6e489c0d03978c06e544110a631451481a3e2575))

## [0.5.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.4.0...wan-monitor-v0.5.0) (2026-01-02)


### Features

* integrate code coverage reporting (Vitest) into CI ([aba09f8](https://github.com/pkallos/wan-monitor/commit/aba09f822a20870bf7d7864af814a0567419b42b))
* integrate code coverage reporting (Vitest) into CI ([78f6ca7](https://github.com/pkallos/wan-monitor/commit/78f6ca792ffff081dbd0f8e10af580a492f0645a))
* redesign QuestDB connection manager for runtime reliability ([6edd248](https://github.com/pkallos/wan-monitor/commit/6edd248d5699332d5b9e74256a4354c0d1cadf65))
* redesign QuestDB connection manager for runtime reliability ([3234031](https://github.com/pkallos/wan-monitor/commit/32340318700ed28567c65fe3cdfaf5886f3b7999))


### Bug Fixes

* correct packet loss aggregation and add separate speedtest history endpoint ([f37dd0a](https://github.com/pkallos/wan-monitor/commit/f37dd0a7090fcd600d82a752ddeb35035cac1ec8))
* correct packet loss aggregation and add separate speedtest history endpoint ([e57bf0a](https://github.com/pkallos/wan-monitor/commit/e57bf0a6d362055a18383e70cd00040ff2b02bec))
* pin speedtest-net to exact version for patch compatibility ([0749509](https://github.com/pkallos/wan-monitor/commit/07495091dc1d2c3b6de1626fae996e0bec1a6b94))
* pin speedtest-net to exact version for patch compatibility ([b9479ab](https://github.com/pkallos/wan-monitor/commit/b9479ab0e168eb994297eaa97e2cac2412358838))

## [0.4.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.3.0...wan-monitor-v0.4.0) (2026-01-01)


### Features

* add Biome Grit lint rule to enforce @/ path alias over relative imports ([b923fba](https://github.com/pkallos/wan-monitor/commit/b923fbaf71487d09fbc5d8db7c82830a1dedeee8))
* add Biome Grit lint rule to enforce @/ path alias over relative imports ([816d56d](https://github.com/pkallos/wan-monitor/commit/816d56da0be66204e1bbfb0f8d0236c559a2a776))
* add dark mode support to dashboard ([7ead1e7](https://github.com/pkallos/wan-monitor/commit/7ead1e769a9a1f243575df6fe88dedb2fbc4a1d5))
* add manual speed test trigger button to dashboard ([f742dfe](https://github.com/pkallos/wan-monitor/commit/f742dfe024703049e1ad78d35ca80d012e81cded))
* add manual speed test trigger button to dashboard ([ff31450](https://github.com/pkallos/wan-monitor/commit/ff31450f19e804d64d0dcd56aa76c27cd1522b7d))
* enforce hard timeout for speedtest execution ([16aab52](https://github.com/pkallos/wan-monitor/commit/16aab526bcafc3a455cffaffe5594756cd3d6d9c))
* enforce hard timeout for speedtest execution ([b1fc418](https://github.com/pkallos/wan-monitor/commit/b1fc41867eea52d302bd08149852fbf4062ecae6))
* split liveness and readiness health endpoints + add QuestDB startup retry ([e2b10db](https://github.com/pkallos/wan-monitor/commit/e2b10db88110273b1b52e6349639e70a33db3f6b))
* split liveness and readiness health endpoints + add QuestDB startup retry ([410bb5e](https://github.com/pkallos/wan-monitor/commit/410bb5ecea4010e2050f16721d3db42623d1880c))

## [0.3.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.2.0...wan-monitor-v0.3.0) (2026-01-01)


### Features

* display ISP and IP address information in dashboard (PHI-59) ([44d5f17](https://github.com/pkallos/wan-monitor/commit/44d5f1773674f5d76ee9fe698e2d5da3c6f8447c))
* display ISP and IP address information in dashboard (PHI-59) ([cd52758](https://github.com/pkallos/wan-monitor/commit/cd527587c0e5c7dacbefff73ffa20f9088234ce6))

## [0.2.0](https://github.com/pkallos/wan-monitor/compare/wan-monitor-v0.1.0...wan-monitor-v0.2.0) (2026-01-01)


### Features

* add auto-refresh to dashboard with pause/resume toggle ([629c2aa](https://github.com/pkallos/wan-monitor/commit/629c2aafd8611dfc3696cd591a0ae389e43851ff))
* add auto-refresh to dashboard with pause/resume toggle ([1e540e9](https://github.com/pkallos/wan-monitor/commit/1e540e939364fd5feca0747d9f4b809a8cdeb958))
* add basic authentication to dashboard UI ([ea07a62](https://github.com/pkallos/wan-monitor/commit/ea07a624cdcf7483ca08e41511c9c404dcbb269f))
* add basic authentication to dashboard UI ([55ffd30](https://github.com/pkallos/wan-monitor/commit/55ffd30fce5ce8fd2c11585f95a359fc0918f3e8))
* add ConnectivityStatusChart showing up/down/degraded history ([f9d2f3c](https://github.com/pkallos/wan-monitor/commit/f9d2f3cc3ab6133dc03d12390a7b5d7384d42269))
* add ConnectivityStatusChart showing up/down/degraded history ([84d3184](https://github.com/pkallos/wan-monitor/commit/84d3184c3ab3d686f1eb559b14fc34e6c9af88ac))
* add DateRangeSelector component with time filtering ([a9e60a1](https://github.com/pkallos/wan-monitor/commit/a9e60a122e5c14f86524246fea1630dc463ed478))
* add DateRangeSelector component with time filtering ([c306221](https://github.com/pkallos/wan-monitor/commit/c30622179b5817724ab7cc494ae284ca7ac61d3a))
* add JitterChart with stability metrics ([8438ece](https://github.com/pkallos/wan-monitor/commit/8438ece8df76c04de6c88067dce0ad8345db4b91))
* add JitterChart with stability metrics (PHI-36) ([72cf666](https://github.com/pkallos/wan-monitor/commit/72cf666f6fdfbbbcd67e0ed853931c7b3f27be52))
* add NetworkMonitor service with Effect Schedule ([d39faf8](https://github.com/pkallos/wan-monitor/commit/d39faf8b94322a47f4a92726964cd285364e142a))
* add PacketLossChart with threshold zones ([070fa31](https://github.com/pkallos/wan-monitor/commit/070fa313ee8a73ad2627c76627d572c40e582996))
* add PacketLossChart with threshold zones (PHI-35) ([240ce1b](https://github.com/pkallos/wan-monitor/commit/240ce1b2f65508ae868dec447a7100190728c9a9))
* add PingExecutor service to write ping results to QuestDB (PHI-17) ([e1e14a8](https://github.com/pkallos/wan-monitor/commit/e1e14a8ae51b881757c73387f469dfea8978bcdf))
* add PingExecutor service to write ping results to QuestDB (PHI-17) ([98e8239](https://github.com/pkallos/wan-monitor/commit/98e823976df5326c70ac33589598efef8feb7572))
* add React Query and API client for ping metrics data fetching ([259e12a](https://github.com/pkallos/wan-monitor/commit/259e12a256a000e5183360f828f68c6c36db601e))
* add React Query and API client for ping metrics data fetching ([253a91f](https://github.com/pkallos/wan-monitor/commit/253a91f6ed7056e9a60f9f6b7c630bb978ee7691))
* add Recharts components with Chakra UI theme integration ([936fafa](https://github.com/pkallos/wan-monitor/commit/936fafa88f6ac67fd70cdc56649a3bbbf6a486cc))
* add Recharts components with Chakra UI theme integration ([d92c243](https://github.com/pkallos/wan-monitor/commit/d92c2431afbb3836ef7e366d8a43e2f49138d0b9))
* add Release Please and Docker publish workflows ([07f6af0](https://github.com/pkallos/wan-monitor/commit/07f6af0e8018fa6a002792885cb6848110d46ab7))
* add Release Please and Docker publish workflows ([89c7efe](https://github.com/pkallos/wan-monitor/commit/89c7efe0af58b8e6cff7008a39ed9a9b9cbd169a))
* add REST API endpoint to query ping metrics from QuestDB (PHI-16) ([465b435](https://github.com/pkallos/wan-monitor/commit/465b435563d07bd06eaf5d064a2acc541fc1f3d7))
* add REST API endpoint to query ping metrics from QuestDB (PHI-16) ([8101cba](https://github.com/pkallos/wan-monitor/commit/8101cba71d47804cc299c0231b88a9f8f89b9ee2))
* add speed test chart and verify speedtest latency/jitter data flow ([222b261](https://github.com/pkallos/wan-monitor/commit/222b26198dddddecc2897c67356f51c4f9150780))
* add speed test chart and verify speedtest latency/jitter data flow ([c961fad](https://github.com/pkallos/wan-monitor/commit/c961fad0dbbfae4a10b40c4144ed79131bcca7a6))
* add SQL escape helpers and refactor queryMetrics to prevent SQL injection ([852b7a6](https://github.com/pkallos/wan-monitor/commit/852b7a62fb04fa4f348da03386ce2ea082e5e45b))
* add VSCode config for Biome lint/format integration ([1c1b05c](https://github.com/pkallos/wan-monitor/commit/1c1b05c3595d9cd781de422bc288284549e1ad06))
* add VSCode config for Biome lint/format integration ([deea04d](https://github.com/pkallos/wan-monitor/commit/deea04d84b56f6680b6db8f3a536e0693ee8b835))
* create all-in-one production Docker image (PHI-10) ([1b87803](https://github.com/pkallos/wan-monitor/commit/1b87803fa6c0d1e1dd967b95c4c9e409c9c0a1dc))
* create all-in-one production Docker image (PHI-10) ([b31f52f](https://github.com/pkallos/wan-monitor/commit/b31f52fcdcbb27ca104ba6b1f99c3fec99f6d086))
* create dashboard layout with metric cards grid ([747d8ed](https://github.com/pkallos/wan-monitor/commit/747d8edbe3090a44f498fcb7de2e5c9fc096bad0))
* create dashboard layout with metric cards grid ([75c8210](https://github.com/pkallos/wan-monitor/commit/75c82109de60e891284f445f9dcd76fc933ea304))
* create LatencyChart component with real data integration ([c591d6a](https://github.com/pkallos/wan-monitor/commit/c591d6ae690bf79bb0bda05114a29db158afaf72))
* create LatencyChart with real data and fix backend TypeError ([3480663](https://github.com/pkallos/wan-monitor/commit/3480663a3aabc5818ceb9cbab9aa6084f07f2e95))
* date range selector defaults to 1hr and persists in localStorage ([81f0563](https://github.com/pkallos/wan-monitor/commit/81f056300df6d5b855a10d35349d17a79fb4ec16))
* date range selector defaults to 1hr and persists in localStorage ([296f66a](https://github.com/pkallos/wan-monitor/commit/296f66a4d518a2207b59fdf817a92510e39e5b18))
* implement Fastify backend with Effect-TS and QuestDB ([e94d6e0](https://github.com/pkallos/wan-monitor/commit/e94d6e03181924f351f6e56f93347284fd04bd09))
* implement Fastify backend with Effect-TS and QuestDB (PHI-1) ([3b0e1c2](https://github.com/pkallos/wan-monitor/commit/3b0e1c2644dbfccfab9e97e08e780e32907bfffc))
* implement periodic network monitoring with Effect Schedule (PHI-5) ([2f8a7a8](https://github.com/pkallos/wan-monitor/commit/2f8a7a8665f4dda074071a4beeea5c38c27621c9))
* implement ping packet trains for better packet loss measurement ([acdd521](https://github.com/pkallos/wan-monitor/commit/acdd521c2354d0900b7d96c30dc7d9c8e7c0fa3d))
* implement ping packet trains for better packet loss measurement ([ed98e56](https://github.com/pkallos/wan-monitor/commit/ed98e56c631b381f9c2c3fbe28d8fd7cc0451f7b))
* implement PingService with connectivity detection (PHI-2) ([30cb366](https://github.com/pkallos/wan-monitor/commit/30cb366e71b37f8a72633fb3e66ff2b264bf9336))
* implement PingService with connectivity detection (PHI-2) ([108a8a5](https://github.com/pkallos/wan-monitor/commit/108a8a500b5ce3a6422130ce8cb8f9e0e9e88a5a))
* implement speed test service with comprehensive metrics (PHI-37) ([1c9d189](https://github.com/pkallos/wan-monitor/commit/1c9d189cf812ec898bef4f28d123fe6a2b49c286))
* implement speed test service with hourly scheduling (PHI-37) ([e5d1ffe](https://github.com/pkallos/wan-monitor/commit/e5d1ffe2d1f8b2415ff62f8a0ccc68ca60c46e49))
* improve backend logging with pino-pretty ([546e9b1](https://github.com/pkallos/wan-monitor/commit/546e9b19e7e610539b6936d2fe55ea462cd0e353))
* improve backend logging with pino-pretty ([f3541d1](https://github.com/pkallos/wan-monitor/commit/f3541d17b52526d03eda4bc5e5edbc3a858c576f))
* improve environment variable handling for dev and Docker ([a648fc5](https://github.com/pkallos/wan-monitor/commit/a648fc55b03b9012cbbf5cc101f170d2badd02c6))
* improve environment variable handling for dev and Docker ([19ae8d7](https://github.com/pkallos/wan-monitor/commit/19ae8d70dae0dd9638326d5d6debc4cb53e31051))
* improve QuestDB client usage with HTTP transport and batching ([1ef3008](https://github.com/pkallos/wan-monitor/commit/1ef3008ad9b5c76464b7336686277f5ccde4d1bc))
* improve QuestDB client usage with HTTP transport and batching ([fbd2333](https://github.com/pkallos/wan-monitor/commit/fbd233306605360ed0ddc903d43a5839e550afa9))
* initialize WAN Monitor project ([a979789](https://github.com/pkallos/wan-monitor/commit/a97978987da4722580ef3514ffd56508b70ccff2))
* integrate NetworkMonitor into server startup ([b5fcf42](https://github.com/pkallos/wan-monitor/commit/b5fcf42d16aa2bb05e349522ab0d85fe8313ee47))
* make data gaps visible in Network Quality charts with timeline filling ([bc3aa3b](https://github.com/pkallos/wan-monitor/commit/bc3aa3b1faaf213810875ce8dbfbed892d5eb4b1))
* make data gaps visible in Network Quality charts with timeline filling ([31a8a31](https://github.com/pkallos/wan-monitor/commit/31a8a310a0d140571e1a2d24b1e986de3173af5e))
* make date selector responsive - wrap to own line on narrow screens ([a353b04](https://github.com/pkallos/wan-monitor/commit/a353b049797e39d076e6b0f4c072565584c25613))
* make date selector responsive - wrap to own line on narrow screens ([aa0afaa](https://github.com/pkallos/wan-monitor/commit/aa0afaa90a40d96ebd4beba780ef0eef02fb24f8))
* redesign dashboard with ISP display and linked chart cursors ([b236b3d](https://github.com/pkallos/wan-monitor/commit/b236b3dcb64f5c9f5eed582f64d5c5e86184422c))
* redesign dashboard with ISP display and linked chart cursors ([f5a9759](https://github.com/pkallos/wan-monitor/commit/f5a9759fa1048cc33ed2338fadeaa5132a0333c8))
* refactor server routes into modular structure with Fastify plugins (PHI-26) ([7b1a763](https://github.com/pkallos/wan-monitor/commit/7b1a763763d0a6d97811f35139be211bf313a969))
* refactor server routes into modular structure with Fastify plugins (PHI-26) ([a554db1](https://github.com/pkallos/wan-monitor/commit/a554db1798d79acd66fa53c0c41711c0b0ee58fd))
* refactor to pnpm workspaces with Turborepo (PHI-33) ([bed8709](https://github.com/pkallos/wan-monitor/commit/bed8709a595034e265bb1f8be7ff1c4f79e7bbc4))
* refactor to pnpm workspaces with Turborepo (PHI-33) ([792320b](https://github.com/pkallos/wan-monitor/commit/792320b728d4253454d3039dc862325043bda687))
* restore speedtest functionality removed in PR [#29](https://github.com/pkallos/wan-monitor/issues/29) ([c424485](https://github.com/pkallos/wan-monitor/commit/c42448580fffc8c289afc80d8bc1e7fd46bb127e))
* restore speedtest functionality removed in PR 29 ([fb227ce](https://github.com/pkallos/wan-monitor/commit/fb227cef64223a1b2719a339debdc9205a3f26ea))
* use PostgreSQL wire protocol for queries with parameterized statements ([1b4a370](https://github.com/pkallos/wan-monitor/commit/1b4a370f53591f22965b497b43a10aa6e44ad3c5))


### Bug Fixes

* Docker native module compilation and container logging ([8b8e828](https://github.com/pkallos/wan-monitor/commit/8b8e828dd009e98fecd64bdc9a724df9aef62b2a))
* Docker native module compilation and container logging ([9fbffe7](https://github.com/pkallos/wan-monitor/commit/9fbffe7c67d8d9473f60e49cc7b8b8ca766a38ea))
* make Release Please manual-only trigger ([ea786be](https://github.com/pkallos/wan-monitor/commit/ea786becbe0e367aaf992db36a2a87aa35fc80e9))
* make Release Please manual-only trigger ([944dca2](https://github.com/pkallos/wan-monitor/commit/944dca23909867ecbcafabda8482317c6c7075d0))
* ping failures write NULL latency instead of -1 to avoid skewing aggregations ([df3c8ba](https://github.com/pkallos/wan-monitor/commit/df3c8ba42eefd7a833596d0b07183f4eb1141ad7))
* ping failures write NULL latency instead of -1 to avoid skewing aggregations ([971400b](https://github.com/pkallos/wan-monitor/commit/971400b479e9f180f684dff1cce4084460979ce0))
* prevent pg library from converting timestamps to local timezone ([05e6dee](https://github.com/pkallos/wan-monitor/commit/05e6dee9325fbbf0892630dd84c8793d046f6302))
* replace relative imports with @/ path aliases and enforce with Biome (PHI-30) ([07d0f18](https://github.com/pkallos/wan-monitor/commit/07d0f183a96c5f20f833880fe1ab1b1b6c3c155d))
* replace relative imports with @/ path aliases and enforce with Biome (PHI-30) ([bf92e96](https://github.com/pkallos/wan-monitor/commit/bf92e96c374f6dead08f5c0facf910545915aa88))
* retrieve jitter data from database query ([970907e](https://github.com/pkallos/wan-monitor/commit/970907ebe427294f336d25a50d7ad91bbb09405b))
* show full time range in chart even with sparse data ([aef2402](https://github.com/pkallos/wan-monitor/commit/aef2402cd91987f766a10c534b1c61e74a25d74e))
* simplify Release Please to single workflow with v4 API ([1400c5f](https://github.com/pkallos/wan-monitor/commit/1400c5fd33169d21ddd4f41f0d753105fd1adc73))
* simplify Release Please to single workflow with v4 API ([2c5b420](https://github.com/pkallos/wan-monitor/commit/2c5b420402a8085e218df3e286522c12d1462546))
* use last(timestamp) in SAMPLE BY query to return actual data timestamps ([c54ad82](https://github.com/pkallos/wan-monitor/commit/c54ad825db3b6df833a0b6f71bf82290a8a6dcd7))
* Y-axis formatting on Latency chart showing incorrect values ([6326214](https://github.com/pkallos/wan-monitor/commit/63262147fc5b4b0d26f9167f4d9c5ea7b0c46619))
* Y-axis formatting on Latency chart showing incorrect values ([134ed10](https://github.com/pkallos/wan-monitor/commit/134ed10885df8f6b65b61eee89443b6f9d99b29d))
