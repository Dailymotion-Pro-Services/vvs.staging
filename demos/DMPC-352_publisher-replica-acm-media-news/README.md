# DMPC-352 — Publisher replica - acm.media-news

## Ticket

- Jira: [DMPC-352](https://dailymotion.atlassian.net/browse/DMPC-352)
- Requester: SK Hassan
- Partner: ACM Media (Australian Community Media)
- Source URL: [https://acm.media/news/](https://acm.media/news/)

## Phase 1 — Original snapshot

- Repository path: `demos/DMPC-352_publisher-replica-acm-media-news/original/index.html`
- Snapshot metadata: `demos/DMPC-352_publisher-replica-acm-media-news/original/snapshot.json`
- Captured: 2026-12-08T07:15:00Z
- Capture method: Publisher Page Replica, screenshot rebuild from the browse capture (full-page screenshot plus text and link capture). The n8n raw HTML fetcher kit was not available in this conversation.
- Actual VVS placement: pending VVS confirmation
- Pages URL: [https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-352_publisher-replica-acm-media-news/original/index.html](https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-352_publisher-replica-acm-media-news/original/index.html)
- Repository: `dailymotion-pro-services/vvs.staging`
- Branch: `main`
- HTML commit SHA: `ea87be5706ec196a4c7efaa7ec828ff33c089384`
- Published at: 2026-12-08T07:25:36Z

### Sections reproduced

Header (logo, News, Careers, Contact us, search), blue main nav (Brands, Audiences, Solutions, Insights, Ad Specs, About Us), "News updates" hero, 3x3 grid of 9 news cards (image, date pill, title, excerpt, View button), Load More button, dark footer (logo, acknowledgement, copyright, social icons, Links and Policies columns).

### Limitations

- Rebuilt by hand from the screenshot and the captured text, not cloned from the publisher's raw HTML. The DOM and CSS are an approximation of the original.
- The publisher's web font was not identified. Figtree (Google Fonts) is used as the closest match.
- Header logo, footer logo, social icons and the hero banner (script "News updates" title over the wave background) are embedded crops of the screenshot.
- Brands, Audiences, Insights, Ad Specs, Careers and the search button link to https://acm.media/ because their exact URLs were not captured.
- "Load More" links to the live news page and is not functional in the replica.
- The INMA award card image did not render in the live screenshot. The replica references the captured URL and hides it if it fails to load.
- Article images load live from acm.media. If they disappear later, rebuild the replica.
- Code checks passed. Not rendered in a browser inside Dust.

## Phase 2 — VVS

- Status: published
- Confirmed by: SK Hassan, 2026-12-08
- Source: `original/index.html` fetched from `dailymotion-pro-services/vvs.staging` on `main` (commit `ea87be5706ec196a4c7efaa7ec828ff33c089384`)
- VVS path: `demos/DMPC-352_publisher-replica-acm-media-news/vvs/index.html`
- Actual placement: after the first row of news cards, as a full-width row `section#vvs-row` inside `#news-grid`, between card 3 ("ACM partners with Passendo") and card 4 ("ACM’s Explore wins prestigious global INMA award")
- Pages URL: [https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-352_publisher-replica-acm-media-news/vvs/index.html](https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-352_publisher-replica-acm-media-news/vvs/index.html)
- Repository: `dailymotion-pro-services/vvs.staging`
- Branch: `main`
- VVS HTML commit SHA: `3664232a14908001dcfe253018df8ea3e4773813`
- Published at: 2026-12-08T07:31:10Z
- Jira attachment: `index.html` (attachment `692198`)

### VVS settings

- Embed: `<div class="vv-story" playlistId="xe2guy" playerId="x8l8r" numOfVideos="10">`
- `playerId`: `x8l8r` (default, confirmed by requester)
- `playlistId`: `xe2guy` (default, confirmed by requester)
- `numOfVideos`: `10`
- Block title: omitted
- `--vvs-card-height`: script default
- `lazyLoad`: off
- Script URL: `https://staging.dmvs-apac.com/vertical-video-story/vv-stories.min.js` (version not verified)
- Referrer: the page keeps `<meta name="referrer" content="no-referrer">`. The VVS script uses `referrerpolicy="no-referrer-when-downgrade"`, and the helper `script#vvs-referrer-exception` placed right before it applies the same policy to VVS-created `iframe`, `script`, `img` and `link` elements and `fetch()` calls for `dailymotion.com`, `dmcdn.net` and `dmvs-apac.com`.

### Validation checks

- Exactly one `.vv-story` element with `playlistId` and `playerId` set
- Placement confirmed in the DOM: 3 cards before it, the INMA card right after it, parent `#news-grid`, spans the full grid width
- Script order: `.vv-story` → `#vvs-referrer-exception` → `vv-stories.min.js`, at the end of `body`
- Helper JavaScript parses without errors
- All 9 news cards preserved; page-wide referrer policy preserved
- `original/index.html` and `original/snapshot.json` are unchanged (checksums verified)

### VVS limitations

- Not rendered in a browser inside Dust: carousel rendering, playback, ads and playlist content are not verified.
- The staging script version (expected v2.1.0) could not be verified because the script host is not reachable from the Computer.
- The referrer helper does not cover XHR requests or players inserted as raw HTML. Check the real `Referer` header in browser DevTools.
