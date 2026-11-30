# Run: Station to Earth (#31)

Started: 2026-11-28

Resumed: 2026-11-30

## Objective and scope

Implement live issue #31 and AC3 / the Earth-route portion of AC5 in the approved welcome-and-station-travel spec. The Moon station route (#32), station visits (#21), and the fallback redesign (#23) are excluded. Work stays in the ordinary checkout on `feature/station-to-earth`, based on fetched `origin/main` at `4fadabf843afd4f06898c60fdfb5bac18b34f77f` (#30). No staging, commits, publication, or additional worktree.

## Decisions and implementation

- Move the existing Earth picker into the native welcome dialog for landing selection rather than cloning its forms or location handlers. City, coordinates, globe pin, device, and demo all produce a draft. The globe preview temporarily releases the dialog to make the view interactive; Escape or Back restores the picker. Confirmation lists the site and coordinates; only Launch starts the ride.
- Use the shared renderer and existing illustrative ride design ([ADR 0004](../adr/0004-share-webgl-for-an-illustrative-rocket-scene.md)). The station is one lazily created model with shared clay grain and fixed geometry. The new route uses the selected Earth normal and existing descent, touchdown and flag sequence, without changing Earth–Moon staging. An Earth-only atlas bake can begin at confirmation for normal motion. There are no new networks, textures to download, renderers, or time-of-flight calculations.
- Keep the candidate separate from the installed observer until completion, Skip, or reduced motion. Use the existing Earth observer handoff, which retains the playback instant and rate. Context loss, including loss before the browser delivers its event, cannot commit arrival. The recovery dialog can open the same sky directly without showing arrival. Startup without WebGL retains normal Earth entry.
- Location still requires Use my location; the browser request uses the existing finite-coordinate validation and request identity guard. Back, picker Cancel, and another choice invalidate pending callbacks. No location is persisted or sent by the app. No policy or API contract change.
- A desktop keyboard test reproduced a second Escape closing the whole dialog instead of returning home. A Chromium event trace showed `cancelable: false` on that second native cancel request. The app now handles keyboard Escape before native close and keeps the native cancel listener for non-keyboard dismissal.
- At 390 px the Reykjavík route summary wrapped for “Station departure” but not for “Descent,” changing the ride viewport from 468 to 489 px and disturbing captures. The station route phase now has its own line on narrow screens so the canvas stays the same size throughout the ride; the regression assertion failed against the earlier build as expected.

## Evidence

- Final `npm test`: 26/26. `STATION_SCREENSHOTS=.git/info/station-to-earth/screens npm run test:browser`: build passed and 52/52 browser tests passed (including the phone canvas-height regression). `node --check` on the changed JavaScript and `git diff --check` passed. No separate lint or type-check script is configured.
- In a separate native-frame Chrome 158 / SwiftShader run (`node .git/info/station-to-earth/capture-live.mjs`), Tokyo and Reykjavík reached the selected sky in 14.83 s and 14.70 s from the launch action through the final screenshot, respectively, with two shared Earth atlas uploads and no page errors in either run. Captured and inspected the rocket, cheese station, Earth descent, pad contact, and surface sky in `live-*.png`. The controlled browser tests additionally capture lift-off and check exact 60× clock advance, keyboard/touch interactions and fallback. Device sizes are CSS 1280×720 and 390×664; 320×568 is covered for the welcome destination dialog.
- Measured ride view / buffer sizes were 1280×583 / 1580×720 CSS/physical pixels on desktop and 390×468 / 585×702 on the emulated phone. The final phone regression check confirms the view height remains 468 px through descent.
- Modal uses existing 44 px controls, 2 px focus outlines and colors. Against the dialog panel, standard text is 15.40:1, muted text 9.13:1, warning text 11.70:1, and the focus outline 12.29:1. Evidence is Chromium / SwiftShader, including iPhone touch emulation, not a physical phone, screen reader, cross-browser run, or GPU benchmark.
- A separate 320×568 keyboard-only probe on the final bundle lost the real WebGL context before launch, on the confirmation step. The draft stayed uninstalled; focus moved to Open Earth sky without a ride with a visible indicator. Enter opened the selected sky without an arrival status.
- A separate one-shot injected first-draw failure left the observer unset, offered both retry and direct access, and let a retry reach the same selected site.

## Performance review follow-up

The initial screenshot timings above measure the trip through image capture, not first frame or frame pacing. The follow-up measures click dispatch to the first actual WebGL draw call and to return from the renderer, Chrome Long Tasks, individual ride frame gaps, and CPU/render setup separately. The probes run against isolated exports of the base and frozen #31 patch. Method, scripts, raw samples, and summaries are under `.git/info/station-to-earth/` (`performance-notes.md`, `perf/`, and `perf-attribution/`).

Chrome 158 / SwiftShader, 1280×720 desktop and 390×664 iPhone touch emulation. Five cold/warm pairs per route, build and viewport (60 rides), plus three startup attribution samples per route/build/viewport (18 profiles). These are CPU-side timings, not presentation or physical-device performance. Launch columns are median/p90/max in ms; frame gap is the median of each ride’s p50/p95/max. Long tasks are count across five launches / largest duration in ms, for tasks overlapping the click through first draw.

| Station route | Click → first GL draw | Click → render returned | Click long tasks | Frame gap |
|---|---:|---:|---:|---:|
| Desktop cold | 110.8/142.5/162.7 | 271.7/307.9/317.3 | 5/320 | 108.7/169.3/634.6 |
| Desktop warm | 131.7/134.6/135.7 | 132.0/134.9/136.0 | 5/137 | 112.2/153.1/231.2 |
| Phone cold | 91.0/96.4/96.4 | 188.9/194.0/194.1 | 5/197 | 77.5/119.3/480.2 |
| Phone warm | 70.7/104.9/121.7 | 71.1/105.2/121.9 | 5/123 | 75.7/116.3/166.1 |

- In paired legacy trials, median changes in click → first GL draw were −3.8/−9.9 ms desktop cold/warm and −1.6/−3.0 ms phone cold/warm. Changes in per-ride p95 frame gap were +3.1/+3.0 ms on desktop and −18.2/−1.7 ms on phone, with mixed individual trials; after the first visual second, cold medians were +3.6 ms desktop and −4.1 ms phone. No consistent legacy regression was isolated; this small experiment does not establish equivalence.
- Station construction took 58.9/57.2 ms cold (desktop/phone medians), including 8.6/8.7 ms for unused Moon geometry. The hidden Moon geometry was never submitted in the station route and its atlas was not requested. First cold renderer calls took 165.3/105.6 ms, versus 0.8/0.7 ms warm; the initial resize alone took 35.6/21.8 ms in the supplemental profile. Selected shader/program and upload APIs each took about 1 ms or less within the first render (station medians). The remaining renderer time cannot be attributed to any specific shader, driver operation, or GPU from these measurements.
- The atlas CPU probe measured 52.2/14.2 ms before launch and 38.4/61.1 ms after launch through the startup window (desktop/phone medians, work sliced across frames). Per-ride median recurring CPU draw was at most 0.8 ms. The largest later cold render in 26 of 30 runs fell at the initial cheese-flag draw, with a new compile/link observed there; it affected both legacy builds too. This identifies a shared cold rendering hotspot, not an unused Moon resource problem or a GPU timing.
- **Decision:** no production or browser-test source change. Deferring the unused Moon geometry could remove roughly 9 ms of cold CPU setup, but would leave the much larger cold render cost, the warm pre-render wait, and shared flag hitch untouched. The measurements do not justify introducing another scene initialization path for #31. `npm test` passed 26/26 again; the 52/52 full browser pass above still applies to byte-identical product/test source.

## Handoff

- Conductor → frontend implementer: implement and verify #31 only, preserve unrelated local changes, and produce the unstaged review artifacts. No subdelegation.
- Production: `index.html`, `styles.css`, `src/app.js`, `src/rocket-models.js`, and `src/rocket-view.js`.
- Browser coverage: `tests/browser.test.js`. Includes confirmed Tokyo and Reykjavík journeys, permissions and abandoned callbacks, map/manual, skip/reduced motion, actual WebGL context loss racing with Skip, fallback, and legacy surface rides.
- Review artifacts are local to `.git/info/station-to-earth/` and are not part of the source changes. The review patch includes only the paths above and this journal.

## Reviews and independent acceptance (2026-11-30)

- General, security, and performance reviews: **APPROVE** (handoff outcomes). The acceptance verifier used the conductor-approved fallback. Verified live issue #31 and the approved local spec (AC3 and the Earth portion of AC5). The six product/test paths matched `review.patch` byte for byte against `4fadabf843afd4f06898c60fdfb5bac18b34f77f`; the patch already included the journal-only performance delta, verified separately by reverse application to a temporary index. No product/test fixes during acceptance.
- Fresh `npm test` (Node 24.20.0): **26/26**. Fresh `STATION_SCREENSHOTS=.git/info/station-to-earth/acceptance-screens npm run test:browser`: build and **52/52** passed (Chrome 158.0.8127.38 / SwiftShader). Changed JavaScript passed `node --check`; the reviewed patch passed `git diff --check`. **Local verdict: PASS.**
- **AC3:** Desktop Tokyo and touch-emulated phone Reykjavík both required a separate Launch action; the observer stayed unset through the pictured station departure and touchdown. The selected site's sky and arrival status appeared after completion, with exact elapsed playback at 60×. Skip reached the demo without moving the fixed clock; reduced motion went straight to the confirmed device coordinates at the same instant. Confirmed map-pin/manual reuse, initial zero geolocation requests, denial with usable alternatives, and ignored late callbacks after Back, Cancel and demo. The granted browser scenario observed no app requests beyond the static files and no location storage.
- **AC5 (Earth portion):** An actual WebGL context loss (`WEBGL_lose_context`) raced with Skip before the browser delivered the loss event. Neither observer, flag nor arrival status was installed. Explicit recovery opened the selected sky without an arrival claim. The legacy normal Earth–Moon round trip and near-/far-side journeys returned to the original Earth observer. In addition to the suite's no-WebGL stub, a separate `node .git/info/station-to-earth/acceptance-no-webgl.mjs` run used Chrome `--disable-webgl` and verified the startup explanation, direct Tokyo and Reykjavík skies, and no ride or arrival claim.
- Fresh logs and captures: `.git/info/station-to-earth/acceptance-{unit,browser}.log` and `acceptance-screens/`; inspected confirmation, departure, descent, touchdown and the named skies, including the inherited native-frame `live-*.png` captures. Controlled-frame captures verify sequencing, not native frame pacing. Denial uses a stubbed browser callback; the granted scenario uses Chromium's emulated coordinates, not physical geolocation.
- Reproduced both inherited performance summaries from raw samples, and confirmed the benchmark patch's product/test diff matches the reviewed one. Five pairs per group on Chrome 158 / SwiftShader are descriptive; they do not prove equivalence, physical phone performance, GPU time, frame presentation or cross-browser behavior. Cold startup and shared flag hitch remain; no consistent regression in legacy rides was isolated. No dependency, backend, deployment or station-to-Moon changes.
- Publication is limited to the seven reviewed paths, with acceptance updates to this journal only. Hosted CI evidence belongs to the published PR head; no merge or deployment authorized.
