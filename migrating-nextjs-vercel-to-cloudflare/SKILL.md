---
name: migrating-nextjs-vercel-to-cloudflare
description: Use when migrating a Next.js app from Vercel to Cloudflare Workers with @opennextjs/cloudflare, or when a Worker-hosted Next.js app misbehaves in ways it didn't on Vercel — preview URLs never appear, builds end "terminated"/"Killed"/exit 137, a theme flash (FOUC) appears, missing assets return 200 instead of 404, "__name is not defined", cache headers wrong on /_next/static, deploy fails 7403 after green previews, or planning cutover/rollback DNS.
---

# Migrating Next.js from Vercel to Cloudflare Workers

## Overview

Distilled from two production migrations (Next.js 15, `@opennextjs/cloudflare`
1.x). Two ideas carry everything else:

1. **Stage the migration so every step is reversible**, and design the
   rollback before touching DNS.
2. **Verify by reading served bytes and comparing against Vercel on the same
   commit** — never by status codes. Most "Cloudflare broke it" reports are
   either mechanical platform differences (fixable) or pre-existing bugs
   Vercel masked (out of scope). Only measurement tells them apart.

`reference.md` in this directory holds the full trap catalog with evidence,
commands, and fixes. This file is the map.

## The staged workflow

| Stage | Do | Gate before next stage |
| --- | --- | --- |
| 0 | Record a Vercel baseline: TTFB medians (11 reqs, drop first), header shapes, route inventory **from the source tree** | Baseline written down, recomputable |
| 1 | Deploy to `workers.dev` only — no routes, no DNS | Full verification pass (below) on workers.dev |
| 2 | Wire CI: adapter build command on **every** trigger, secrets guard, token permissions for *deploy* not just *upload* | A production-path deploy has actually succeeded — previews prove nothing (ref §1) |
| 3 | Add the route in `wrangler.jsonc` **with explicit `workers_dev`/`preview_urls`** (declaring routes flips them off) | Deploy log shows the route created |
| 4 | Flip DNS to proxied. **Route first, DNS second** — reverse order sends traffic to Vercel-as-origin, where zone SSL mode can take you down | Serving from Worker: `server: cloudflare`, no `x-vercel-id` |
| 5 | Soak. **Keep the old DNS record content** — grey-clouding it is your one-click rollback. Know the fallback goes stale from day one | Real traffic across the app's full cycle |
| 6 | Retire Vercel: replace records with `AAAA 100::` proxied (**replace, never delete** — and the dashboard can't change a record's type atomically; the API can). Then disconnect Git, then remove domains, then TXT records | — |

**Rollback is a DNS act, not a route act:** `wrangler deploy` reconciles
routes from config, so a hand-deleted route resurrects on the next merge.

## Verification discipline (the part that doesn't expire)

1. **HTTP 200 is not evidence.** Fetch the served JS chunks and grep them — a
   fully dead app (quoted env values compiled into the bundle) served 200s for
   hours. Ref §1 has the one-liner and the CI guard.
2. **Before calling anything a regression, measure Vercel on the same
   commit** (`curl --resolve host:443:<old-ip>` while the origin lives).
3. **Merging is not deploying.** Read the workflow run's conclusion; confirm
   the live version ID changed. Two merged PRs silently never shipped.
4. **Benchmarks minutes after a deploy measure cache warming**, not the
   system. Bimodal samples (~0.2s / ~1.5s) are the hit/miss signature. Compare
   warm medians using the Stage-0 methodology.
5. **A status code is not health when every path returns one.** Soft-404
   catch-alls make phantom routes look alive. Enumerate routes from source.
6. **Check runtime-rendered pages separately from static ones**, and check
   the custom domain separately from workers.dev (`x-robots-tag: noindex`
   lives there). Static HTML and preview hosts both lie by omission.

## Trap quick reference

Symptoms → cause, fix and evidence in `reference.md`:

| Symptom | It is | Ref |
| --- | --- | --- |
| Preview URLs never generated, upload succeeds | Worker **implements** a Durable Object class (a mere *binding* is fine) — documented limitation, not a bug. Scaffold's ISR queue DO triggers it; replace with `queueCache(memoryQueue)`, **not** `queue:"direct"` (which warns, inside a *passing* log) | §2 |
| `".open-next/worker.js" was not found` | `next build` ran instead of the adapter build — on Workers Builds, **each trigger keeps its own build command** | §1 |
| Build `terminated` (Workers Builds) | Hard 20-min platform kill; removals "helping" is a mirage | §1 |
| Build `Killed` / exit 137 / cancelled mid-webpack (Actions) | OOM. Cap the heap **at the measured need** — a lower cap converts crash into GC-thrash hang | §1 |
| Site 200s, every API/RPC call dead | Quoted `NEXT_PUBLIC_*` values compiled verbatim into the bundle | §1 |
| Deploy 7403 after N green previews | `versions upload` and `deploy` use different permission surfaces; deploy populates R2+D1 first | §1 |
| Theme flash / FOUC that Vercel never showed | Chunked vs buffered HTML delivery; pre-paint scripts must live in `<head>` | §3 |
| `/_next/static` cache headers wrong; header rules firing on misses only | `headers()` runs in the Worker; asset hits never reach it. Use `public/_headers` | §3 |
| Missing chunk → 200 + HTML (Vercel: 404) | Asset miss falls through to catch-all. Fix in middleware **gated on the Workers runtime** — ungated it 404s the whole bundle in `next dev`. `not_found_handling` cannot do this (global, would kill dynamic routes) | §3 |
| `ReferenceError: __name is not defined` | esbuild `keepNames` wrapper serialized into inline scripts; runtime-rendered pages only, **spreads with ISR**; shim `window.__name` in `<head>` | §3 |
| SSRF guard rejects legitimate CDN hosts | `node:dns` over DoH returns CNAME chain *names* into your IP checks | §3 |
| Rate limit trivially bypassed | `x-forwarded-for` is caller-writable on Workers; key on `cf-connecting-ip` | §3 |
| Cache purge does nothing | Edge cache is off for HTML (no `cf-cache-status`) — nothing to purge. Before forcing it on, read the Vary-correctness checklist | §3 |
| Slow first paints only right after deploys | Regional cache cold per colo; also isolates cold while seeded cache warm | §2, §5 |

## Common mistakes

- Diagnosing platform silence as a platform bug — search the docs for the
  feature's *limitations* first (preview URLs + DOs cost a support-ticket
  detour).
- Trusting a passing build's log to be uninteresting — two of the worst traps
  printed their warning inside green builds.
- Tuning CI limits (heap, timeouts) by reasoning instead of by a measured
  failure — one reasoned "improvement" turned a fast crash into a 21-minute
  hang.
- Copying `compatibility_date = today` from the quickstart — it must not be
  ahead of the installed workerd.
- Letting lint/tooling discover `.open-next/` (7-minute lints, `ENOENT`
  crashes) — add it and `.wrangler` to ignore lists on day one.
