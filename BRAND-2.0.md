# Brand 2.0 on the paid landing pages

The main site relaunched on Webflow (published 3 Dec 2026) as a full
rebrand, not a refresh. Nothing in the old landing page design system
survived it. This note records what changed here, where the assets came
from, and what is still outstanding.

**Done on this branch:** `/general-contractor-insurance` and its root copy
`/`. The other five pages are unchanged and still carry the old navy and
amber skin.

## Authority

`InFrame Risk Design System 2.0` (Claude artifact, published 25 Nov 2026),
which carries the *InFrame Style Guidelines, Bright Scout, Nov 2026* as its
authoritative source. Its `ui_kits/go-landing/` kit is a rebranded
reference for this exact page; the layout here follows it.

Two rules from that system are load-bearing and easy to break by habit:

- **Navy `#222F3E` and amber `#EFB921` are retired. Never use them.**
- **Switzer Regular 400 is the only weight, everywhere** — headlines,
  body, eyebrows and buttons alike. Hierarchy comes from size and colour.
  There is no bold on these pages.

## Token map

| Role | Was | Now |
| --- | --- | --- |
| Ink | `--slate-05` `#222F3E` | `--black` `#1F1F1F` |
| Page ground | `--slate-01` `#F4F6FB` | `--white`, alternating `--beige` `#F7F6F4` |
| Primary action | `--amber-05` `#EFB921` | `--iron` `#8C3014` |
| Action hover / press | `#F5CA52` / `#FDDC80` | `--iron-700` `#6E2510` / `--iron-900` `#4A190B` |
| Secondary text | `--slate-04` `#37485A` | `--grey-600` `#606060` |
| Hairlines | `--steel-01` `#E1E5F0` | `--grey-100` `#DCDCDC`, `--beige-300` `#E3E0DA` |
| Focus ring | amber | `--teal` `#698893` |
| Typeface | Manrope 600/700, Google Fonts | Switzer 400, self-hosted |
| Radius | 2px everywhere | 2px controls, 4px cards |
| Container | 1160px | 1280px |

### Teal is not a button

The new site uses teal `#698893` for its primary CTA. White text on it
measures **3.79:1**, below the 4.5:1 WCAG AA floor for normal text; dark
text on it is **4.35:1**, also failing. Iron with white text is **8.24:1**.

The design system already resolves this — it sets `--action-primary: iron`
and lists teal as the focus ring — so iron is the CTA here and teal never
carries a label. (The main site's own teal buttons have the same problem
and are worth raising with whoever owns the Webflow build.)

## Assets

Pulled from the design system and re-encoded for a paid page. The page
loads **308 KB** before the fold (HTML + font + hero + logo) and about
**381 KB** of assets in total, against roughly 450 KB for the old skin.

| File | Source | Treatment |
| --- | --- | --- |
| `Switzer-Regular.woff2` | `uploads/Switzer-Regular.woff2` | Unchanged, 16.7 KB. Self-hosted, so the Google Fonts request is gone. |
| `hero-site-team.jpg` | `assets/photography/site-team-aerial.jpg` | 1600px, q66, progressive |
| `cta-workers.jpg` | `assets/photography/workers-silhouette.jpg` | 1600px, q74 |
| `sketch-documents.webp` | `assets/illustrations/sketch-documents.png` | 900px WebP, 1.3 MB → 44 KB |
| `inframe-logotype-black/white.svg`, `inframe-logomark-white.svg` | `assets/logo/` | Unchanged. Official files only — never redraw or recolour. |

The stepped "skyline" edges are inline SVG (~250 bytes each) traced from
`assets/shapes/shape_beige_3.png` and `shape_beige_4.png`, so each one
takes the colour of the band it steps into. The second illustration
(`sketch-connected-modules`) was left out: 127 KB for decoration on an
FAQ did not earn its place.

Old assets stay in `public/assets/`. `inframe-logo-white.png` is still
used by eight pages and `inframe-hero-city.webp` by two; they can go once
every page is migrated.

## What carries over untouched

The Fillout embed (`fkqNiqeJmsus`, one per page, in the hero, with
`data-fillout-inherit-parameters`), the attribution script that writes
`page` and keeps `gclid`, `gbraid`, `wbraid` and the five `utm_*` keys in
first-party cookies for 90 days, Tag Manager container `GTM-5PCQ4CBV` and
its noscript iframe, and every `tel:+18668111207` href, so the
click-to-call trigger configured inside the container keeps matching.

The `cta_click`, `form_view` and `form_start` dataLayer events from the
`lp-mockups-qs` branch are now on this page too. `form_start` is indirect
by necessity — Fillout renders cross-origin — so **verify it once on
staging**, where the embed actually loads.

## Social proof

New to this page: a Client results band carrying three published case
studies — DHR Construction, Leonard's Services and Kiely Properties — each
with one headline number and a link to the full story on
inframerisk.com. Every figure and the Aaron Kappe quote are taken
verbatim from those published pages. The Texas shopping center story was
left out: it is real estate, not a general contractor.

If any of those pages is edited or withdrawn, this band has to follow.

## Still outstanding

1. **The other five pages.** `/contractor-insurance`,
   `/counterparty-compliance`, `/broker`, `/trade`, `/builders-risk` and
   both thank-you pages are still on the old skin. They share the same
   structure, so the diff is largely mechanical.
2. **`noindex` is still live.** Every page, production included, still
   carries `noindex, nofollow, noarchive, nosnippet`. `DEPLOY.md` lists
   removing it as a pre-launch step; it has been live since 12 Nov. Ads
   still serve, but the organic long-tail the plan expects cannot happen.
   Left in place here deliberately — taking it off is a launch decision,
   not a design one.
3. **Decide between "InFrame" and "InFrame Risk".** The new site's nav,
   logo and body copy say InFrame; its FAQ says InFrame Risk and the
   footer says "© 2026 InFrame Risk Inc." This page says InFrame
   throughout except in the legal block and the copyright line, which are
   quoted exactly from the site.
4. **Remember the root copy.** Per `DEPLOY.md`, edit
   `public/general-contractor-insurance/index.html` and copy it to
   `public/index.html` with `../assets/` rewritten to `assets/`. Editing
   one and not the other leaves the root domain — the address the client
   visits — showing stale copy.
