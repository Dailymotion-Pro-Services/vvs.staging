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

- Status: pending confirmation
