# cf-gh-proxy

GitHub proxy on Cloudflare Workers: accelerate release/archive/raw/gist/api/tags downloads and `git clone`, by prefixing your proxy domain.

Based on [zFlqwovo/gh-proxy](https://github.com/zFlqwovo/gh-proxy) (MIT). Single file, zero dependencies.

## Deploy

```bash
npm i -g wrangler   # if not installed
wrangler login
wrangler deploy
```

Result: `https://gh-proxy.<account>.workers.dev`

## Usage

Prefix any GitHub URL:

```
https://gh-proxy.<account>.workers.dev/https://github.com/user/repo/releases/download/v1.0.0/file.zip
https://gh-proxy.<account>.workers.dev/github.com/user/repo/blob/main/README.md
https://gh-proxy.<account>.workers.dev/raw.githubusercontent.com/user/repo/main/README.md
```

Git clone via insteadOf:

```bash
git config --global url."https://gh-proxy.<account>.workers.dev/".insteadOf "https://github.com/"
```

## Config

Edit `src/index.js` top constants:

- `ASSET_URL` — landing page
- `PREFIX` — route prefix (default `/`)
- `Config.jsdelivr` — 0 direct proxy, 1 redirect to jsDelivr CDN
- `whiteList` — allowed path substrings (empty = allow all)

## CI / CD

GitHub Actions (`.github/workflows/deploy.yml`) deploys on push to `main` or manual dispatch.

Required repository secrets:
- `CLOUDFLARE_API_TOKEN` — token with `Workers Scripts:Edit` and `Workers Routes:Edit` (zone linkseek.net.cn)
- `CLOUDFLARE_ACCOUNT_ID` — `47ce24ced58f17c9fb15351adcbe67d4`

Route binding `gh.linkseek.net.cn/*` is declared in `wrangler.toml`; deploy will create it if the token has route permission.
