# TheIndieModder — website

Static site for the Minecraft data packs. One HTML file, no build step,
no dependencies. Everything (pixel font, QR code, block art) is inlined.

## Structure

```
.github/workflows/deploy.yml   auto-deploys to Cloudflare Pages on every push
public/index.html              the catalogue page
public/chainbreak/index.html   ChainBreak pack page
public/timberaxe/index.html    TimberAxe pack page
public/jumpench/index.html     JumpEnchant pack page
```

## Editing

Edit `public/index.html` directly — it's plain HTML with the styles and script
inline at the top and bottom. No npm, no bundler, nothing to install.

Commit to `main` and the site updates itself in about 40 seconds.

## Deploying (one-time, this is already wired)

The workflow in `.github/workflows/deploy.yml` needs two repository secrets:

| Secret | Where to get it |
|---|---|
| `CLOUDFLARE_API_TOKEN` | dash.cloudflare.com/profile/api-tokens → Create Token → Custom → Account · Cloudflare Pages · Edit |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare dashboard → Workers & Pages → right sidebar |

Optional repository variable, only if your Cloudflare Pages project is not
named `theindiemodder`: `CLOUDFLARE_PROJECT_NAME`.

Add them under Settings → Secrets and variables → Actions.

## Notes

- The pack itself lives on Google Drive, not in this repo.
- Credits: TheIndieModder. Not affiliated with Mojang or Microsoft.
