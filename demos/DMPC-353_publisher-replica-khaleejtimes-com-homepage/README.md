# DMPC-353 – Khaleej Times homepage replica

- **Jira:** [DMPC-353](https://dailymotion.atlassian.net/browse/DMPC-353)
- **Partner:** Khaleej Times
- **Source URL:** [https://www.khaleejtimes.com/](https://www.khaleejtimes.com/)
- **Requester:** Kutay Vardar
- **Requested placement:** not supplied
- **Actual placement:** pending VVS confirmation

## Phase 1 – Original snapshot

- **Status:** published
- **Captured at:** 2026-12-08T07:48:00Z
- **Capture method:** browse-capture rebuild (full-page screenshot plus content capture). The raw HTML fetcher kit was not available.
- **Original path:** `demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/original/index.html`
- **Snapshot metadata:** `demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/original/snapshot.json`
- **Repository:** `dailymotion-pro-services/vvs.staging`
- **Pages URL:** [https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/original/index.html](https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-353_publisher-replica-khaleejtimes-com-homepage/original/index.html)
- **Branch:** `main`
- **HTML commit SHA:** `018f237d76dd8e3c26baaa0b2cdb8039e8f3211c`
- **Published at:** 2026-12-08T07:54:00Z

### Sections

- **Rebuilt as HTML:** header, Top stories (lead and 4 cards), Most Popular, newsletter box, Partner Content (top), Videos & Podcasts, Business, Life, partner mini-row, Partner Content (bottom), footer.
- **Screenshot crops:** logo and header icon tiles, the latest-headlines middle column of Top stories, the UAE, World and Tech sections, footer logo and social icons.

## Phase 2 – VVS

- **Status:** pending confirmation

## Limitations

- The `publisher-mockup-kit-v4` fetcher kit is missing from the Pod, so raw HTML and CSS were not captured. The page was rebuilt from the browse capture and screenshot. Publisher CSS, scripts and live widgets are not included.
- The font is assumed to be Outfit (Google Fonts) based on how it looks. It was not confirmed in the publisher CSS.
- The UAE, World and Tech sections and the latest-headlines column are static screenshot images (only the whole image is linked).
- Article images load live from `imgengine.khaleejtimes.com`. They may stop showing after a few days, or if hotlinking is blocked.
- Empty ad slots seen in the screenshot (leaderboard under the nav and mid-page) are not reproduced.
- Code checks passed. The page was not rendered in a browser inside Dust.
