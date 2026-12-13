# AGENTS.md — orientation for agents working in this repo

makepx ([madebydia.com/makepx](https://madebydia.com/makepx/)) is a social
media image size reference (X, Instagram, LinkedIn, YouTube, Discord, Open
Graph) plus a pointer to [codesnap](https://github.com/madebydia/codesnap)
for generating code screenshots at those exact sizes. Single HTML file, no
build step, no dependencies.

## Working here

- `index.html` is the entire site; `llms.txt` is the machine summary;
  `codesnap-example.png` doubles as og:image.
- Test by serving the folder and checking the table renders (desktop +
  mobile), outbound links resolve, and og tags point at the right image.
- After pushing, verify the live page (branch-based Pages from `main`;
  builds can fail silently).

## Deploy and history

- Branch-based GitHub Pages from `main`, no deploy workflow, no CNAME. A
  scheduled weekly link check runs in `.github/workflows/weekly-check.yml`
  (Fridays 22:41 UTC) against `https://madebydia.com/makepx/`.
- **Domain history (gotcha):** the repo was formerly `makepx.com` and served
  at that own domain, which is now completely unregistered. The CNAME was
  removed 2026-11-28; canonical/og:url are `https://madebydia.com/makepx/`.
  Never restore the CNAME or reference the old domain.
- Madebydia.com is Cloudflare-proxied → no HTTP→HTTPS redirect at the Pages
  level. Known, not fixable in-repo.

## Conventions and gotchas

- Dimension claims in the table must match reality — spot-check real PNG
  dimensions before committing size claims (a 1200x675-vs-630 mismatch
  happened before).
- Analytics: none. Plausible was removed 2026-12-12 (PR #5) because the site
  ID itself was dead (its dashboard 404'd). Do not re-add analytics unless a
  fresh Plausible site is created first. No robots/sitemap needed (single page).
- The repo's homepage field still points at `http://makepx.com/` — the dead
  old domain the docs say never to reference. Stale and worth ignoring
  (changing it is an owner settings change).
