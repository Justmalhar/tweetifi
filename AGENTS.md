# AGENTS.md — AI Agent Instructions for Tweetifi

## Project Identity

**Tweetifi** is an open-source, AI-first social media manager for X, LinkedIn, and Threads. The AI is the primary interface — it generates content, schedules posts, analyzes performance, and keeps accounts evergreen. Users bring their own API keys. MIT licensed.

## Project Structure

```
tweetifi/
├── src/
│   ├── app/                  # Next.js App Router
│   │   ├── api/              # Route handlers (publishing, generation, analytics)
│   │   ├── (dashboard)/      # Authenticated app pages
│   │   ├── (landing)/        # Marketing pages
│   │   └── page.tsx          # Landing page
│   ├── components/
│   │   ├── ui/               # shadcn/ui primitives
│   │   ├── layout/           # Shell, sidebar, nav
│   │   ├── composer/         # Editor, repurpose UI, thread builder
│   │   ├── scheduler/        # Calendar, queue, evergreen controls
│   │   ├── analytics/        # Charts, metrics, AI score
│   │   └── settings/         # API key management, platform connections
│   ├── lib/
│   │   ├── ai/               # AI clients (OpenAI, Anthropic), prompts, tone profiles
│   │   ├── platforms/        # X, LinkedIn, Threads API adapters
│   │   ├── scheduler/        # Queue, evergreen engine, posting logic
│   │   ├── analytics/        # Metrics collection, performance scoring
│   │   └── db/               # Database client, schema, migrations
│   └── types/                # TypeScript type definitions
├── public/                   # Static assets
├── PRD.md                    # Product requirements
├── SYSTEM-DESIGN.md          # Architecture & design
├── AGENTS.md                 # This file
├── LICENSE                   # MIT
├── CONTRIBUTING.md           # Contributor guide
└── README.md                 # Project overview
```

## Conventions

- **Bun only** — never npm, yarn, or pnpm
- **App Router** — no pages/ directory
- **Modular architecture** — one concern per file. AI logic in `lib/ai/`, platform adapters in `lib/platforms/`, scheduler in `lib/scheduler/`
- **API keys never committed** — all stored in `.env.local` or user-provided via settings UI
- **Tailwind CSS v4** — utility-first, minimal `@apply`
- **Mobile-first** — 375px breakpoint minimum
- **Dark mode default** — with light mode support

## Environment Variables (for self-hosting)

```env
# App
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

# AI (user-provided in app, or default for dev)
OPENAI_API_KEY=
ANTHROPIC_API_KEY=

# Platform OAuth (user-provided in app)
X_CLIENT_ID=
X_CLIENT_SECRET=
LINKEDIN_CLIENT_ID=
LINKEDIN_CLIENT_SECRET=
THREADS_CLIENT_ID=
THREADS_CLIENT_SECRET=

# Database
DATABASE_URL=file:./dev.db
```

## Build & Run

```bash
bun install              # Install dependencies
bun dev                  # Development server (localhost:3000)
bun run build            # Production build
bun run lint             # Lint check
bun run db:migrate       # Run database migrations
```

## AI Architecture (Core Principles)

1. **System prompts live in `lib/ai/prompts/`** — one file per persona/use-case
2. **Tone profiles in `lib/ai/profiles/`** — portable YAML/TS configs
3. **Platform adapters in `lib/platforms/`** — each adapter handles auth, posting, reading for one platform
4. **Evergreen engine in `lib/scheduler/evergreen.ts`** — decides what to repost, when, and how to refresh
5. **BYO key pattern** — users configure their AI provider in settings; app never hardcodes a default

## Key Design Decisions

- AI generates platform-specific versions from a single idea — not one post cross-posted verbatim
- Evergreen engine uses performance data to decide reposts — not fixed intervals
- No auto-DM, no engagement farming, no dark patterns
- Database migrations are tracked (use Drizzle or Prisma)
- Every API call to platform APIs is rate-limit-aware with exponential backoff

## Contribution Notes

- Feature branches: `feat/feature-name`
- PRs require: passing build, clear description, related issue
- No paid features — everything is MIT. If it can't be MIT, it doesn't belong here.
