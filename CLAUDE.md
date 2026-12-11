# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static website for Giulio's Pizza Restaurant in North Haven, CT (owner Sal Gagliardi). No build system, bundler, or package manager - plain HTML/CSS/JS. It replaces the old WordPress/Divi site on SiteGround.

**Vercel project alias:** https://giulios-pizza.vercel.app (308s to giuliospizza.com since launch) (project `giulios-pizza`, team chris-projects-5c36607c)
**Production domain:** giuliospizza.com - LIVE on Vercel since 2026-11-04 (DNS cut; the old WordPress site is still on SiteGround but no longer served).
**Repository:** https://github.com/webbersaur/giulios-pizza

## Development

- `vercel dev` previews clean URLs and redirects exactly as production. `python3 -m http.server` works for pages but every asset path is root-absolute (`/images/...`), so open it at the server root.
- Deploy: **push to `main`** - the Vercel project is Git-connected and auto-deploys production. Don't follow a push with a manual deploy.
- GitHub Pages (webbersaur.github.io/giulios-pizza/) was the original preview; turned off 2026-11-05. Don't re-enable it or "fix" the root-absolute paths for it.

## Routing (vercel.json)

`cleanUrls: true` + `trailingSlash: true`, so `menu.html` is served at `/menu/`, matching the old WordPress URLs (`/menu/`, `/catering/`, `/contact/`). Internal links use the `/menu/` form. All asset paths are root-absolute, because a relative `images/x.jpg` breaks on `/menu/`.

Redirect sources must be written in normalized form, with a trailing slash. Legacy WordPress URLs:
- `/top-shelf-lounge/` -> https://topshelfct.com/ (308). **The Top Shelf Lounge Google Business Profile website link points at `giuliospizza.com/top-shelf-lounge/`**, so never remove this redirect. Better still, change that GBP's website to topshelfct.com.
- `/photo-gallery/` -> `/about/`; `/menu-test/` -> `/menu/`; WordPress junk (`/hello-world/`, `/hello-world-2/`, `/sample-page/`, `/category/uncategorized/`, `/feed/`) -> `/`.

## Catering inquiries

No form, by decision (2026-11-04): Sal doesn't check email. The catering page sends people to the phone ((203) 239-3515) and EZCater. The old WordPress form went to giuliospizza87@gmail.com and got about 1 real submission a month. Don't add a form back unless someone will actually read it.

## Analytics

GA4 account "Giulio's Pizza", property giuliospizza.com (properties/562366614), measurement ID **G-N0ZSSKEKVT**, created 2026-11-04. The tag is inline in every page's `<head>` and only loads gtag.js on `giuliospizza.com` (vercel.app previews send nothing). Events: `click_to_call` (any `tel:` link) and `click_to_order` (Slice or EZCater links, with `order_service`), both carrying `link_location` (header/footer/content). Both starred as key events 2026-11-05 (after the first real hits). A tag change means editing all 8 pages.

## Business facts

- Giulio's Pizza Restaurant & Catering, 126 Middletown Ave., North Haven, CT 06473, (203) 239-3515.
- Hours (from the GBP, 2026-11-04): Sun-Thu 11 AM - 10 PM, Fri-Sat 11 AM - 11 PM. They appear in every footer, on the contact page and in the index.html schema; keep all three in sync.
- Top Shelf Lounge (same address, (203) 239-0083) has its own site, topshelfct.com (Divi on SiteGround). The homepage partner card links there.
- Email is Microsoft 365 (MX giuliospizza-com.mail.protection.outlook.com). DNS is at GoDaddy.

## Launch / DNS cutover

1. DONE 2026-11-04: `giuliospizza.com` (primary) and `www.giuliospizza.com` (308 -> apex) are on the Vercel project. They show "misconfigured" until step 2.
2. At GoDaddy, change ONLY these two records: apex `A @` 35.208.10.153 -> **216.150.1.1** (Vercel's current recommended IP; 76.76.21.21 also works), and `CNAME www` giuliospizza.com. -> **5e753bc7fca954ea.vercel-dns-016.com.** (or cname.vercel-dns.com.). Saving prompts an SMS code to Chris's phone (...7396). **Do not touch MX, autodiscover, or any TXT/SPF/DKIM records** - email is live on Microsoft 365.
3. DONE 2026-11-04: host-scoped redirect in vercel.json so `giulios-pizza.vercel.app` doesn't stay indexable as a duplicate:
   `{ "source": "/(.*)", "has": [{"type":"host","value":"giulios-pizza.vercel.app"}], "destination": "https://giuliospizza.com/$1", "permanent": true }`
4. DONE 2026-11-05 (all old URLs 308 correctly; sitemap submitted via API). Verify with `curl -o /dev/null -w '%{http_code} %{url_effective}' -L` on every old URL above, then submit sitemap.xml in Search Console. The Domain property `sc-domain:giuliospizza.com` was verified 2026-11-04 by a DNS TXT record (`google-site-verification=E-PrF5...`); never delete that TXT record.
5. DONE 2026-11-05: GitHub Pages turned off (webbersaur.github.io/giulios-pizza/ now 404s).

## Architecture

### Pages
- `index.html` - Homepage with hero, featured menu, partner links
- `menu.html` - Full menu with sticky category navigation
- `about.html` - Story, values, photo gallery (Meet Our Chefs section currently hidden)
- `catering.html` - Event types, packages, EZCater + call CTA (no form)
- `contact.html` - Contact info, Google Maps, photo gallery
- `pizza-trailer.html` - Wood-fired pizza trailer service (uses `Giulioswfpt.png` header logo)
- `mobile-bar.html` - Top Shelf Mobile Bar service
- `404.html` - noindex not-found page (Vercel serves it automatically)

### Styling
- `css/styles.css` - All styles using CSS variables for theming
- Colors: Deep red primary (#8B0000), warm cream (#FFF8E7), gold accents (#D4AF37)
- Typography: Playfair Display for headings, system fonts for body
- Mobile-first responsive design (breakpoint: 768px)

### JavaScript
- `js/main.js` - Mobile nav toggle, smooth scroll, menu nav active states

### Logos
- `images/giulios-web.png` - Main site header logo (all pages except pizza trailer)
- `images/Giulioswfpt.png` - Pizza trailer page header logo
- `images/giulios-pizza-logo-white.png` - Footer logo

## External Services

- **Online ordering:** Slicelife (https://slicelife.com/restaurants/ct/north-haven/06473/giulio-s-pizza-restaurant/menu)
- **Catering orders:** EZCater (https://www.ezcater.com/catering/pvt/giulios-pizza-restaurant-north-haven)
- **Pizza trailer site:** https://giuliospizzatrailer.com/

## Navigation Structure

All pages share the same nav: Home | Menu | About | Pizza Trailer | Mobile Bar | Catering | Contact

When adding/removing pages, update navigation in all HTML files (both header nav and footer links).

## Seasonal: holiday catering promo (added 2026-11-05)

A `.holiday-promo` section (`id="holiday-catering"`) with Sal's flyer (`/images/christmas-catering-north-haven-ct.webp` since 2026-12-11, the priced Christmas menu; before that `/images/holiday-catering-north-haven-ct.webp`) sits on index.html (after the Sunday special, links to /catering/) and catering.html (under the header, call + EZCater). Remove both sections after the holidays (early January); the CSS block at the end of styles.css can go too.
