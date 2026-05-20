# butler-works-preview

Static HTML/asset mockups for **ButlerWorks**, served at
[butler.loganmiller.dev](https://butler.loganmiller.dev).

This is a placeholder while the real (Payload/Next.js) site is built. When the
real site is ready, point the Coolify app at the new repo and retire this one.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Homepage prototype — served at `/` |
| `preview.html` | Side-by-side iframe preview of `desktop.html` + `mobile.html` |
| `desktop.html` | Full desktop layout |
| `mobile.html` | Full mobile layout |
| `mp*.{jpg,webp,avif}` | Image assets referenced by the HTML files |

## Hosting

- **Platform:** Coolify on gpu1 (`build_pack: static`, nginx)
- **Domain:** butler.loganmiller.dev (via Cloudflare Tunnel)
- **Deploy:** push to `main` and Coolify auto-deploys (or `make deploy SERVICE=<uuid>` in `homelab-command`)
