# Tweetifi ⚡

**Open-source, AI-first social media manager for X, LinkedIn, and Threads.**

Most tools make you do all the work. Tweetifi's AI manages your accounts — generates content, schedules posts, analyzes performance, and keeps you evergreen across platforms. You bring the ideas. The AI handles the rest.

→ Free. Open source (MIT). Bring your own API keys.

## The Core Idea

Traditional scheduling tools are *tools you use*. Tweetifi is an **AI account manager** — drop in ideas, connect your accounts, and the AI:

1. **Generates** platform-optimized content (a single idea → X post + LinkedIn article + Threads thread)
2. **Schedules** at optimal times per platform
3. **Repurposes** — turns winners into content for other platforms
4. **Evergreens** — analyzes performance and auto-reposts refreshed versions of your best content
5. **Fills gaps** — detects empty slots in your calendar and fills them proactively

## Quick Start

```bash
bun install
bun dev
```

Open [http://localhost:3000](http://localhost:3000).

Configure your API keys (OpenAI/Anthropic for AI, platform OAuth apps for publishing) in Settings.

## Features

| Feature | Status |
|---------|--------|
| AI Content Generation | 🚧 Planned |
| Cross-Platform Repurposing | 🚧 Planned |
| Evergreen Scheduling Engine | 🚧 Planned |
| Performance Analytics | 🚧 Planned |
| X Publishing | 🚧 Planned |
| LinkedIn Publishing | 🚧 Planned |
| Threads Publishing | 🚧 Planned |
| Idea Board | 🚧 Planned |
| Tone Profiles | 🚧 Planned |
| BYO AI Provider (OpenAI/Anthropic) | 🚧 Planned |

## Platforms

✅ **X / Twitter** — Short posts, threads, multimedia
✅ **LinkedIn** — Long-form, carousels, professional tone
✅ **Threads** — Casual, conversational, media-friendly

## Stack

- **Next.js 16** (App Router) + TypeScript
- **Tailwind CSS v4** + shadcn/ui
- **framer-motion** + lucide-react
- **OpenAI / Anthropic** (BYO key)
- **Drizzle ORM** + SQLite / PostgreSQL
- **NextAuth.js** (GitHub OAuth + Platform OAuth)
- **Bun** (package manager)

## Docs

- [`PRD.md`](./PRD.md) — Product requirements & vision
- [`SYSTEM-DESIGN.md`](./SYSTEM-DESIGN.md) — Architecture, schema, API routes
- [`AGENTS.md`](./AGENTS.md) — AI agent instructions

## License

MIT — free as in speech and free as in beer.
