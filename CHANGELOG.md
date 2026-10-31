# Changelog — Witty Networks Web

All notable changes to the wittynetworks.com marketing/portal site are
tracked here.

## [0.1.0] — 2026-10-31, live/deployed

Initial build. Baseline tag created retroactively against the site's
actual current state — not a point-in-time snapshot of new work.

- Next.js scaffold with a public marketing surface (`app/(site)`:
  services, contact, about) and an internal portal (`app/(portal)`:
  engineer, client).
- `contact` API route live (validates submissions, pushes to ntfy).
  `support` and `appointments` routes are explicit 501 stubs pending
  Phase 2 Witty-agent integration (see `WITTY.md`) — this is why the
  version is 0.1.0, not 1.0.0.
- Brand/design tokens synced from Penpot (see `PENPOT_GUIDE.md`); bear
  paw favicon, WN bear mascot logomark in nav/hero, real Witty brand
  logomark swapped in for the placeholder.
- Multi-stage Docker deployment: pnpm install → `next build` → Next.js
  standalone output served on port 3000.
