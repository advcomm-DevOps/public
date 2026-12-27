# scomm-well-known-worker

Cloudflare Worker for serving `.well-known/apple-app-site-association` and `.well-known/assetlinks.json` with correct `application/json` content-type.

## Files

- **`.well-known/apple-app-site-association`** - Apple App Site Association for iOS app verification
  - Team ID: `WA7GC3J8GA`
  - Bundle ID: `ai.scomm.mail`
  - OAuth paths: `/oauth2/*`

- **`.well-known/assetlinks.json`** - Digital Asset Links for Android app verification
  - Package name: `ai.scomm`
  - SHA256: `67:F3:76:0B:D4:D5:65:26:EE:66:9D:CC:59:D3:F1:D3:CF:B4:D9:84:3E:88:90:63:4C:EB:F8:E9:E8:34:EA:F2`

## How a change goes live

`https://public.scomm.ai` is served by nginx on our own server, not by GitHub
Pages. A push here does not change the live site. After it, run the job **Deploy
Public Content** in `advcomm-DevOps/public` by hand, from its Actions tab or with:

```bash
gh workflow run deploy.yml -R advcomm-DevOps/public
```

The job reads this repository, uploads the pages, and fails if the live pages do
not match afterwards. That repository does not need to be synced first.

It covers `*.html` in the list inside the job, and `.well-known/`. It does not
cover `oauth2/`: nginx answers `/oauth2/callback` from its own settings.

**Planned:** once phones return to `scomm://auth-callback` and the old sign-in
address is retired, `oauth2/` and `.well-known/` go away and this site moves to
GitHub Pages. Until then the domain must stay on our server. The steps are in
`docs/no-server-contact.md` of the app repository, under S8.

## Development

```bash
wrangler dev
```

Then visit `http://localhost:8787/.well-known/apple-app-site-association`

## Deployment

- Worker URL: `summer-heart-ed70.dev1-advcomm.workers.dev`
- Public Domain: `public.scomm.ai` (via Cloudflare DNS CNAME)
