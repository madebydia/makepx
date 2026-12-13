# makepx

Social media image size reference + code screenshot tools.

**Live:** [madebydia.com/makepx](https://madebydia.com/makepx/)

## What

Quick reference for image dimensions across X, Instagram, LinkedIn, YouTube, Discord, and Open Graph. Plus [codesnap](https://github.com/madebydia/codesnap) for generating code screenshots to those exact sizes.

## Deploy

Static single-page site on GitHub Pages at [madebydia.com/makepx](https://madebydia.com/makepx/) — branch-based Pages from `main` (deploys need no workflow; a scheduled weekly link check runs in `.github/workflows/weekly-check.yml`, Fridays 22:41 UTC, against `https://madebydia.com/makepx/`). There is **no CNAME and must not be one**: the site previously lived at the now-unregistered domain `makepx.com`; the CNAME was removed 2026-11-28 so Pages serves the repo path. Do not restore a CNAME or old-domain canonical/og URLs.

## Files

- `index.html` — the whole page (reference table + codesnap examples)
- `codesnap-example.png` — og:image / example screenshot (1200x630)
- `llms.txt` — machine-readable summary

## Gotchas

- Canonical and og:url must stay `https://madebydia.com/makepx/` (the repo was
  formerly `makepx.com`; old GitHub URLs redirect, but don't reference the old
  domain anywhere).
- If you touch the reference table, spot-check the actual image dimensions —
  an alt text once claimed 1200x675 for a 1200x630 PNG.
- Analytics: none. Plausible was removed 2026-12-12 (PR #5): the site ID itself
  was dead (its dashboard 404'd), so the script pinged nothing. Do not re-add
  analytics unless a fresh Plausible site is created first.
- Single page, so no robots/sitemap.
- Known stale setting: the repo's homepage field still points at
  `http://makepx.com/` — the dead old domain. Don't follow that link; fix is
  an owner settings change.

## License

MIT

Built by [@madebydia](https://x.com/madebydia)
