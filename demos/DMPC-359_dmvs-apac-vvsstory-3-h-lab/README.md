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

- **Status:** pending confirmation
- **Placement:** pending VVS confirmation
