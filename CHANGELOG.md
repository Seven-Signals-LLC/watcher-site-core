# Changelog

## Unreleased

- `defaults.json`: the pricing list no longer promises a fixed schedule: "All seven signals, refreshed regularly" and "A prioritized plan, updated regularly" (previously weekly and monthly). Sites pick it up when they move to the next core version; live sites already set the same wording in their own `site.json`.
- `family.json`: DentalWatcher (dentalwatcher.com) replaces MediusWatcher (mediuswatcher.com), which it succeeds, in the Watcher family footer list. Other sites pick it up when they move to the next core version; a site never lists itself.
- Stripe checkout tags: the **Subscribe** button's Stripe payment link now carries `?utm_source=<site>&utm_medium=pricing` (for example `utm_source=garagewatcher`), so every checkout in Stripe records which Watcher site it came from. Set by `pricing.checkout_utm` in `defaults.json`; a site can override the tags or set `"checkout_utm": false`. Links that aren't `buy.stripe.com`, or already have `utm_source`, are unchanged. Sites built on the new core change only in that one link (ignoring `?v=` stamps). Test site: GarageWatcher.
- Use cases: new `templates/use-cases.example.json` as the starting point for a site's `content/use-cases.json`, replacing "start from FencePostWatcher's file" in `docs/use-cases.md`. It keeps FencePostWatcher's words as a worked example with example visuals only; real-data visuals and the proof strip are kept as `_real_visuals` and `_proof` shapes with null numbers, so no Watcher figures enter this public repo. No build change.
- Standard home page hero: `<!--core:hero-->` builds a full-bleed photo hero (ink scrim, headline low-left, demo button and trust line) from a new optional `hero` block in `site.json`, with an optional card from `src/partials/hero-aside.html`. Styles ship with the section (`partials/hero.css`, scoped to `.core-hero`) and take the site's colours and fonts from `core_theme`; the photo is preloaded in the page head. `docs/hero.md` has the details, and `templates/CLAUDE.md` makes it the default for new sites. Pilot: GroutWatcher. Pages without the marker build exactly as before (GroutWatcher checked byte-for-byte, ignoring `?v=` stamps).
- Docs only, no build change: new Watcher sites are designed with the `/hallmark` skill. `CLAUDE.md` has the rule, and new site repos copy `templates/CLAUDE.md` so it follows each site.
- `family.json`: FencePostWatcher (fencepostwatcher.com) and GroutWatcher (groutwatcher.com) added to the Watcher family footer list. Other sites pick them up when they move to the next core version; a site never lists itself.

## v0.4.0 (November 2026)

- Use cases: when a site has `content/use-cases.json`, the core builds `/use-cases/` from it with the same layout on every site (hero, platform proof strip, index, seven use case blocks with example and real-data visuals, closing demo section). The page ships its own scoped CSS and takes the site's colours and fonts from the new optional `core_theme` setting. `docs/use-cases.md` has the format and drafting rules.
- `defaults.json`: **Use cases** added to the standard menu after Solutions, matching DecorWatcher. Sites without a use-cases page don't show it, and footer links with `"key": "usecases"` are dropped there too.
- Pilot: FencePostWatcher, which was missing the page. Sites without `content/use-cases.json` and without a footer link keyed `usecases` build exactly as on v0.3.0 (ignoring `?v=` stamps). DecorWatcher keeps its hand-written page.

## v0.3.0 (November 2026)

- Industry report: when a site has `content/industry-report.json`, the core builds `/industry-report/` from it, with the same layout on every site (contents list, stat strips, charts, tables, funnel, numbered sources, closing demo section). `docs/industry-report.md` has the rules Claude follows to draft that file from the research document in the site's `research/` folder.
- Pilot: DecorWatcher's report moved from a hand-written page to `content/industry-report.json`; every page builds byte-for-byte the same (ignoring `?v=` stamps). Sites without the file build exactly as on v0.2.1.

## v0.2.1 (November 2026)

- Every site's **Subscribe** button now goes to one shared Stripe payment link (`pricing.checkout_url` in `defaults.json`), so the checkout is changed in one place. A site can still set its own in `site.json`.

## v0.2.0 (November 2026)

The DecorWatcher menu, demo wording and pricing become the shared standard, so every Watcher site says the same thing. Pilot: FencePostWatcher.

- `defaults.json`: standard menu (Why Us, The Signals, Solutions, Industry Report, Pricing, Contact), **Try the demo** button, login, demo and lead Worker links, and the default `words` and `pricing`. A site's own `site.json` keys still win.
- Shared sections a page pulls in with a marker: `<!--core:demo-button-->`, `<!--core:demo-trust-->`, `<!--core:demo-ps-->`, `<!--core:get-started-->` (client set-up form → watcher-leads Worker) and `<!--core:pricing-->`.
- `hrefs` in `site.json` repoints a standard link by key (for example the industry report).
- Sites that set their own `nav`, `cta` and `login_url` and use no markers build exactly as on v0.1.1 (checked on the sample site and FencePostWatcher).

## v0.1.1 (November 2026)

Optional settings found while moving FencePostWatcher onto the core. Sites that don't use them build exactly as before (DecorWatcher-style sample checked byte-for-byte, ignoring `?v=` stamps).

- `site.json`: `head` (extra head HTML on every page), `icons` (favicon links), `footer.legal` (bottom links), `organization.logo`.
- `og_image` is now optional; without it the social image tags are left out.
- Page meta: `head` for page-only head HTML (preloads, page styles).

## v0.1.0 (November 2026)

First release, extracted from the DecorWatcher site.

- Shared layout, header with menu and demo button, mobile menu and footer, all driven by `site.json`.
- Watcher family footer links from `family.json`.
- UXWizz and PipelineOn tracking, switched on per site.
- Build script with sitemap, and `templates/build.py` for site repos to fetch a pinned core version.
- Pilot: DecorWatcher builds byte-for-byte the same pages as before.
