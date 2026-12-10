# Deploying go.inframerisk.com

Two Render static sites, both from this repo, both publishing `public`.
The only difference between them is the branch they track.

| | Service | Branch | Serves |
| --- | --- | --- | --- |
| Staging | `go.inframerisk.com-staging` | `claude/inframe-risk-landing-pages-z1j9sg` | work in review |
| Production | `go.inframerisk.com` | `main` | approved copy only |

## Where each site answers

| | Address |
| --- | --- |
| Production | `https://go.inframerisk.com` |
| Staging | `https://inframe-risk-contractor-insurance.onrender.com` |

**`go.inframerisk.com` went live on 12 Nov.** The custom domain is
attached to the production service, and the service's own hostname,
`go-inframerisk-com.onrender.com`, now redirects to it. Use the custom
domain everywhere, Google Ads final URLs included. Neither Render
hostname matches its service name, which is why both took a hunt to
find; they are recorded here so nobody repeats it.

Pages append `?page=<slug>` to their own URL once loaded. That is the
attribution script naming the landing page for Fillout, not something
to put in an ad. A `page` value already in the URL is left alone, so an
ad can override it if a campaign ever needs to.

## Settings, identical on both

| Setting | Value |
| --- | --- |
| Build Command | *(leave blank)* |
| Publish Directory | `public` |
| Root Directory | *(leave blank)* |

Nothing is built. Every page is one self-contained HTML file with its CSS
inline, and the typeface is self-hosted from `public/assets/`. Google
Fonts is no longer used. The external requests are the Fillout embed and
Tag Manager.

## What each URL serves

| Path | Page |
| --- | --- |
| `/` | General contractor, so the root domain shows a real landing page |
| `/general-contractor-insurance` | General contractor |
| `/subcontractor-insurance` | Subcontractor, with per-trade insertion on `?trade=` |
| `/builders-risk` | Builder's Risk |
| `/pages` | Index of the set, with the campaign notes |
| `/thank-you` | Confirmation, qualified lead, fires the primary conversion |
| `/thank-you-received` | Confirmation, below the revenue floor, fires the secondary conversion |
| `/wireframe.html` | The source review document |

Both confirmation pages are identical to the visitor. The only difference
is the URL, which is what lets Google Ads count the two apart.

`/` and `/general-contractor-insurance` are two copies of the same page.
They differ only in the depth of the `assets/` path. **Edit the one in
`public/general-contractor-insurance/` and copy it to `public/index.html`,
changing `../assets/` to `assets/`.** Editing one and not the other leaves
the root domain, which is the address the client visits, showing stale
copy.

### Retired paths, now 404

Four paths served a page until the Brand 2.0 promotion on 10 Dec and
return 404 from then on. Verified against production.

| Path | What happened |
| --- | --- |
| `/contractor-insurance` | Subcontractor page, moved to `/subcontractor-insurance` |
| `/counterparty-compliance` | Retired outright. The campaign was cut and there is no replacement page |
| `/broker` | Quality Score mockup, folded into `/general-contractor-insurance` |
| `/trade` | Quality Score mockup, folded into `/subcontractor-insurance` |

**The Google Ads plan's Landing Page Map still names the old paths.**
Every campaign was paused when these pages went, so nothing broke, but
the final URLs are wrong now. Check the destination of each ad group
against the table above before switching any campaign back on.

`/pages` and `/wireframe.html` are internal: the mockup index with the
campaign notes, and the source review document. Both answer publicly on
`go.inframerisk.com` to anyone holding the URL. They carry `noindex`, so
search will not surface them, but they are not access-controlled.

## Promoting staging to production

Merge the working branch into `main`. Production redeploys on its own.
Nothing else differs between the two environments, so anything that looks
right on staging looks the same in production.

## Pointing go.inframerisk.com at the production site

**Done on 12 Nov. Kept for reference, and for staging if it ever gets a
subdomain.**

DNS for `inframerisk.com` is hosted on **AWS Route 53** (nameservers
`ns-456.awsdns-57.com` and three siblings). The main site sits behind
CloudFront. Adding `go` is a new subdomain and leaves the main site
alone.

1. In Render, open the **production** service, then Settings, then Custom
   Domains, then Add Custom Domain. Enter `go.inframerisk.com`.
2. Render shows a DNS record to create. For a subdomain it is a CNAME
   pointing at the service's own `<name>.onrender.com` hostname. Copy that
   hostname exactly.
3. In the AWS console, open Route 53, then Hosted zones, then
   `inframerisk.com`, then Create record:
   - Record name: `go`
   - Record type: `CNAME`
   - Value: the `onrender.com` hostname from step 2
   - TTL: `300`
   - Routing policy: Simple
   Leave Alias off. Alias records only point at AWS resources.
4. Save, wait a few minutes, then click Verify in Render. Render issues the
   TLS certificate on its own once the record resolves.

Do not change the existing records for `inframerisk.com` or
`www.inframerisk.com`. Those serve the main site through CloudFront.

Staging can stay on its `onrender.com` URL. If it ever gets a subdomain,
the steps are the same with a different record name, and it must keep the
`noindex` tag so the two sites never compete in search.

## Before production takes ad traffic

Campaigns are paused as of 10 Dec. Three things to settle before they go
back on.

1. **Correct the final URLs.** See the retired paths above. This is the
   one that breaks ads outright.
2. **There is no Google Ads conversion tag on any page.** Both
   confirmation pages load Tag Manager and nothing else, and how Fillout
   signals a completed submission back to the page has never been
   confirmed. Without that signal Smart Bidding optimises blind.
3. **`noindex, nofollow, noarchive, nosnippet` is still on every page,
   and staying there by decision.** Ads serve normally with it; organic
   traffic does not accumulate. Revisit if these pages are meant to earn
   long-tail search traffic.

The copy approval register was cleared on 12 Nov. Nothing is waiting on
sign-off.

## If the root shows the review document

There is nothing servable at the repository root any more: no HTML, no
assets. The wireframe lives at `source/wireframe-v1.html`, outside the
publish directory, and is served properly at `/wireframe.html`.

So if `/` ever shows the wireframe again, the build being served is older
than this change. If `/` returns 404 instead, the Publish Directory is not
set to `public`, which is the setting to fix.

## Editing

`public/` is the only copy. Edit the page in `public/<slug>/index.html`.
Shared artwork lives once in `public/assets/` and every page reaches it as
`../assets/`.

The Fillout embed uses two hosts: the script comes from
`server.fillout.com` and the iframe it injects from `embed.fillout.com`.
Both are preconnected in each page's head, and the script is preloaded
there while still executing at the end of the body. If the embed is ever
swapped, confirm the iframe host rather than assuming it: the obvious
guess, `forms.fillout.com`, is wrong and costs a handshake on the
critical path.
