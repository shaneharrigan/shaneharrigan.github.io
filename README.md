# Shane Harrigan

Hi there 👋

## Web analytics

The site uses Cloudflare Web Analytics for page views, popular pages, referrers, and
Core Web Vitals. No extra analytics package or hosting change is required.

1. Add `shaneharrigan.github.io` in Cloudflare **Web Analytics** and use manual snippet installation.
2. Copy the public site token from the snippet, not a Cloudflare account API token.
3. Set the GitHub Actions repository variable `PUBLIC_CLOUDFLARE_WEB_ANALYTICS_TOKEN`.
   The Pages workflow passes it to the build.

For a local production build, put the same variable in the ignored `.env.production`
file or set it in your shell before running `npm run build`. Leave it unset to
disable analytics. A configured token must contain 32 hexadecimal characters;
invalid values fail the build.

The beacon loads only from production-built pages served over HTTPS on the exact
hostname configured in `astro.config.mjs`. It is not loaded by the dev server or on
local preview hosts, and it respects `navigator.doNotTrack === '1'`.
Do not enable Cloudflare's automatic snippet injection as well: each page should
load only one beacon.

The footer links to `/privacy/` with a description of the data collected.
Cloudflare still processes network requests; cookie-free analytics is not a
guarantee of anonymity or exemption from applicable privacy requirements.
