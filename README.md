# Miracle Mike

One-page site for [realmiraclemike.com](https://realmiraclemike.com). It introduces the brand and sends people to Discord, X, and Instagram. Static HTML and CSS. No build step.

Nothing in this project changes DNS or domain settings. The records below are what to enter at GoDaddy when you are ready to point the domain at the host.

## Preview locally

From this folder:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

## Replace the logo

The wordmark is one file: [`assets/logo.svg`](assets/logo.svg). MIRACLE is baby blue, MIKE is orange, with a navy outline and shadow.

On the page it is the image inside the element marked `LOGO` in [`index.html`](index.html):

```html
<img class="logo" src="assets/logo.svg" alt="Miracle Mike" width="802" height="289">
```

To use your own art:

1. Save the new mark as `assets/logo.svg` (SVG) or `assets/logo.png`.
2. If the filename changes, update that `src`.
3. Set `width` and `height` to the image’s pixel size so the layout does not jump.
4. Keep the alt text as `Miracle Mike`.
5. Replace [`assets/og.png`](assets/og.png) so link previews match. [`assets/og-card.html`](assets/og-card.html) is the 1200×630 frame used to make it: open that file in a browser at that size and save a screenshot over `assets/og.png`.

The favicon is separate: [`assets/favicon.svg`](assets/favicon.svg), plus `favicon.ico` and `apple-touch-icon.png` at the site root.

## Colors

| Role | Hex |
| --- | --- |
| Sky / baby blue | `#7DD3FC` |
| Orange | `#FF8A3D` |
| Navy (text, borders) | `#0B1F4D` |
| White | `#FFFFFF` |
| Teal accent | `#2DD4BF` |

UI type is [Outfit](https://fonts.google.com/specimen/Outfit), shipped as `assets/fonts/outfit-latin.woff2` under the SIL Open Font License (`assets/fonts/OFL.txt`). The wordmark outlines are set in [Bungee](https://djr.com/bungee/) by David Jonathan Ross so the logo does not depend on a webfont.

## Deploy on Netlify

Netlify is the host to use. The free plan covers this site, includes HTTPS, and publishes a static folder with no build. GoDaddy can point the domain at it with one A record and one CNAME. Vercel’s apex address is different for every project, and GitHub Pages needs a GitHub repo. This project does not.

1. Sign in at [netlify.com](https://www.netlify.com/).
2. Add a site → **Deploy manually**, and drop this folder on the upload target. Or connect the git repo later and set the publish directory to the repo root (see `netlify.toml`). There is no build command.
3. Netlify gives you a `https://something.netlify.app` address immediately. That is the preview URL until the custom domain is attached.
4. In the site’s **Domain management**, add `realmiraclemike.com`. Netlify also adds `www.realmiraclemike.com`.
5. Set the **primary domain** to `realmiraclemike.com` so `www` redirects to the apex.
6. Add the two DNS records below at GoDaddy. Leave the nameservers alone.
7. After DNS propagates, Netlify issues the certificate. HTTPS is not ready until those records are the only ones for `@` and `www`.

You can also deploy from the folder with the Netlify CLI (`npx netlify-cli deploy --prod --dir .`) after you log in.

## DNS at GoDaddy

Do this yourself in GoDaddy. Do not change the nameservers, and do not turn on GoDaddy domain forwarding. Forwarding locks the apex A record and will overwrite it.

GoDaddy → **Domain Portfolio** → **realmiraclemike.com** → **DNS** → **DNS Records**.

Before you add anything:

- If a record already exists for `@` or `www`, edit that row. Do not add a second one.
- Delete any **AAAA** records on `@`. Netlify’s load balancer does not answer on IPv6, and a leftover AAAA blocks the certificate.
- Delete GoDaddy’s parking A record if it is still on `@` (often named Parked).

| Type | Name | Value | TTL |
| --- | --- | --- | --- |
| A | `@` | `75.2.60.5` | 1 hour, or 600 seconds |
| CNAME | `www` | `your-site-name.netlify.app` | 1 hour, or 600 seconds |

Replace `your-site-name.netlify.app` with the exact subdomain Netlify shows for this site (Domain management). It looks like `brave-curie-12345.netlify.app`.

GoDaddy notes:

- The name `@` means the root domain. Do not type `realmiraclemike.com` in the name field. GoDaddy appends the domain itself.
- Do not put a CNAME on `@`. GoDaddy rejects it, and a CNAME at the apex would knock out every other record on the root.
- Netlify’s preferred apex record is an ALIAS, ANAME, or flattened CNAME to `apex-loadbalancer.netlify.com`. GoDaddy does not offer those, so the A record `75.2.60.5` is the fallback Netlify documents for external DNS ([Configure external DNS](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns/), updated October 28, 2025). Confirm the IP in Netlify’s **Pending DNS verification** panel when you add the domain. If that panel shows a different address, use the panel.

Check later:

```bash
dig +short realmiraclemike.com A
dig +short www.realmiraclemike.com CNAME
```

The apex should return `75.2.60.5`. `www` should return your `*.netlify.app` host.

## Update official picks

The front page has an **Official picks** card under the logo. To swap in the next card:

1. Edit the marked `OFFICIAL PICKS` block in [`index.html`](index.html): week, matchup, kickoff, plays, and odds.
2. Put the new PDF and page images in [`assets/picks/`](assets/picks/). Use dated filenames so cached copies do not stick around.
3. Point the page-image and PDF links at the new files.
4. Leave the logo, Discord / X / Instagram buttons, and footer disclaimer as they are.

## Links

- Discord: https://discord.gg/fwNerrMkGg
- X: https://x.com/realmiraclemike
- Instagram: https://www.instagram.com/realmiraclemichael/
