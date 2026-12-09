# PortMatrix — MacBook Thunderbolt 4 & 5 Dock Guide (2027)

Static, zero-iframe 2027 hardware comparison and interactive MacBook dock matcher built for GitHub Pages (`https://danireviews.github.io/thunderbolt-dock-macbook-guide/`).

## Verified 2027 Models Covered

- **CalDigit TS4** — Thunderbolt 4 / USB4, 18 ports, 98W sustained host PD, 2.5 GbE Ethernet, 1× DisplayPort 1.4 + 2× downstream TB4 + UHS-II SD/microSD 4.0.
- **Anker Prime Thunderbolt 5 Dock** — Thunderbolt 5, 14 ports, 140W PD 3.1 host charging, 2.5 GbE Ethernet, dual 8K@60Hz or dual 4K@144Hz on TB5 hosts, muxed HDMI 2.1/DP 2.1 + 2× TB5 downstream.
- **Plugable TBT4-UDZ** — Thunderbolt 4, 16 ports, 98W certified PD (100W max), 2.5 GbE Ethernet, native 2× HDMI 2.0 + 2× DisplayPort 1.2 (zero display dongles needed).
- **OWC Thunderbolt Dock (11-Port)** — Thunderbolt 4, 11 ports, 96W host PD, 1 GbE Ethernet, dual 4K@60Hz via 3× downstream TB4 ports.

## Architecture

- Pure static HTML, CSS, and progressive-enhancement ES modules (`dist/` output with zero iframes).
- Four pre-rendered SEO pages: `index.html`, `compare.html`, `buying-guide.html`, and `disclosure.html`, plus `robots.txt` and `sitemap.xml`.
- Structured JSON-LD (`WebSite`, `Article`, `ItemList`, `FAQPage`, and `BreadcrumbList`).
- Amazon Associates tracking ID is injected exclusively at build time through the `AMAZON_AFFILIATE_TAG` environment variable and never hardcoded in repository source files.

## Local Verification & Build

```bash
npm test
npm run build
```

Set `AMAZON_AFFILIATE_TAG` and `SITE_URL` in GitHub Actions repository variables to deploy automatically via `.github/workflows/deploy.yml`.
