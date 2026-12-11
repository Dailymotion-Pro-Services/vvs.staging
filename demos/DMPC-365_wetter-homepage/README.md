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
- Original Pages URL: [https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-365_wetter-homepage/original/index.html](https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-365_wetter-homepage/original/index.html)
- Repository: `dailymotion-pro-services/vvs.staging`
- Branch: `main`
- Original HTML commit SHA: `606a4d6ddfda5278c5f58b58cedf7cff9bea5cbb`
- Published at: `2026-12-11T09:20:00Z`
- Status: published

## Phase 2 – VVS

- Status: pending confirmation

## Limitations

- The Publisher Page Capture kit (n8n raw HTML fetcher) is only reachable from the Publisher Demo Builder Pod, so no raw HTML or CSS was captured. The page was rebuilt as clean HTML from the browse capture and the screenshot; the kit QA script (`qa.py`) was not run.
- Fonts approximated with Open Sans (Google Fonts); the publisher's own font files were not captured.
- The "Wetter für Deutschland heute" map is an embedded crop of the screenshot (static, not live).
- Empty ad slots, the consent/contentpass dialog and tracking scripts were removed.
- Footer and navigation links that were not present in the capture point to `https://www.wetter.com/`.
- Images load live from `cs3.wettercomassets.com`; they may change or disappear over time.
- Code checks passed; the page was not rendered in a browser inside Dust.
