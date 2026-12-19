# spiralarms.dev

Static brand site for SpiralArms (brand of Serguei Yanush, JDG; the CEIDG business name is "Serguei Yanush"). Plain HTML + CSS,
no JS, no cookies, no external fonts or trackers — keep it that way or update
`privacy.html` (both EN and PL sections).

## Files
- `index.html` — home, contact, legal footer (UŚUDE art. 5 data: name, address, NIP, REGON, e-mail)
- `privacy.html` — website privacy policy, EN + PL (`#pl`)
- `404.html`, `logo.svg` (also the favicon), `styles.css`
- `CNAME` (custom domain for GitHub Pages), `.nojekyll`, `robots.txt`

## Preview locally
    python3 -m http.server 8000   # then open http://localhost:8000

## Deploy (GitHub Pages, free)
1. Create a public repo, push this folder, Settings → Pages → Deploy from branch `main` / root.
2. Settings → Pages → Custom domain: `spiralarms.dev`, tick "Enforce HTTPS" once the cert is issued (.dev is HSTS-preloaded: the site only works over HTTPS).
3. Recommended: verify the domain for your GitHub account (Settings → Pages → Add a verified domain) — adds a `_github-pages-challenge-<user>` TXT record.

## DNS at the registrar
| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| CNAME | www | `<github-user>.github.io.` |
| TXT | @ | `google-site-verification=…` (Google Search Console, domain property — needed for Play Console website verification) |
| MX / TXT | @ | e-mail forwarding for `contact@spiralarms.dev` — per the forwarding provider (registrar redirect or ImprovMX); add SPF |

## Before publishing
- [ ] `contact@spiralarms.dev` forwarding works (send a test mail)
- [ ] If hosting or e-mail provider changes, update the "Data processed" / "Recipients" sections in both languages
- [ ] Each app gets its own privacy page (and account-deletion page if it has accounts) before release
