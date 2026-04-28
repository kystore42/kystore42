# Portfolio — kystore

Detailed write-ups of the projects I'm most proud of. Most repositories are
private; I can grant read access on request.

## Contents

1. [tmakaz — Telegram Mini App casino (Go + React)](#tmakaz)
2. [XP-Pocalypse: Breach — Windows XP defense game (React 19)](#xp-pocalypse-breach)
3. [Architect AI — desktop landing-page generator (Tauri + Rust + Svelte + Python)](#architect-ai)
4. [Automatron 40k — Google Ads automation suite (C# / WPF + Playwright)](#automatron-40k)
5. [BotYara — original casino platform (Python / FastAPI)](#botyara)
6. [Smaller projects](#smaller-projects)

---

## tmakaz

**Telegram Mini App casino, written from scratch in Go and React.** Production-deployed
on a 2 GB VPS behind Caddy (auto-HTTPS via Let's Encrypt). Replaces the older
Python `botyara` platform, sharing the same game math but with a stricter
backend and a properly typed frontend.

**Stack**

| Layer | Tech |
| --- | --- |
| Backend | Go 1.23 · Gin · pgx (Postgres 16) · go-redis · Gorilla WebSocket · golang-jwt |
| Frontend | React 18 · TypeScript · Vite · TailwindCSS · TanStack Query · Zustand · Framer Motion · PixiJS |
| Infra | Docker Compose · Caddy 2 (Let's Encrypt) · Postgres 16 · Redis 7 |
| Telegram | Custom raw Bot API HTTP client (no third-party SDK) |

### What's interesting under the hood

- **Provably-fair RNG.** A reusable HMAC-SHA256 engine drives every game.
  Server commits `sha256(server_seed)` before the round and reveals the seed
  after settlement, so any player can replay the round and verify the result.
- **Plinko paths derived from the digest.** Each ball's L/R decisions are read
  from an HMAC stream extended by counter-blocks — replaces the
  non-deterministic `random()` of the original Python and makes every drop
  bit-for-bit verifiable.
- **Crash with database-backed round state.** The original kept active rounds
  in a Python dict, which broke under multiple workers. tmakaz stores active
  rounds in `crash_rounds` with a partial unique index on `(user_id) WHERE
  status='active'` — one active round per player enforced by Postgres,
  cashout uses `SELECT … FOR UPDATE` so two concurrent calls can't both win.
- **Optimistic balance updates.** Debits go through
  `UPDATE … WHERE balance >= amount`, so concurrent bets can't take a wallet
  negative; insufficient funds surface as `ErrInsufficientFunds` with no extra
  round-trip.
- **JWT + Redis sessions.** Access (15 min) / refresh (14 d) pair, with the
  session id stored in Redis so individual logouts and admin force-revokes
  are instant. Telegram `initData` is verified with HMAC-SHA256 against the
  bot token.
- **Telegram Stars (XTR) payments.** Backend creates an invoice link via
  `createInvoiceLink`, frontend opens it through `Telegram.WebApp.openInvoice`.
  The bot's `successful_payment` handler parses the payload, runs an atomic
  `users.Deposit()` (credits balance, bumps wager-requirement by 3×,
  pays a 5 % referral bonus to the referrer if any), and pushes a balance
  update over WebSocket so the UI refreshes without a poll.
- **Custom Bot API client.** `internal/tgbot` is ~250 lines of plain
  `net/http` — `getUpdates` long polling, `sendMessage`, `createInvoiceLink`,
  `answerPreCheckoutQuery`. The bot runs as a goroutine inside the api
  binary, sharing the DB pool and the WebSocket hub instead of going over
  HTTP.
- **PixiJS games inside React.** The board / curve / sprite rendering lives
  in plain Pixi `Application` instances mounted with `useEffect`, while
  inputs, mutations, and state stay in React land. Plinko animates the ball
  along the path returned by the backend; Crash animates `e^(0.15 · t)`
  client-side from a server-issued `started_at` and only goes back to the
  server for the cashout decision.
- **Single-binary deployment.** `docker compose -f base -f prod up -d` brings
  up postgres / redis / api / web (nginx with Vite bundle) / Caddy. Caddy
  fronts everything on 80 / 443; nothing else is exposed publicly.
  Daily `pg_dump` to a 14-day rolling archive runs from cron.

**Repo**

[kystore42/tmakaz](https://github.com/kystore42/tmakaz) (private)

---

## XP-Pocalypse: Breach

**Browser tower-defense game styled as the Windows XP desktop.** No backend,
no accounts — pure single-player nostalgia in TypeScript and React.

**Stack**

| Layer | Tech |
| --- | --- |
| Framework | React 19 · TypeScript 5.2 · Vite 6 |
| Styling | TailwindCSS 3.4, hand-built pixel-perfect XP chrome |
| Audio | Web Audio API — every sound generated procedurally, no audio files |
| Effects | WebGL post-processing shader (scanlines, vignette, curvature) |
| Persistence | localStorage save/load + JSON export/import |

### What's in the game

- **10 waves** with escalating breach rates, each with name, duration, and a
  visual threat icon.
- **Adaptive AI hacker** — three-phase loop (RECON → ATTACK → HIDE) that
  spawns phishing emails, crypto miners, ICQ spam, and reacts to your
  defenses.
- **Six XP-style apps** running in draggable windows:
  Terminal (`scan`, `patch`, `taskkill`, `netstat`, `ipconfig`),
  My Network Places, Outlook Express,
  Task Manager, Recycle Bin, Windows Update.
- **Four mini-games** triggered by events:
  Firewall Tetris, BSOD Reversal, Disk Defrag, System Cooler.
- **CRT shader** — actual WebGL pass for scanlines and curvature.
- **Animated Clippy helper** with six expressions, context-aware tips, and
  bilingual (EN / UK) jokes.
- **New Game+** — beat the game to unlock a tougher run with +15 % breach
  scaling per cycle.
- **i18n** — full English and Ukrainian.

**Repo**

[kystore42/xp-pocalypse-breach](https://github.com/kystore42/xp-pocalypse-breach) (public)

---

## Architect AI

**Desktop app that batch-generates landing pages from a URL, brief, or list of
domains.** Multi-language stack: a Tauri 2 / Svelte 5 shell drives a
TypeScript engine for templating and a Python sidecar for AI calls.

**Stack**

| Layer | Tech |
| --- | --- |
| UI | Svelte 5 + SvelteKit |
| Shell | Tauri 2 (Rust) |
| Engine sidecar | Node.js + TypeScript — template rendering, visual mutation, CSS class obfuscation, image → WebP, ZIP packaging |
| AI sidecar | Python (`httpx`) — LLM calls, vision analysis, cost tracking |
| DB | SQLite via `rusqlite` |

### Pipeline

1. **Parse input** — scrape a URL, or read a `task.md` folder, or accept a
   list of domains (one per line).
2. **Rewrite content** — send to an LLM with token-efficient batching and
   caching to produce N unique variants.
3. **Apply visual mutations** — each variant gets a unique colour palette,
   font pair, layout, and spacing chosen from a pool of ~30 presets.
4. **Render HTML** — pick one of seven template layouts (`hero`, `split`,
   `cards`, `corporate`, `minimal`, `saas-dark`, `agency`); each ships with
   secondary pages (`contact`, `404`, `privacy`, `terms`).
5. **Post-process** — CSS class obfuscation, image → WebP, ZIP packaging.
6. **Preview & edit** — live iframe, inline rename, regenerate single site,
   HTML editor, quick colour swap.

### Notable bits

- **Cost tracking across providers.** Every paid AI call is logged in USD,
  with a running total visible in the UI.
- **Domain-driven batching.** Pasting `example.com` produces an
  `example.com/` folder with the domain as canonical URL, `robots.txt`, and
  `sitemap.xml`; the site name is derived from the domain label.
- **Geo-localisation.** Set a country (full name or ISO code) and 40+
  built-in real-address tables generate a believable footer location.
- **Content density variable.** A single `secPad` CSS variable lets you
  switch the entire output between `compact` / `normal` / `spacious`
  without touching templates.
- **Output format toggle.** HTML or PHP — switching converts every
  `.html` → `.php` and rewrites internal links.

**Repo**

[kystore42/architect-ai](https://github.com/kystore42/architect-ai) (private)

---

## Automatron 40k

**Mass Google Ads automation through Octo Browser** — record actions on one
profile, replay the same template on dozens of antidetect profiles in
parallel.

**Stack**

| Layer | Tech |
| --- | --- |
| UI | C# / WPF · .NET 8 (Windows 10 1809+) |
| Browser automation | Microsoft Playwright 1.59 (Chromium via CDP) |
| Antidetect | Octo Browser local API on `:58888` |
| Telegram bot | Telegram.Bot 22.6 + SQLite + QRCoder |
| Licensing | RSA-2048 + AES-CBC + SHA-256(MachineGuid + ProcessorId) |
| Tests | xUnit |

### What it does

- **Record actions** in a Chromium tab via CDP — clicks, input, navigation,
  selects, file uploads. Each step keeps a robust selector strategy
  (xpath / role / text fallback).
- **Replay** any recorded template on any profile with adjustable speed
  (0.5×–3×) and human-like timing jitter.
- **Batch** — run the same template across up to **10 profiles in parallel**.
- **Templates** with grouping, a step library, drag-and-drop ordering, and
  duplication.
- **Dry-run** mode validates every selector against a fresh profile without
  clicking, highlighting steps likely to break.
- **Per-profile documents** — one template, different files per account
  (e.g. each profile uploads its own creatives).
- **Creative strategies** — nine media presets that auto-pick images by
  aspect ratio (`2sq_2hz`, `3sq_1hz`, `random_4`, etc).
- **Google Sheets** — variables in templates pull values per profile from
  a spreadsheet, keyed by profile name.
- **Licensing pipeline.** Licenses are RSA-signed JSON bound to the
  user's machine ID. A separate Telegram bot issues licenses, generates QR
  codes, and stores activations in SQLite.

**Repo**

[kystore42/GADS-main](https://github.com/kystore42/GADS-main) (private) ·
its earlier C# / .NET 9 prototype lives at
[kystore42/GoogleAdsAutomation](https://github.com/kystore42/GoogleAdsAutomation) (private)

---

## BotYara

**The original Telegram Mini App casino in Python**, six full games and an
admin panel. `tmakaz` is the spiritual successor written in Go, but
BotYara was where I built the actual game math.

**Stack**

| Layer | Tech |
| --- | --- |
| Backend | Python 3.11 · FastAPI · SQLAlchemy · SQLite |
| Bot | aiogram 3 |
| Frontend | Vanilla JS + PixiJS 7 (slot rendering) |
| Provably fair | HMAC-SHA256 commit-reveal across all games |

### Games (each with its own engine)

| Game | Mechanic |
| --- | --- |
| **Dogs Slots** | 5 reels × 3 rows, 25 paylines, free spins, sticky wilds |
| **Le Bandit** | 6×6 cluster slot — BFS clusters of 5+, cascades, golden squares, rainbow conversion to coin tiers |
| **Crash** | Exponential multiplier, cash-out before crash, 1 % house edge formula |
| **Mines** | 5×5 grid, 3–15 mines, reveal-or-cashout |
| **Plinko** | 8 / 12 / 16 row peg boards |
| **Thimbles** | Three-shell guess game |

### Notable engineering

- **Cluster cascade engine.** A BFS pass finds 5+ connected same-symbol
  clusters (wilds substitute for any payable symbol). Winning cells become
  Golden Squares; symbols above fall down, new ones drop in from the top
  using configurable `fill_weights`. Up to 20 cascades per spin. The
  rainbow trigger is gated to ~5 % per spin via dedicated digest bytes —
  on trigger every Golden Square rolls a coin tier (bronze / silver / gold)
  and converts to a payout.
- **Per-engine symbol distribution.** Reels are tuned to land at a target
  RTP (~94 % for Dogs); the configs are in plain Python and easy to
  rebalance without touching the engine.
- **Provably-fair verification endpoint** — the player can submit a past
  spin's seed material and re-derive the result locally.
- **Admin panel** — stats, balance adjustments, bans, VIP toggling, RTP
  configuration, promo codes, withdrawal moderation.
- **Telegram Stars deposit flow** with referral bonuses.

**Repo**

[kystore42/botyara](https://github.com/kystore42/botyara) (private)

---

## Smaller projects

- **[GoogleAdsAutomation](https://github.com/kystore42/GoogleAdsAutomation)** — earlier C# / .NET 9 prototype of the Google Ads automation idea before it became Automatron 40k.
- **[serverMonitor](https://github.com/kystore42/serverMonitor)** — a small Python observer for VPS health.
- **[wsd-service](https://github.com/kystore42/wsd-service)** — a static landing site with a booking form, reviews gallery, and English/Russian/Ukrainian translations.
