# cf-gh-proxy

GitHub proxy on Cloudflare Workers: accelerate release/archive/raw/gist/api/tags downloads, `git clone`, and `git push`, by prefixing your proxy domain.

Based on [zFlqwovo/gh-proxy](https://github.com/zFlqwovo/gh-proxy) (MIT). Single file, zero dependencies.

## Deploy

```bash
npm i -g wrangler   # if not installed
wrangler login
wrangler deploy
```

Primary endpoint: `https://gh.linkseek.net.cn`

## Usage

Prefix any GitHub URL:

```
https://gh.linkseek.net.cn/https://github.com/user/repo/releases/download/v1.0.0/file.zip
https://gh.linkseek.net.cn/github.com/user/repo/blob/main/README.md
https://gh.linkseek.net.cn/raw.githubusercontent.com/user/repo/main/README.md
```

Git clone via insteadOf:

```bash
git config --global url."https://gh.linkseek.net.cn/https://github.com/".insteadOf "https://github.com/"
```

Git push via proxy (use a token in the URL):

```bash
git remote set-url origin "https://x-access-token:<TOKEN>@gh.linkseek.net.cn/https://github.com/<owner>/<repo>.git"
git push origin main
```

Or combine with insteadOf and a credential helper for token auth.

## Config

Edit `src/index.js` top constants:

- `ASSET_URL` — landing page
- `PREFIX` — route prefix (default `/`)
- `Config.jsdelivr` — 0 direct proxy, 1 redirect to jsDelivr CDN
- `whiteList` — allowed path substrings (empty = allow all)

Cache policy (in `httpHandler`):
- release/archive: 86400s (1 day)
- raw/gist: 300s (5 min)
- api: 60s
- cached responses include `Cache-Control: public, max-age=..., stale-while-revalidate=...`
- CF edge cache via `cf.cacheTtl` + `cacheEverything`

## CI / CD

GitHub Actions (`.github/workflows/deploy.yml`) deploys on push to `main` or manual dispatch.

Required repository secrets:
- `CLOUDFLARE_API_TOKEN` — token with `Workers Scripts:Edit` (deploy worker)
- `CLOUDFLARE_ACCOUNT_ID` — `47ce24ced58f17c9fb15351adcbe67d4`
- `CF_ROUTE_TOKEN` (optional) — privileged token with `Workers Routes:Edit` on zone `linkseek.net.cn`; used to bind `gh.linkseek.net.cn/*`. Falls back to `CF_PARENT_TOKEN` then `CLOUDFLARE_API_TOKEN`.

Route binding is attempted in CI with `continue-on-error: true`; if the token lacks permission, the worker still deploys to `*.workers.dev` and binding can be done manually.
