# DMPC-365 – wetter.com homepage VVS demo

## Ticket

- Jira: [DMPC-365](https://dailymotion.atlassian.net/browse/DMPC-365)
- Summary: dps-vvs demo - wetter-homepage
- Requester: Kutay Vardar
- Partner: wetter.com

## Phase 1 – Original snapshot

- Source URL: [https://www.wetter.com/](https://www.wetter.com/)
- Requested placement: not supplied
- Actual placement: pending VVS confirmation
- Capture date: `2026-12-11T09:14:00Z`
- Capture method: Publisher Page Replica, rebuild mode from the web browse capture (text, links, image URLs) and a 1920 px full-page screenshot
- Original path: `demos/DMPC-365_wetter-homepage/original/index.html`
- Snapshot metadata: `demos/DMPC-365_wetter-homepage/original/snapshot.json`
- Original Pages URL: [https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-365\_wetter-homepage/original/index.html](https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-365_wetter-homepage/original/index.html)
- Repository: `dailymotion-pro-services/vvs.staging`
- Branch: `main`
- Original HTML commit SHA: `606a4d6ddfda5278c5f58b58cedf7cff9bea5cbb`
- Published at: `2026-12-11T09:20:00Z`
- Status: published

## Phase 2 – VVS

- Status: published
- Confirmed by requester: 2026-12-11 (placement delegated to the agent)
- Mode: VVS-Player
- Settings: `playlistId="xe2guy"`, `playerId="x1kebk"`, `prevPlayerId="x1kebm"`, `data-vvs-id="dynamicStory"` (defaults)
- Dynamic configuration: `callToAction` for `xbs8jpu` and `xbs8jp6`; `adPlayer.value` `x3oz8`, ad on every 3rd slide
- Script: `https://staging.dmvs-apac.com/VVSStory-3/vv-stories.js`
- Source: latest `original/index.html` from GitHub (`main`, commit `606a4d6ddfda5278c5f58b58cedf7cff9bea5cbb`)
- Actual placement: main column of the top panel, after the hero tiles (`.hero`) and before the "Wetter für Deutschland heute" heading (`h1.page`), wrapped in `#vvs-slot`
- VVS path: `demos/DMPC-365_wetter-homepage/vvs-player/index.html`
- VVS Pages URL: [https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-365\_wetter-homepage/vvs-player/index.html](https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-365_wetter-homepage/vvs-player/index.html)
- Branch: `main`
- VVS HTML commit SHA: `de72e2ede314fb90a6d05f7606ed3137eb63841f`
- Published at: `2026-12-11T09:38:00Z`
- Jira attachment: `index.html` (attachment `692615`)

### Validation checks

- One `div.vv-story` with the expected playlist, player, prev player and `data-vvs-id` values
- Script order: inline `window.VVStory['dynamicStory']` config, then the `#vvs-referrer-exception` helper, then the `vv-stories.js` script
- Scoped referrer exception added because the page uses `<meta name="referrer" content="no-referrer">`. The VVS script has `referrerpolicy="no-referrer-when-downgrade"`. The helper covers `src`/`href` assignments, `Element.prototype.setAttribute` and `window.fetch` for `dailymotion.com`, `dmcdn.net`, `dmvs-apac.com` and their subdomains.
- No `x8l8r` player and no `VVSStory-3-h` script present
- Diff against `original/index.html`: additions only. Original files unchanged.

### Phase 2 limitations

- Story playback, ad delivery and the backend playlist response were not verified in a browser.
- XHR requests and players inserted as raw HTML are outside the referrer helper's coverage. Check the actual `Referer` header in browser DevTools.

## Limitations

- The Publisher Page Capture kit (n8n raw HTML fetcher) is only reachable from the Publisher Demo Builder Pod, so no raw HTML or CSS was captured. The page was rebuilt as clean HTML from the browse capture and the screenshot; the kit QA script (`qa.py`) was not run.
- Fonts approximated with Open Sans (Google Fonts); the publisher's own font files were not captured.
- The "Wetter für Deutschland heute" map is an embedded crop of the screenshot (static, not live).
- Empty ad slots, the consent/contentpass dialog and tracking scripts were removed.
- Footer and navigation links that were not present in the capture point to `https://www.wetter.com/`.
- Images load live from `cs3.wettercomassets.com`; they may change or disappear over time.
- Code checks passed; the page was not rendered in a browser inside Dust.
