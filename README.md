# migrating-nextjs-vercel-to-cloudflare

An [Agent Skill](https://agentskills.io) for migrating Next.js apps from
Vercel to Cloudflare Workers with
[`@opennextjs/cloudflare`](https://opennext.js.org/cloudflare) — and for
debugging Worker-hosted Next.js apps that behave differently than they did on
Vercel.

Distilled from two real production migrations by
[Fibrous Finance](https://fibrous.finance) — a marketing site and a live DEX
interface — in August 2026. Every trap in the catalog was hit for real, and
most cost at least one wrong diagnosis before the right one. The wrong
diagnoses are documented too; they are half the value.

## What's inside

```
migrating-nextjs-vercel-to-cloudflare/
  SKILL.md        The map: staged workflow, verification discipline,
                  symptom → trap quick reference
  reference.md    The catalog: every trap with symptom, cause, fix,
                  and the field evidence behind it
```

Highlights:

- **A staged, reversible migration path** — workers.dev first, DNS last,
  rollback designed before cutover, and why route deletion is *not* rollback.
- **The pipeline traps:** the build command every trigger silently keeps its
  own copy of, the 20-minute Workers Builds kill, OOM exits misread as
  cancellations, quoted secrets shipping a dead app behind an HTTP 200, and
  why green preview builds prove nothing about the deploy path.
- **The platform-difference catalog:** preview URLs withheld by Durable
  Objects, chunked-vs-buffered HTML (the theme-flash class of bugs),
  `headers()` never reaching static assets, `__name is not defined`,
  DoH-backed `node:dns`, caller-writable `x-forwarded-for`, and more.
- **Verification discipline** — the six rules that found (and in some cases
  caused) everything above. This part doesn't expire with library versions.

## Install

The easy way — the [skills CLI](https://www.skills.sh) works with Claude Code,
Codex, Cursor, Copilot and more, straight from this repo:

```bash
npx skills add ahmetenesdur/nextjs-vercel-to-cloudflare-skill
```

Or manually, for Claude Code:

```bash
git clone https://github.com/ahmetenesdur/nextjs-vercel-to-cloudflare-skill
cp -r nextjs-vercel-to-cloudflare-skill/migrating-nextjs-vercel-to-cloudflare ~/.claude/skills/
```

Other runtimes that support [Agent Skills](https://agentskills.io) (Codex,
Copilot CLI, Gemini CLI) also read `~/.agents/skills/`.

Or just read `SKILL.md` and `reference.md` yourself — they are written for
humans as much as for agents.

## Provenance and honesty

- Built against **Next.js 15** and **`@opennextjs/cloudflare` 1.x** (August
  2026). Version-specific details will drift; symptoms and the diagnostic
  method age far more slowly.
- Each entry records what was *measured*, not what was assumed. Where the
  first diagnosis was wrong, the entry says so — the wrong path is part of
  the trap.
- Tested the way skills should be: baseline agents without the skill got
  these scenarios partially wrong or expensively right; agents with the skill
  were re-tested on the same scenarios before publishing.

## Türkçe özet · Turkish summary

Bu depo, Fibrous Finance'in iki gerçek production migrasyonundan (pazarlama
sitesi + canlı DEX arayüzü) damıtılmış bir Agent Skill içerir: Next.js
uygulamalarını Vercel'den Cloudflare Workers'a taşırken düşülen tuzaklar,
her birinin belirtisi/nedeni/çözümü ve ölçülmüş kanıtlarıyla. Aşamalı ve geri
alınabilir bir geçiş planı, CI tuzakları, platform farkları kataloğu ve
eskimeyen doğrulama disiplini kuralları içerir.

## License

MIT — see [LICENSE](LICENSE).
