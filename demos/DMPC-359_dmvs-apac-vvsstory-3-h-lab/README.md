# DMPC-359 – dps-vvs demo – dmvs-apac-vvsstory-3-h-lab

- **Jira:** [DMPC-359](https://dailymotion.atlassian.net/browse/DMPC-359)
- **Partner:** dmvs-apac (staging) – Vertical Video Story lab dashboard
- **Source URL:** https://staging.dmvs-apac.com/VVSStory-3-h/lab/index.html
- **Requester:** sk hassan (sk.hassan@dailymotion.com)

## Phase 1 – Original replica

- **Status:** published
- **Captured at:** `2026-12-08T09:44:00Z`
- **Capture method:** browse capture rebuild (full-page screenshot + content extraction; n8n raw-HTML fetcher kit unavailable)
- **Original path:** `demos/DMPC-359_dmvs-apac-vvsstory-3-h-lab/original/index.html`
- **Actual placement:** pending VVS confirmation
- **Original Pages URL:** https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-359_dmvs-apac-vvsstory-3-h-lab/original/index.html
- **Repository / branch:** `dailymotion-pro-services/vvs.staging` / `main`
- **Original HTML commit:** `eb15e894f296afe7d897dbe2b27e46fb9571317b`
- **Published at:** `2026-12-08T10:00:14Z`

### Snapshot metadata (`original/snapshot.json`)

The publisher accepts only `.html`/`.md`, so `snapshot.json` is recorded here:

```json
{
  "sourceUrl": "https://staging.dmvs-apac.com/VVSStory-3-h/lab/index.html",
  "capturedAt": "2026-12-08T09:44:00Z",
  "captureMethod": "browse capture rebuild (full-page screenshot + content extraction; n8n raw-HTML fetcher kit unavailable)",
  "ticket": "DMPC-359"
}
```

### Limitations

- Raw publisher HTML/CSS was not fetched: the Publisher Page Capture kit (n8n fetcher) is only available in the Publisher Demo Builder Pod. The page was rebuilt from the full-page screenshot and the extracted text and links.
- Fonts (Times New Roman serif; Arial sans for tags and the top-right link) were identified visually, not confirmed from source CSS. Tinos/Arimo from Google Fonts are used as fallbacks.
- The "Played by STREAM URL" explanation and the "Dailymotion Player Examples" link were hidden in the source screenshot. The replica shows them in an inferred hover/focus popover.
- Static page. The source JavaScript was not reproduced.
- Code checks passed (6 cards, all links absolute, no Dailymotion player or VVS markup). The replica was not rendered in a browser inside Dust.

## Phase 2 – VVS

- **Status:** published
- **Confirmed by:** sk hassan, 2026-12-09
- **Mode:** VVS-Stream (fixed stream template, default playlist)
- **Source used:** latest `original/index.html` from `dailymotion-pro-services/vvs.staging` / `main`
- **Requested placement:** after the card grid
- **Actual placement:** after `div#cards` (card grid), as the last block inside `main#dashboard`
- **VVS path:** `demos/DMPC-359_dmvs-apac-vvsstory-3-h-lab/vvs-stream/index.html`
- **VVS Pages URL:** https://dailymotion-pro-services.github.io/vvs.staging/demos/DMPC-359_dmvs-apac-vvsstory-3-h-lab/vvs-stream/index.html
- **Repository / branch:** `dailymotion-pro-services/vvs.staging` / `main`
- **VVS HTML commit:** `f66e7001e540427f686cf437e490bd7c0495981a`
- **Published at:** `2026-12-09T06:45:26Z`
- **Jira attachment:** `index.html` (attachment `692308`)
- **Playlist ID:** `xe2guy` · `data-vvs-id`: `dynamicStory`
- **Dynamic ad slide:** `adPlayer.id` `x3oz8`, every 4th slide (`adIndex % 4 === 0`), dataParams `customConfig[keyvalues]=sport%26basketball&customConfig[dynamiciu]=USERID%252F12345`
- **CTA config:** `xbs8jpu` → https://www.example.com · `xbs8jp6` "Explore more" → https://www.example3.com
- **Script:** `https://staging.dmvs-apac.com/VVSStory-3-h/vv-stories.js` with `referrerpolicy="no-referrer-when-downgrade"`
- **Referrer exception:** page sets `<meta name="referrer" content="no-referrer">`, so a scoped helper `#vvs-referrer-exception` is placed right before the VVS script (covers `dailymotion.com`, `dmcdn.net`, `dmvs-apac.com` and subdomains for `src`/`href` setters, `Element.prototype.setAttribute` and `window.fetch`).

### Validation checks

- One `.vv-story` container with `playlistId="xe2guy"` and `data-vvs-id="dynamicStory"`; its previous sibling is `#cards`, parent is `main#dashboard`.
- Script order: container → `VVStory` config → referrer helper → `vv-stories.js`.
- Inline scripts pass `node --check`.
- Diff against the original is a pure insertion; the 6 cards and all other markup are unchanged. `original/` was not modified.

### Limitations

- **Template correction:** the stock VVS-Stream config snippet was missing one closing brace (`SyntaxError: Unexpected token ';'`). One `}` was added to close the `dynamicStory` object; no values were changed.
- XHR requests and players inserted as raw HTML are not covered by the referrer helper. Check the real `Referer` header in browser DevTools.
- Playback, ad delivery, CTA behaviour and `vv-stories.js` availability were not checked in a browser inside Dust.
- Phase 1 limitations above still apply.
