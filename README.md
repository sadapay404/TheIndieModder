# TheIndieModder — website

Static site for the Minecraft data packs. One HTML file per page, no build
step, no dependencies. Everything (pixel font, QR code, block art) is inlined.

## Structure

```
public/index.html              the catalogue page
public/chainbreak/index.html   ChainBreak pack page
public/timberaxe/index.html    TimberAxe pack page
public/jumpench/index.html     JumpEnchant pack page
public/ad-5283742-min/index.html  settings page (link generator, not linked in nav)
public/qr-usdt-bsc.png         the tip QR code
```

## Editing

Edit the HTML directly — it's plain HTML with the styles and script inline at
the top and bottom. No npm, no bundler, nothing to install.

Styles and scripts are duplicated into every page on purpose. There is no
shared stylesheet to update, so a CSS change has to be made in each page.

## Deploying

There is **no** GitHub Actions workflow here, and nothing deploys on push.

`main` is the source of truth for the code, but the live site is published to
Cloudflare separately (Workers & Pages → `theindiemodder`). Pushing to `main`
does not update the site by itself — the new files have to be uploaded to
Cloudflare.

Earlier attempts at an automatic deploy workflow were removed because they
failed on every run (see commits `204829f` and `cdb2e23`).

## Do not add

- `_headers` — caused repeated deploy failures
- `wrangler.toml`, `netlify.toml`, `vercel.json`, redirect rules
- any build step, package manager, or bundler
- external requests: no CDN, no web fonts, no analytics

## Notes

- The packs themselves live on Google Drive, not in this repo.
- Credits: TheIndieModder. Not affiliated with Mojang or Microsoft.
