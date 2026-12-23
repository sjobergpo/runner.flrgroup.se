# Runner · runner.flrgroup.se

Marketing, support, and privacy website for **Runner**, the Apple Watch running app. English only. Static HTML and CSS with self-hosted DM Sans and the original system font stack for the Runner wordmark. The only JavaScript is the Cloudflare Web Analytics beacon, which counts page views without cookies.

## Page views

Page views are in the Cloudflare dashboard under **Analytics & Logs → Web Analytics → runner.flrgroup.se**. The site is not proxied through Cloudflare; each page loads the beacon with the site token from that dashboard (`data-cf-beacon` before `</body>`). `scripts/check_site.py` requires exactly one beacon with a valid token on every page. If analytics changes, update the **Website** section of the privacy policy too.

## Combined dashboard

[Runner – Webb & App Store](https://dash.cloudflare.com/7a24728f75d1d43c3168c8a54e8ff1c6/dashboards/4afffbe7-913d-4174-acef-bddb807fbc9e) is saved in the Cloudflare account under **Observability → Dashboards**. It combines four stat cards with trend sparklines and a shared time range (initially **Last 24 hours**):

- **App Store – anrop (uppskattade klick):** total requests from **Workers Invocations**, filtered to Script equals `runner-appstore`.
- **Webb – sidvisningar:** total count from **RUM Pageload Events**, filtered to Request Host equals `runner.flrgroup.se`.
- **App Store – Worker-fel:** total errors from **Workers Invocations**, with the same Script filter.
- **App Store – CPU-tid totalt:** total CPU time from **Workers Invocations**, with the same Script filter. Cloudflare formats the duration automatically; it is a total for the period, not time per request.

The dashboard reads existing aggregate analytics; it does not enable Workers Logs or collect additional visitor data. App Store requests remain an estimate of clicks. The Worker's **Request Distribution** shows Cloudflare data centers (such as Portland/PDX), not visitor countries.

## App Store URLs

### Click counter

All eight App Store links go through `https://runner-appstore.per-pontus-sjoberg.workers.dev/`. This dedicated Cloudflare Worker immediately returns a **302** redirect to the campaign URL below, with `Cache-Control: no-store` so repeat clicks reach the Worker. The JSON-LD listing URL stays direct. The website still runs on GitHub Pages; no DNS change or additional browser script is needed.

Read the count in **Cloudflare → Workers & Pages → runner-appstore → Metrics → Invocations**, selecting the period you want, or use the combined dashboard above. This is an estimate of clicks, not unique people or downloads: bots, link previews, HEAD requests, other requests to the Worker, and our own tests can also be counted. Metrics may take a few minutes to appear and are available for up to three months, in time ranges of at most one week. There is no permanent total or breakdown by link. See [Cloudflare Workers metrics](https://developers.cloudflare.com/workers/observability/metrics-and-analytics/).

The Worker uses no database, cookies, browser storage, or visitor identifiers. Workers observability is explicitly disabled and the code writes no request logs. Cloudflare still processes requests, including IP addresses, to deliver the redirect and provide its built-in aggregate metrics. Keep the **Website** section of the privacy policy current when changing this behavior.

Source and deployment configuration are in `worker/`. To test and publish changes using the intended Cloudflare account:

```sh
node --test worker/index.test.mjs
npx wrangler@4 whoami
npx wrangler@4 deploy --config worker/wrangler.jsonc
```

Deploy and verify the Worker before publishing links to it. `GET /` and `HEAD /` redirect to the fixed campaign URL; query parameters cannot change the destination. Other paths return 404 and other methods return 405. Worker changes are tested by the GitHub workflow but deployed separately with Wrangler. If the Worker is unavailable, replace all eight tracked links with the direct campaign URL below, update the link checks, and publish the site to restore direct access to Apple.

### Apple destinations

| App Store field | URL |
| --- | --- |
| Marketing URL | https://runner.flrgroup.se/ |
| Support URL | https://runner.flrgroup.se/support/ |
| Privacy Policy URL | https://runner.flrgroup.se/privacy/ |

App Store listing: https://apps.apple.com/app/runner-running-watch/id6816334642 (no country code, so Apple opens the visitor’s own storefront). The site’s App Store links use the campaign link `https://apps.apple.com/app/apple-store/id6816334642?pt=127207286&ct=website&mt=8`, so visits and downloads from the website appear under **Analytics → Acquisition → Campaigns** in App Store Connect. The JSON-LD `installUrl` keeps the plain listing URL. The public contact address is **runner@flrgroup.se**.

## Local preview and checks

```sh
python3 scripts/check_site.py
node --test worker/index.test.mjs
python3 -m http.server 8765 --directory site
```

Open http://localhost:8765/. The check verifies local links, fragment destinations, required pages, metadata, image descriptions, contact links, and self-hosted assets. No build step is needed.

Before publishing content changes, inspect the homepage, technology, support, privacy, and 404 pages at phone, tablet, and desktop widths. Check keyboard focus and browser zoom. The original Runner app repository is separate and private; this public repository contains only website files and the selected public-facing artwork.

## GitHub Pages deployment

The workflow in `.github/workflows/pages.yml` checks the site on pull requests and deploys `site/` on relevant pushes to `main` or a manual **Publish website** run. The workflow uploads only `site/`, not the repository or app source. The `github-pages` environment is the deployment target.

In repository **Settings → Pages**, use **GitHub Actions** as the source. Set the custom domain to **runner.flrgroup.se**. Custom domains for Actions-based publishing are configured in Pages settings; a CNAME file in the source is not required.

### one.com DNS

Under the DNS records for **flrgroup.se**, create:

| Type | Hostname | Alias target | TTL |
| --- | --- | --- | --- |
| CNAME | `runner` | `sjobergpo.github.io` | Default (3600 seconds) |

The target does not include a repository name, path, or URL scheme. Configure the custom domain in GitHub before pointing the DNS record at it. Only the `runner` hostname is needed; the root, `www`, and other app subdomains retain their own configuration.

After DNS resolves and GitHub issues its certificate, enable **Enforce HTTPS** in Pages settings. Visit all three App Store URLs directly and check the certificate before using them in App Store Connect.

References: [GitHub custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site), [one.com CNAME records](https://help.one.com/hc/en-us/articles/360000803517-How-do-I-create-a-CNAME-record), [GitHub Pages IP logging](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection).

## Technology page

`/technology/` explains how Apple Watch measurements reach Runner through HealthKit workout APIs and Core Location, then how the workout and available route are saved to Apple Health. It is linked from every header and footer, plus the homepage section after outdoor and indoor runs. Keep these shared navigation links consistent, including on the 404 page; the mobile header uses two rows.

The diagram uses semantic HTML lists and decorative, original inline SVG illustrations, so its text and reading order remain usable without JavaScript or images. The four stages read left to right on desktop and stack on narrow screens. The expandable metric reference distinguishes Apple's measurements from Runner's calculations. Check future edits against `WorkoutManager`, `WorkoutRouteRecorder`, `MetricValues`, and `RouteDistance` in the private app repository. In particular:

- Outdoor pace uses HealthKit running speed; indoor pace is calculated by Runner from motion-based HealthKit distance. Runner does not directly use Core Motion.
- HealthKit distance is primary; filtered GPS distance is only a fallback when HealthKit has no distance yet. GPS is not a replacement source for outdoor current pace.
- Average pace, automatic lap pace, GPS filtering, and elevation gain include Runner's own calculations. Heart rate zone boundaries and time in zone come from HealthKit on watchOS 27 or later.
- Health and location measurements are not sent to the developer. Avoid saying data never leaves the watch: Apple-managed Health syncing and optional Strava uploads are described in the privacy policy.

`site/assets/works-with-apple-health.png` is Apple's unmodified official English badge, downloaded from [the artwork displayed in Apple's guidelines](https://developer.apple.com/licensing-trademarks/works-with-apple-health/images/badge-standard_2x.png). Its source is 424 × 118 pixels. Keep the artwork unchanged, at least 30 px high with clear space of at least one quarter of its displayed height, following [Works with Apple Health guidelines](https://developer.apple.com/licensing-trademarks/works-with-apple-health/). Use the badge once on the technology page; the diagram's illustrations are not Apple logos. The page includes trademark credits.

## Content and artwork maintenance

- Edit the HTML directly under `site/`. The shared header, footer, and metadata are repeated on the five pages; keep them consistent. Layout and color tokens are in `site/assets/style.css`.
- Update feature descriptions against the released app, especially purchase gating, requirements, permissions, controls, and sync. Do not describe unreleased capabilities as available.
- `app-icon.png` is a 512 × 512 render of the app repo’s Icon Composer file `.img/new_icon/new_runner.icon`. Render it with `"/Applications/Xcode.app/Contents/Applications/Icon Composer.app/Contents/Executables/ictool" new_runner.icon --export-image --output-file app-icon.png --platform iOS --rendition Default --width 1024 --height 1024 --scale 1`, then downscale it to an 8-bit 512 × 512 PNG. The `/usr/bin/ictool` shim does not support `--export-image`.
- `watch-artwork.png` comes from Runner’s existing app assets. The watch hardware canvas is cropped with CSS using the same geometry as the app’s watch preview. It is overlaid with the real metric screenshot.
- The watch screen uses six 416 × 496 captures of the real watch view with example data, one per main metric plus the heart rate zones and a custom workout (`watch-custom-workout.png`, from `website-planned-workout.png`): `watch-metrics.png` (PACE, cyan), `watch-average-pace.png` (AVG PACE, Midnight Blush), `watch-lap-pace.png` (LAP PACE, white), `watch-altitude-gain.png` (ALT GAIN, yellow) and `watch-heart-rate-zones.png` (PACE with the zone band and the heart rate centered under it, 138 bpm in zone 2). Regenerate them in the app repo with `.img/screenshots_workflow/store-assets.sh website` and copy them from `.img/screenshots_workflow/captures/website/` (`website-lap-pace.png` becomes `watch-lap-pace.png` and `website-heart-rate-zones.png` becomes `watch-heart-rate-zones.png`). The clock shows the simulator’s time, so start the run just after a minute boundary and check that they show the same time.
- The homepage pairs six radio controls with the matching watch screenshots. The heart rate zones example is listed first and selected by default. The screen change uses a short fade when reduced motion is off. Check the screen alignment and update the image descriptions when replacing these assets.
- `track-runner.jpg` and `trail-runner.jpg` are the generated editorial images for the homepage. When replacing them, check how the subjects are cropped at both desktop and mobile widths.
- Heart rate zones were released in Runner 1.1 and require watchOS 27 or later. They are included in Runner Pro and described on the homepage and in Support under `#heart-rate-zones`.
- Custom workouts, Runner Pro (formerly All Metrics), offline maps, and GPX routes are described as released since Runner 1.3.0. Keep the old purchase name in the recovery instructions for earlier versions.
- The map section uses `map-route-wide.webp` (3200 × 1800, desktop) and `map-route-tall.webp` (1290 × 2100, phones). Both are drawn with the app’s own `MapTileRenderer`, using the route and track colors from the app, from OpenStreetMap data around the Hellasgården test route in the app repo (never a personal run), 5.24 km in. `watch-map.png` is a 416 × 496 capture of the real watch map at the same point: the app repo’s `--store-screenshot=watch-map` scene with `--debug-map-distance=5240`. Keep the “© OpenStreetMap contributors” link on the picture; the map data license requires it.
- `social-preview.png` is the 1200 × 630 sharing image. Replace it when the headline or identity changes. Open Graph URLs intentionally point at the production custom domain.
- `app-store-badge.svg` is Apple’s official black “Download on the App Store” badge (en-us) from Apple Marketing Tools (toolbox.marketingtools.apple.com). Do not modify it.
- FLR Group is a brand, not a company. Refer to the developer as “we” or “us”; FLR Group appears only as the footer link.
- Keep `site/privacy/index.html` accurate when app or hosting data practices change and update its effective date. Saved Apple Health data is not deleted merely by removing Runner.

## Verification at initial publication

The initial site was checked in Safari at desktop, tablet, and phone widths. Core content and navigation require no JavaScript. Static checks cover every deployed page. Real workout behavior remains the app’s responsibility; this website does not change or validate sensor or HealthKit behavior.
