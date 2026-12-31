# wildxcard-site

Marketing site for **WILD×CARD**, a roguelike card battle for iPhone and iPad by Very Important Company Inc.
Live at https://wildxcard.veryimportant.company

Plain HTML and one stylesheet (`assets/site.css`). No build step. The only JavaScript is the HeyCatch analytics snippet in each page's `<head>`, loaded from esm.sh.

## Source of truth for content

Copy, colours and prices come from the game repo (`~/Documents/Games/WILDxCARD`), not from this site:

- `Marketing/WILDxCARD-Brand-Bible.html` — voice, guardrails, visual tokens, verified feature list, the drift table.
- `WILDxCARD/Cards/WildType.swift` and `Cards/DeckDefinition.swift` — wild card names (UPPERCASE) and the free-deck gate.
- `WILDxCARD/Settings/PurchaseManager.swift` and `views/PaywallView.swift` — what Full Unlock unlocks.
- `WILDxCARD/Settings/GameConfig.swift` — targets, XP costs, the six difficulty tiers.

Rules that matter here: write WILD×CARD with the multiplication sign (the App Store title is locked as "WILDxCARD"), wild card names in UPPERCASE, × for every multiplier, state the paywall wherever a deck count appears ("Black Hole free, nine behind Full Unlock"), no invented features, no star-rating claims until the count is meaningful, not-black text on the gold fill (never white on gold).

## Layout

- `index.html` is the home page. `pricing/`, `roguelike-card-game/` and `changelog/` are one folder per page, each with an `index.html` inside.
- `assets/` holds the stylesheet and icons. `images/` holds the App Store screenshots (`wildxcard-*.jpg`, from the live listing) and the share image (`wildxcard-og.jpg`).
- `robots.txt`, `sitemap.xml` and `llms.txt` are for search engines and AI crawlers. Add new pages to the sitemap.
- `CNAME` tells GitHub Pages which domain to serve. `.nojekyll` stops Pages from running Jekyll.
- `404.html` is the not-found page. It uses root-relative paths because it can be served from any URL depth.

## Editing

Each page is a complete HTML file. The header and footer are copied between pages, so change them in every file.

Structured data (JSON-LD) lives in the `<head>` of `index.html`. Keep the FAQ answers identical to the visible text.

When a new version ships: update `changelog/index.html`, the `version-line` dates, `softwareVersion` in the JSON-LD, and the version in `llms.txt`.

## Analytics

Each page's `<head>` ends with the same HeyCatch `<script type="module">` (install guide: https://heycatch.ai/agents.md), so change it in every file like the header and footer. To update the SDK, replace the version in the esm.sh URL with what `npm view @heycatch/sdk version` prints (npm's `latest` tag, never a prerelease) in all five pages. `404.html` carries it too: GitHub Pages can't redirect, so the SDK on that page is what forwards HeyCatch's short links (`/x`, `/f`, …) to the home page.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000/

## Deploy

GitHub Pages serves `main` (repo `Very-Important-Company/wildxcard-site`). Merging a PR publishes.

DNS: a CNAME record for `wildxcard` pointing to `very-important-company.github.io` (same target as `eswb`, one name over).
