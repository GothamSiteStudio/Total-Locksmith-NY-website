# totallocksmithny.com

This domain is retired. Every page permanently redirects to the matching page on
[alphalockandsafe.com](https://alphalockandsafe.com/). Nothing else is served from here.

## How the redirects work

- **GitHub Pages (now):** each old URL is a small page with an instant meta refresh,
  a JavaScript fallback, and `rel=canonical` pointing at the new URL. Google treats an
  instant meta refresh as a permanent redirect. Unknown URLs get `404.html`, which
  sends visitors to https://alphalockandsafe.com/service-areas/.
- **Cloudflare Pages (later):** `_redirects` holds real HTTP 301s for the same map,
  plus a catch-all. Cloudflare applies it before the static files.
- **Cloudflare DNS in front of another host:** recreate the same map as a Bulk
  Redirect list or Redirect Rules, with "preserve query string" on.

After a server-side 301 is live, use Google Search Console's Change of Address tool
for this property, pointing at alphalockandsafe.com. Keep the domain registered and
the redirects in place for at least a year.

## Redirect map

| Old path | New URL |
|---|---|
| `/` | https://alphalockandsafe.com/service-areas/ |
| `/pages/services.html` | https://alphalockandsafe.com/services/ |
| `/pages/service-areas.html` | https://alphalockandsafe.com/service-areas/ |
| `/pages/about.html` | https://alphalockandsafe.com/about-us/ |
| `/pages/faq.html` | https://alphalockandsafe.com/services/ |
| `/pages/contact.html` | https://alphalockandsafe.com/contact-us/ |
| `/privacy-policy.html` | https://alphalockandsafe.com/privacy-policy/ |
| `/totallocksmithny.com/` | https://alphalockandsafe.com/service-areas/ |
| anything else | https://alphalockandsafe.com/service-areas/ |
