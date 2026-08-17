# Vercel → Cloudflare Workers: the trap catalog

Distilled from two production migrations (a marketing site and a live DEX
interface) run on Next.js 15 with `@opennextjs/cloudflare` 1.x in August 2026.
Version-specific details will drift; the symptoms, the diagnostic method, and
the shape of each trap age far more slowly. Every entry below was hit for real,
and most cost at least one wrong diagnosis before the right one.

Format: **Symptom → Cause → Fix**, with the field evidence that separates this
from speculation.

---

## 1. Build pipeline

### The adapter build command, and the trigger that keeps its own copy

**Symptom:** Deploy fails with `The entry-point file at ".open-next/worker.js"
was not found` — possibly only on PR previews while production works.

**Cause:** `pnpm build` is plain `next build`; it produces `.next` and no
Worker. The correct command is `pnpm exec opennextjs-cloudflare build`. On
Workers Builds there is a second layer: **each trigger (production, preview)
keeps its own build command.** The Settings UI shows the production one; the
preview trigger silently keeps the scaffolded default.

**Fix:** Set the adapter build command on *both* triggers. Check with
`GET /accounts/{id}/builds/workers/{script_tag}/triggers` — note it wants the
script **tag**, not the Worker name, and returns an empty list (not an error)
for the name.

**Field note:** this trap was hit twice in the same migration effort — once in
Workers Builds, and again months of context later in a GitHub Actions workflow,
despite being written down. Treat it as a default you must always override, not
a one-time mistake.

### Workers Builds kills builds at 20 minutes

**Symptom:** Builds end with status `terminated`, no error of their own.
Removing random things "helps" — each removal buys minutes and looks like a fix.

**Cause:** Workers Builds enforces a hard 20-minute limit. A cold Next.js
compile of a large app (heavy type surfaces: viem, wagmi, starknet-class
dependency trees) does not fit.

**Fix:** Read the status word before diagnosing: `terminated` means the
platform killed it, not that your change hung. If the build cannot be made to
fit (in the field, three separate "fixes" each bought minutes and none was the
cause), move the build to GitHub Actions and deploy with `wrangler-action`. A
private-repo runner has no comparable time limit.

### GitHub Actions: the OOM killer leaves a one-word note

**Symptom:** Build dies partway through webpack. Log shows `Killed` and
`ELIFECYCLE Command failed with exit code 137` — or, worse, just "The operation
was canceled." Re-running sometimes works, which reads as flakiness.

**Cause:** Exit 137 is SIGKILL from the kernel's OOM killer. The default
runner is small (measured: 2 CPUs, 7.8 GiB total, ~6.8 GiB free) and a large
Next build runs close to it. The failure is intermittent because memory use is.

**Fix and anti-fix, both measured:**

| Heap cap | Result |
| --- | --- |
| none | killed by OOM ~4 minutes in |
| `--max-old-space-size=6144` | consecutive successful builds |
| `--max-old-space-size=5120` | no kill — and no progress: 21 minutes of GC thrash, then cancelled |

A cap *below* what the compile needs converts a fast crash into a slow hang.
Do not tune this number by reasoning about headroom; tune it against failures
you have seen. And make the next failure legible — print resources before the
build and again when it exits:

```yaml
- name: Runner resources
  run: |
    echo "cpus: $(nproc)"
    free -h || true
    df -h / || true

- name: Build
  env:
    NODE_OPTIONS: --max-old-space-size=6144
  run: |
    trap 'echo "=== build exited, resources ==="; free -h || true; df -h / || true' EXIT
    pnpm exec opennextjs-cloudflare build
```

Runners can also arrive with the disk already ~90% full; without the `df`
lines, memory is the only resource anyone can blame.

### The build cache that never saved

**Symptom:** The job goes red in the *POST* step after everything succeeded —
and every build is cold, because no cache was ever written.

**Cause:** `hashFiles('**/*.ts', ...)` walks the entire workspace including
`node_modules` and `.next`; GitHub kills it at 120 seconds, and the failure
surfaces after the deploy already succeeded.

**Fix:** Key on the commit and let `restore-keys` supply reuse:

```yaml
- uses: actions/cache@v4
  with:
    path: .next/cache
    key: next-${{ hashFiles('pnpm-lock.yaml') }}-${{ github.sha }}
    restore-keys: |
      next-${{ hashFiles('pnpm-lock.yaml') }}-
      next-
```

The sha key never exact-matches; that is intended — the entry stays fresh and
the fallback chain provides the warmth. Measured: 11-minute cold builds became
~7 minutes.

### Quoted secrets ship a dead app behind an HTTP 200

**Symptom:** Build passes, deploy succeeds, the site returns 200 and renders —
and every API call, wallet connection, RPC request and analytics event is dead.

**Cause:** A secret imported from a quoted `.env` (e.g. with `cut -d= -f2-`)
keeps its quotes, and Next compiles `NEXT_PUBLIC_*` values verbatim into the
client bundle: the shipped code calls `http('"https://rpc.example.com"')`.
Nothing fails at build or deploy time. **An HTTP 200 is not evidence that a
client-side app works.**

**Fix (two layers):** fetch the served chunks and grep them — this is the only
check that would have caught it:

```bash
curl -s https://app.example.com/ | grep -oE '/_next/static/chunks/[^"]+\.js' \
  | while read -r c; do curl -s "https://app.example.com$c"; done > all.js
grep -c '\\"https://' all.js   # any hit = a quoted value shipped
```

And fail the build before it ships:

```yaml
- name: Reject quoted public variables
  run: |
    bad=0
    for name in $(env | grep -oE '^NEXT_PUBLIC_[A-Z0-9_]+' || true); do
      value="${!name}"
      case "$value" in
        \"*|\'*|*\"|*\') echo "::error::$name is wrapped in quotes."; bad=1 ;;
      esac
    done
    test "$bad" -eq 0
```

### Preview and deploy exercise different token permissions

**Symptom:** Many green preview builds, then the first production deploy fails
with `[code: 7403] not authorized` — in the field, on a D1 query during
"Creating D1 table if necessary", right after R2 population succeeded.

**Cause:** previews run `wrangler versions upload`, which uploads code and
touches nothing else. Production runs `wrangler deploy`, which detects an
OpenNext project, delegates to `opennextjs-cloudflare deploy`, and populates
the R2 incremental cache and D1 tag cache first. The two paths use different
permission surfaces, so green previews prove nothing about the deploy.

**Fix:** the API token needs (Account scope): Workers Scripts Edit, Workers R2
Storage Edit, **D1 Edit**, and (Zone scope) Workers Routes Edit. Editing an
existing token's permissions does not change its value — the CI secret does not
need re-adding.

### Smaller pipeline traps, one line each

- **`compatibility_date` cannot be ahead of the installed workerd.** "Set it to
  today's date" — Cloudflare's own quickstart advice — fails whenever the
  toolchain lags by a day. Pin to what your workerd supports; bump alongside
  wrangler upgrades.
- **Adapter subpath imports need `/index` for directories:**
  `@opennextjs/cloudflare/overrides/cache-purge/index`, not
  `…/cache-purge`. `tsc --noEmit` catches it before a build does.
- **The adapter shells out to your package manager** — `pnpm` must be on
  `PATH`; corepack-only setups break local builds.
- **Add `.open-next` and `.wrangler` to lint ignores.** Lint configs enumerate
  what to skip, so a new build-output directory is adopted by default.
  Measured: `pnpm lint` went from seconds to 7+ minutes and crashed with
  `ENOENT` during concurrent rebuilds.
- **pnpm's "ignored build scripts" warning for esbuild/workerd is a false
  alarm** — real binaries arrive via platform-specific optional dependencies.
  Verify with `workerd --version` rather than approving scripts.
- **Connecting a repo to Workers Builds builds nothing retroactively** — the
  list stays empty until the next push. And the GitHub App's repository access
  is granted per-repo, separately from connecting.

---

## 2. Adapter configuration

### Durable Objects silently cost you preview URLs

**Symptom:** `preview_urls: true`, `workers_dev: true`, versions upload
successfully — and no preview URL is ever generated. Everything else works.

**Cause:** a documented limitation, not a bug: **preview URLs are withheld
from any Worker that *implements* a Durable Object class.** A *binding* to
storage (D1, KV, R2) does not trigger it. The default OpenNext scaffold uses a
DO for the ISR revalidation queue, so you inherit this without choosing it.

**Fix:** if PR preview URLs matter, remove the DO classes. For the queue,
`queueCache(memoryQueue, { regionalCacheTtlSec: 5 })` works; `queue: "direct"`
does **not** — the adapter prints "not recommended for use in production"
*inside a passing build log*, which is easy to never see. Read the logs of
passing builds once, not only failing ones.

**Field note:** the first diagnosis was "platform bug, open a support ticket."
It survived until someone read the limitation in the docs. When a platform
withholds something silently, search the docs for the feature's limitations
before filing bugs.

### Declaring `routes` flips other defaults off

Adding a `routes` block to `wrangler.jsonc` flips `workers_dev` and
`preview_urls` defaults to `false` — taking down your preview URLs and
workers.dev in the same edit that adds production traffic. Declare all three
explicitly:

```jsonc
"workers_dev": true,
"preview_urls": true,
"routes": [{ "pattern": "app.example.com/*", "zone_name": "example.com" }]
```

### `wrangler deploy` reconciles triggers — route deletion is not rollback

A route deleted by hand during an incident is silently re-created by the next
merge, because deploy reconciles triggers against `wrangler.jsonc`. Design
rollback at the DNS layer instead (see Cutover below).

### The rest, briefly

- **Do not set `bypassTagCacheOnCacheHit` if the app calls `revalidateTag`** —
  it trades away exactly the correctness that feature needs.
- **`ratelimit` binding `namespace_id` is unique per *account*, not per
  Worker.** Another Worker's IDs collide with yours; enumerate before picking.
- **The ISR cache is seeded at deploy time** ("Successfully populated cache
  with N entries") — a fresh deploy does not start cold, which also skews
  naive post-deploy benchmarks (cache warm, isolates cold).
- **Adapter migrations are safe to re-send** — the ledger is reconciled, not
  replayed; re-applying a DO deletion migration is a no-op.

---

## 3. Platform behavior differences

These are the bugs that make people say "Cloudflare broke my app." Some are
real regressions with mechanical causes; several were pre-existing bugs the old
platform happened to mask. **The only way to tell them apart is to measure the
same commit on both platforms** — while the old origin is still reachable,
`curl --resolve app.example.com:443:<old-ip>` compares them directly.

### Chunked delivery unmasks paint-order assumptions (the theme-flash class)

**Symptom:** first paint flashes light theme, then snaps to dark. "Never
happened on Vercel."

**Cause:** Vercel buffered the HTML response (`content-length` present);
Workers streams it chunked. `next-themes` renders its pre-paint script where
the provider mounts — inside `<body>`, ~7% into the document — which is early
enough only if the browser holds the whole response before painting. The app
depended on a delivery shape, not on ordering; one host happened to provide it.

**Fix:** a blocking theme script in `<head>`, kept in sync with the provider's
storageKey/attribute/defaults. General form: anything that must run before
first paint belongs in `<head>`, not "early in body".

### `headers()` in next.config cannot reach static assets

**Symptom (two-sided):** `/_next/static/*` serves `max-age=0, must-revalidate`
(Vercel served `immutable`) — every chunk revalidates on every load. And a
next.config header rule scoped to e.g. `/img/*.svg` fires only on *misses*,
stamping year-long `immutable` onto a 134KB HTML error shell.

**Cause:** asset hits are answered by Cloudflare's asset server *before the
Worker is invoked*; `headers()` runs inside the Worker. Hits never see your
rules; only misses do — the exact inversion of what you want.

**Fix:** a `public/_headers` file (copied into `.open-next/assets/`):

```
/_next/static/*
  Cache-Control: public, max-age=31536000, immutable
```

Delete any next.config header rule for asset paths — it can only ever mark
misses. Leave mutable-name files (favicons) out of the immutable stanza.

### Missing static assets fall through to your app as 200 HTML

**Symptom:** a request for a deleted chunk (a client on the previous page,
right after a deploy) receives 200 + the app shell instead of 404. The browser
executes HTML as JavaScript and dies with a nonsense syntax error. Vercel
returned 404 on the same commit.

**Cause:** an asset miss falls through to the Worker, where a catch-all route
(e.g. `app/[locale]/[...slug]`) happily answers it. Next recovers from a chunk
that 404s; it cannot recover from one that arrives as a page.

**Fix — and the gate is load-bearing:** in middleware, a request under
`/_next/static/` that reaches the Worker at all *is* the miss — on Workers.
Under `next dev` and `next start` the Next server serves those files itself,
so the same rule 404s the **entire bundle** locally. Gate on the runtime, not
NODE_ENV (`next start` is also "production"):

```ts
const isCloudflareWorkers = globalThis.navigator?.userAgent === "Cloudflare-Workers";

if (isCloudflareWorkers && pathname.startsWith("/_next/static/")) {
  return new NextResponse(null, { status: 404 });
}
```

Do **not** reach for `assets.not_found_handling` for this: it is a global
setting with no path scoping, and `"404-page"` answers every request that
misses an asset — every dynamic route included — from `404.html`. On a Next
app that is the whole site.

**The general lesson:** a premise true in one runtime and false in another
fails silently in whichever one you did not test. Test the Workers build *and*
`next dev` before shipping middleware that encodes platform behavior.

### `__name is not defined` — esbuild's helper leaks into serialized scripts

**Symptom:** `ReferenceError: __name is not defined` on some pages; anything
after that inline script is dead. Static pages look clean, which is the trap.

**Cause:** the adapter bundles the server with esbuild `keepNames`, wrapping
functions as `__name(fn, "fn")`. Libraries that inline scripts via
`fn.toString()` (next-themes among them) serialize the wrapper into HTML where
`__name` does not exist. Only runtime-rendered pages are affected — build-time
prerendered HTML never went through the bundle — **and the fault spreads as
ISR entries revalidate**, so it gets worse over time.

**Diagnosis:** `curl -s <page> | grep -c '__name('` per route class. Compare
static vs dynamic, and against the old platform (0 everywhere on Vercel).

**Fix:** a faithful shim, first thing in `<head>`:

```html
<script>window.__name||(window.__name=function(t,v){try{Object.defineProperty(t,"name",{value:v,configurable:true})}catch(e){}return t});</script>
```

Re-check after adapter upgrades; remove when the leak is fixed upstream.

### `node:dns` resolves over DoH — and answers differently

Under `nodejs_compat`, `node:dns` queries 1.1.1.1 over DNS-over-HTTPS instead
of `getaddrinfo`. Two consequences seen in the field:

- `resolve4`/`resolve6` return **the whole CNAME chain**, names included. An
  SSRF guard that feeds those answers to an IP check fail-closes on every
  CNAME-fronted host (measured: 9 of 9 CDN-hosted origins refused).
- Fixing that by following names naively opens IPv6 bypasses. Default-deny is
  the sound shape: `2000::/3` is the only globally routable IPv6 range; unwrap
  the IPv4-mapping blocks (`::ffff:0:0/96`, `64:ff9b::/96`, `2002::/16`) and
  judge them as IPv4; refuse everything else.

### `x-forwarded-for` is caller-writable

On Workers, clients can write `x-forwarded-for`. Any rate limiter or audit key
that reads it first is a live bypass — the caller rotates their own key. Use
`cf-connecting-ip` only.

### Edge cache is off for your HTML, and cache purge is a no-op without it

`s-maxage` on your responses does not put them in Cloudflare's edge cache —
check for the `cf-cache-status` header; its *absence* means the edge never
stored the response. Consequently the adapter's `purgeCache` with unset
`CACHE_PURGE_ZONE_ID`/`CACHE_PURGE_API_TOKEN` is "a mechanism not in use,"
not "missing configuration."

Before forcing edge caching on with a Cache Rule, measure three things — each
is a silent corruption, not an outage:

1. **Does any response vary by user?** A locale redirect that reads
   `Accept-Language` or a cookie while `Vary` says only `accept-encoding`
   serves the first visitor's language to everyone.
2. **Does every response set a cookie?** Cloudflare declines to cache
   `Set-Cookie` responses by default — that refusal may be the only thing
   protecting you. Forcing it pins one visitor's cookie onto the next.
3. **Does Next serve two bodies at one URL?** `vary: rsc,
   next-router-state-tree, …` — the edge does not vary on those; an RSC
   payload handed to a browser as HTML breaks client-side navigation.

The OpenNext regional cache (R2 + `withRegionalCache`) already delivers most
of the win without any of those risks.

### Verification-time lookalikes, one line each

- **`x-robots-tag: noindex` is served on `*.workers.dev`** — correct there,
  catastrophic if it appears on the custom domain. Check on the real hostname;
  the workers.dev response cannot tell you.
- **Web Analytics auto-injection is hostname-bound** — a staging hostname
  collects nothing, silently. Use the JS-snippet install, and verify the `rum`
  request fires, not just that the tag exists.
- **Image transformations:** `/cdn-cgi/` resolves only on proxied hostnames
  (test on an already-proxied host before cutover), and remote sources 403
  with `cf-not-resized` until allowlisted under Transformations → Sources.
- **Cloudflare's AVIF is larger than Vercel's at equal settings** (measured
  ~33% at w=750 q=75) — same format, different encoder tuning. The lever is
  the `quality` parameter, not the format.
- **`wrangler versions upload` rejects branch names with slashes** as preview
  aliases — Cloudflare's own CI did `feat/x` → `feat-x` silently; in your own
  pipeline, `tr '/' '-'` first.

---

## 4. Cutover and rollback

### The order is route first, DNS second

Create the Worker route while DNS still points at the old origin (grey-cloud:
no user impact), verify the route exists in the deploy output, **then** flip
the DNS record to proxied. Proxying first sends traffic through Cloudflare to
the old platform as an origin — the one scenario where the zone's SSL mode
(`full` vs `flexible`) can take you down. Read the SSL mode; do not reason
about it.

### Keep the old record's content through the soak

With the record proxied, the Worker route answers before the origin is ever
contacted — the record's content is unused. Leaving it pointing at the old
platform makes rollback one click: grey-cloud the record and traffic returns
to the old origin in minutes, no deploy involved.

Two caveats, both measured:

- **The old platform decays.** If it stopped building at the migration,
  rollback serves an app that is N commits stale — with every post-migration
  fix missing. A stale fallback can be worse than none, because someone will
  reach for it during an incident. Retire it deliberately, not by neglect.
- **Route deletion is not rollback** (see reconciliation above).

### Retirement: replace, never delete

A Worker route needs its hostname to resolve through Cloudflare. Deleting the
DNS records leaves nothing to resolve — the site goes down. Replace content
with Cloudflare's Worker-placeholder instead: `AAAA 100::`, proxied (`100::`
is the IPv6 discard prefix — if the route ever disappears, the failure is loud
instead of silently serving the stale old origin).

Sequencing per record type:

- **CNAME → AAAA:** one atomic `PUT` changing type and content together via
  the API. **The dashboard cannot change a record's type in place** — it
  deletes and recreates, leaving a window where the hostname does not resolve
  (observed: the record ID changed).
- **A → AAAA:** `A` and `AAAA` coexist; add the placeholder first, verify,
  then delete the old `A`. No gap at any point.

Only after the app is stable: disconnect the old platform's Git integration
(it fails every PR with noise), remove its domains, delete its DNS
verification TXT records — in that order, so it never sees its verification
vanish while still claiming the domain. Do not delete the old project itself;
that only discards deploy history.

---

## 5. Verification discipline

The traps above were found — and several were *caused* — by these failures of
verification. They are the part of this document least likely to expire.

1. **An HTTP 200 is not evidence.** A dead app served a 200 for hours (quoted
   secrets). Fetch the served bytes — chunks, headers, HTML — and read them.
2. **Measure the old platform on the same commit before calling anything a
   regression.** `curl --resolve host:443:<old-ip>` while the origin lives.
   In the field this separated four real regressions from four pre-existing
   bugs the old platform had merely masked.
3. **Merging is not deploying.** Two merged PRs silently never reached
   production (one failed deploy unread, one cancelled). Read the workflow
   run's conclusion after every merge; on Workers, confirm the new version ID.
4. **A benchmark taken minutes after a deploy measures the warming.** Regional
   caches start cold per colo; raw samples go bimodal (~0.2s hits, ~1.5s
   misses). Warm-cache medians on the same methodology as the old platform's
   baseline — recorded *before* cutover — are the only honest comparison.
5. **A status code is not health when every path returns one.** A route that
   never existed sat in "healthy 200" verification tables for days (soft-404
   catch-all). Enumerate real routes from the source tree, not from belief.
6. **Test the runtime that serves it and the runtime developers use.** Two
   platform-conditional behaviors (asset misses, static serving) were each
   true in one and false in the other; each direction of that mistake shipped
   once.
