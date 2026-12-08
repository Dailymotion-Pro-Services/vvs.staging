# DMPC-353 – Khaleej Times homepage replica

- **Jira:** [DMPC-353](https://dailymotion.atlassian.net/browse/DMPC-353)
- **Partner:** Khaleej Times
- **Source URL:** [https://www.khaleejtimes.com/](https://www.khaleejtimes.com/)
- **Requester:** Kutay Vardar
- **Requested placement:** replace the Videos &amp; Podcasts row
- **Actual placement:** `section#vvs-videos-podcasts`, which replaces `section#videos-podcasts` between `#partner-content-top` and `#uae`. The publisher's "Videos &amp; Podcasts" heading is kept and the thumbnail row is replaced by `div.vv-story`.

## Phase 1 – Original snapshot

- **Status:** published
- **Captured at:** 2026-12-08T07:48:00Z
- **Capture method:** browse-capture rebuild (full-page screenshot plus content capture). The raw HTML fetcher kit was not available.
- **Original path:** `demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/original/index.html`
- **Snapshot metadata:** `demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/original/snapshot.json`
- **Repository:** `dailymotion-pro-services/vvs.staging`
- **Pages URL:** [https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-353\_publisher-replica-khaleejtimes-com-homepage/original/index.html](https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/original/index.html)
- **Branch:** `main`
- **HTML commit SHA:** `018f237d76dd8e3c26baaa0b2cdb8039e8f3211c`
- **Published at:** 2026-12-08T07:54:00Z

### Sections

- **Rebuilt as HTML:** header, Top stories (lead and 4 cards), Most Popular, newsletter box, Partner Content (top), Videos &amp; Podcasts, Business, Life, partner mini-row, Partner Content (bottom), footer.
- **Screenshot crops:** logo and header icon tiles, the latest-headlines middle column of Top stories, the UAE, World and Tech sections, footer logo and social icons.

## Phase 2 – VVS

- **Status:** published (confirmed by Kutay Vardar on 2026-12-08)
- **Source:** `original/index.html` fetched from GitHub `main` (commit `018f237d76dd8e3c26baaa0b2cdb8039e8f3211c`)
- **VVS path:** `demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/vvs/index.html`
- **Settings:** `playerId` `x8l8r`, `playlistId` `xe2guy` (defaults confirmed by the requester), `numOfVideos` 10 (script default), lazyLoad off, no block title, card height left at the script default
- **Script:** `https://staging.dmvs-apac.com/vertical-video-story/vv-stories.min.js`. The version was not verified because the script host can't be reached from the Computer.
- **Brand colours:** `--vvs-tag-bg` and `--vvs-pop-highlight-clr` set to `#e2b349`, `--vvs-tag-color` and `--vvs-inside-tag-bg` set to `#20265d`, Outfit font
- **Referrer:** the page-wide `no-referrer` meta tag is kept. The `#vvs-referrer-exception` helper runs before the SDK and applies `no-referrer-when-downgrade` to `dailymotion.com`, `dmcdn.net` and `dmvs-apac.com`, covering `src`/`href` setters, `setAttribute` and `fetch`. The SDK script tag also has `referrerpolicy="no-referrer-when-downgrade"`.
- **Pages URL:** [https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-353\_publisher-replica-khaleejtimes-com-homepage/vvs/index.html](https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/vvs/index.html)
- **Branch:** `main`
- **VVS commit SHA:** `aa810263d8c6a34a479b1abc8b0b811b77061a2a`
- **Published at:** 2026-12-08T08:47:00Z
- **Jira attachment:** `index.html` (attachment `692201`)

### Validation checks

- Exactly one `div.vv-story` with `playlistId="xe2guy"` and `playerId="x8l8r"`, inside `#vvs-videos-podcasts`, with `#partner-content-top` before it and `#uae` after it
- `#videos-podcasts` removed and every other section unchanged
- Script order: container, then `#vvs-referrer-exception`, then the SDK, all before `</body>`. The helper passes `node --check`.
- `original/index.html` is byte-identical to the GitHub copy

### Phase 2 limitations

- Playback, the playlist response, ads and the actual `Referer` header were not tested in a browser. Check them in DevTools.
- The referrer helper does not cover XHR, or players inserted as raw HTML.

## Limitations

- The `publisher-mockup-kit-v4` fetcher kit is missing from the Pod, so raw HTML and CSS were not captured. The page was rebuilt from the browse capture and screenshot. Publisher CSS, scripts and live widgets are not included.
- The font is assumed to be Outfit (Google Fonts) based on how it looks. It was not confirmed in the publisher CSS.
- The UAE, World and Tech sections and the latest-headlines column are static screenshot images (only the whole image is linked).
- Article images load live from `imgengine.khaleejtimes.com`. They may stop showing after a few days, or if hotlinking is blocked.
- Empty ad slots seen in the screenshot (leaderboard under the nav and mid-page) are not reproduced.
- Code checks passed. The page was not rendered in a browser inside Dust.
