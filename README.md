# Bentolink

A Filipino link-in-bio built for the PH creator economy, live at **[bentolink.win](https://bentolink.win)**.

Bento-grid link pages with the tiles Filipinos actually use: **GCash**, **Shopee & TikTok Shop**, Messenger, rate cards, and an "open for collab" status. Built for nano/micro-influencers, Shopee/TikTok Shop sellers, MSMEs, and gaming communities that want a shareable hub without running a hackable website of their own.

---

## Why it's interesting (infrastructure & engineering)

The product is deliberately self-hosted on a single VPS rather than a managed platform, so a lot of the work is production infrastructure and hardening for a public free tier under constant abuse.

- **Self-hosted, containerized deploy.** A multi-stage `Dockerfile` (deps to builder to runner, Next.js standalone output, non-root user) and a `docker-compose` stack run on a **Hetzner VPS** via **Coolify** (Docker PaaS, Traefik + automatic Let's Encrypt), behind **Cloudflare** (DNS, SSL Full-Strict, WAF, Bot Fight Mode).
- **Database is internal-only.** PocketBase has no public domain in production. It's isolated on the Docker network, reachable only server-side. A one-shot `setup` service provisions the schema on deploy, gated on a healthcheck. Every browser-facing asset from the DB is proxied through the app, never served from the DB origin directly.
- **Automated, self-verifying backups.** Database snapshots are pushed off-site to **Cloudflare R2** on a schedule, and the backup job verifies its own output rather than just assuming the upload worked.
- **Production debugging, done for real.** Diagnosed and fixed a build that passed locally but failed in a clean container (an isolated sub-project leaking into the type-check), and a deploy that was OOM-killed during type-checking on a memory-tight shared VPS (reduced the build's peak memory to fit). Runtime errors go to **Sentry**, tunneled same-origin so ad-blockers and CSP don't drop events.
- **Security is a binding requirement, not an afterthought.** Server-side-only DB access with per-request auth; SSRF-guarded fetches (block loopback/metadata/private IPs, re-validate after redirects) for the link scraper; IPs stored as `HMAC(secret, IP)`, never raw; uploads sniffed by magic bytes, re-encoded via `sharp` (EXIF stripped, SVG rejected), never inline-served; strict CSP + security headers; and privilege fields (premium/verified) that live in a separate server-only collection so users can't self-grant them.

## Features

- Drag-and-drop **bento tile builder** (`@dnd-kit`) with a live phone-frame preview
- **Appearance studio**: theme presets, custom color / gradient / photo backgrounds (blur, dimming, tint, position), fonts, and tile corners, all plan-gated and downgrade-safe
- PH-native tiles: GCash QR, Shopee / TikTok Shop with og-scraping, Messenger `m.me` builder, rate cards, social rows
- **Analytics** (views, clicks, device/country/referrer breakdowns) from a per-view event log, not a write-hotspot counter
- **Manual GCash payments** with admin reconciliation, a **referral program**, custom vanity URLs (Premium), and email verification / password reset
- SEO: dynamic sitemap, JSON-LD, per-profile and homepage OG images, `noindex` on thin profiles
- A **Remotion**-rendered hero video on the landing page

## Stack

| Layer | Choice |
|---|---|
| Framework | Next.js 15 (App Router) + React 19 + TypeScript |
| Styling | Tailwind CSS v4 + shadcn/ui |
| Backend | PocketBase (self-hosted, SQLite) |
| Images | `sharp` (re-encode, resize, blur, EXIF strip) |
| Hosting | Hetzner VPS + Coolify (Docker) |
| Edge | Cloudflare (DNS, SSL, WAF) |
| Email | Resend |
| Monitoring | Sentry |
| Backups | Cloudflare R2 |

## Architecture notes

- **PB access is per-request, never a module singleton** (a shared server instance would leak auth between users). A separate admin-token client is used only for trusted server operations.
- **`NEXT_PUBLIC_PB_URL` is banned.** The prefix would bake the internal DB URL into the client bundle, so all DB access is server-side via `PB_URL`.
- **Public profiles are SSR + ISR-cached** with real metadata, so a page view doesn't hit the database.
- Secrets come from environment variables only (referenced as `${VAR}` in compose, never committed).
