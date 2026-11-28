# Run: Centered Claynetarium welcome (#30)

Status: independent acceptance passed
Started: 2026-11-28

## Objective

Implement live issue #30, covering AC1–2 and the startup fallback from AC5 of `docs/specs/claynetarium-welcome-and-station-travel.md`. Do not launch station trips or change location permissions.

## Handoffs

- Conductor → frontend implementer: implement and verify in the ordinary checkout; prepare an exact unstaged review patch and journal. No subdelegation or publication. Read live #30 and the local approved spec. Branched `feature/centered-welcome` from fetched `origin/main` at `bb5028453374f30257efb8b7594061145ed94c0b`. Unrelated tracked and untracked edits remain in place and are not included in the patch.

## Decisions

- Use a native modal dialog so background controls are inert without stopping rendering or playback. Keep both steps inside that dialog. From destinations, Back and Escape restore focus to Travel; from the welcome, Explore and Escape focus the Solar System body picker. The dialog opens only after successful 3D startup.
- Explain the planned station departure and both unavailable routes without exposing launch. Route feedback is announced through a status region; the Earth feedback also points to the existing Location picker. No observer, clock, travel, or permission transitions are invoked.
- Keep the existing no-WebGL picker and explanation. If WebGL is lost while the dialog is open, close it and send focus to Location so the fallback is usable.

## Changes

- `index.html`, `styles.css`: viewport-centered welcome and destination choice using the existing theme, responsive bounds, focus rings, and 44px minimum targets.
- `src/app.js`: native modal lifecycle, Tab wrapping, focus restoration, route feedback, and release to the existing fallback if 3D is lost.
- `tests/browser.test.js`: browser coverage for desktop keyboard and phone touch, live playback, Earth access, startup fallback, and loss of WebGL during welcome. Older view-specific journeys dismiss the modal through Explore during setup.

## Verification

- `npm test`: 26/26 model and playback tests. `node --check src/app.js`, `node --check tests/browser.test.js`, and `git diff --check` passed. There are no separate lint or type scripts.
- `npm run build` passed. The focused welcome/fallback filter (`node --test --test-name-pattern='centered desktop|phone welcome|WebGL loss while welcome|WebGL unavailable' tests/browser.test.js`) passed 4/4 in Chrome 158 / SwiftShader: initial focus, Chromium accessibility-tree exclusion, non-interactive backdrop, Tab and Shift+Tab wrap, Back and Escape, release to the body picker, clock continuity, manual Earth and demo entry, no auto-location, startup fallback, and focus recovery on loss of WebGL.
- `npm run test:browser`: 46/46 against the final implementation, including legacy Solar gestures and Earth–Moon rides.
- Inspected screenshots in `.git/info/centered-welcome/screens/`: `desktop-welcome.png`, `desktop-travel.png`, `phone-welcome.png`, `phone-travel.png`, and `desktop-no-webgl.png`. Captured normal app startup at 1220×900 CSS px and 390×664 CSS px with iPhone touch emulation; fallback used Chrome's `--disable-webgl` flag. Automated layout checks also covered 320×568 without overflow and with 44px minimum targets. Standard text and muted feedback against the panel are 15.40:1 and 9.13:1 respectively; the accent focus outline against the panel is 12.29:1.
- `.git/info/centered-welcome/review.patch` includes only the four implementation/test paths and this journal. Applying it to a scratch export of the exact base reproduced all five files byte for byte.

### Independent acceptance (2026-11-28)

- `npm test`: 26/26 on Node 24.20.0. `node --check src/app.js`, `node --check tests/browser.test.js`, and the reviewed-path `git diff --check` passed.
- `npm run test:browser`: build passed and 46/46 browser tests passed in Chrome 158/SwiftShader, including live render and clock continuity through the welcome, startup fallback with manual city and demo entry, WebGL loss during the welcome, and existing Earth–Moon journeys.
- AC1–2: A separate Playwright probe in Chrome 158/SwiftShader verified the named, centered welcome and intro at 1366×768 and 390×664 (iPhone touch emulation); a 2px visible keyboard outline; a centered Travel step naming the alien cheese station and offering only Earth and Moon as destinations, with no launch; unavailable feedback; touch Back and Explore; keyboard Escape with focus restored to Travel; and return to the Solar System without changing the sampled time.
- AC5 (startup only): Chrome started with `--disable-webgl`; no welcome appeared, the existing compatibility explanation and manual picker were visible, and the Reykjavík demo opened.

## Reviews

- General review: APPROVE (inherited). Independent acceptance used the conductor-authorized fallback because the acceptance-verifier model was unavailable.
- Verified the unstaged implementation diff and original journal against the approved patch (SHA-256 `68f541df0e2b73581fc987a5c1c4a8a400c03212d317515341171ff8869f7218`) on base `bb5028453374f30257efb8b7594061145ed94c0b`. Only this journal is updated after approval.
- Security specialist review skipped: the production diff does not change privacy, permissions, geolocation requests, or Earth location selection. The fallback change only releases the modal and restores focus. Performance specialist review skipped: no render hot path, dependency, or resource-loading change.

## Risks And Blockers

- Browser evidence uses Chrome with emulated phone touch and the Chromium accessibility tree, not a physical device, screen reader, or cross-browser run.
- Earth and Moon launch and landing are intentionally unavailable in this flow until #31/#32. No work on the fallback redesign in #23.

## Outcome

PASS for #30: AC1–2 and the AC5 startup fallback are met. Deliver only the reviewed implementation/test files and this journal update via a non-force push and PR, then verify GitHub Actions against the PR head. No merge or deployment.
