# Tweetifi — Product Requirements Document

## Overview

**Tweetifi** is an **open-source, AI-first social media management platform** for X, LinkedIn, and Threads. Unlike traditional scheduling tools where you do all the work, Tweetifi's AI acts as your **account manager** — it generates content, decides what to repost and when, adapts your ideas to each platform, and keeps your presence evergreen with minimal human input.

> Free. Open source. AI-native. Three platforms. Zero busywork.

## Why This Exists

Existing tools (Hypefury, Buffer, TweetHunter, Typefully) are **scheduling tools with AI bolted on** — you still write everything, you still decide what to repost, you still manually adapt content for each platform. They're expensive, closed-source, and designed for power users who spend hours inside them.

Tweetifi flips the model: **the AI manages the account. You provide the ideas.**

## Target Audience

- **Solopreneurs & indie hackers** — building in public on X, deep-diving on LinkedIn, connecting on Threads
- **Busy professionals** — want a consistent social presence without daily time investment
- **Creators who hate social media management** — love creating, hate scheduling
- **Open source enthusiasts** — want to own their data and infrastructure

## Core Philosophy

| Principle | Meaning |
|-----------|---------|
| **AI-first, not AI-added** | AI is the primary interface, not a feature card on a dashboard |
| **Evergreen by default** | Content has a lifecycle: created → posted → analyzed → repurposed → reposted |
| **One thought, three platforms** | A single idea automatically adapted for X, LinkedIn, and Threads |
| **Bring your own keys** | Users bring their own API keys (OpenAI, X, LinkedIn, Threads) — free to run |
| **Open source** | MIT license. Community-driven. Transparent. Forkable. |

## Platform Support

| Platform | Status | Format Adaptations |
|----------|--------|-------------------|
| X / Twitter | ✅ MVP | Short posts, threads, quote tweets |
| LinkedIn | ✅ MVP | Long-form posts, carousels, professional tone |
| Threads | ✅ MVP | Casual, conversational, media-friendly |

---

## Features

### 1. 🤖 AI Account Manager (Core)

The AI **manages your accounts**, not just writes posts. It handles:

- **Daily content generation** — based on your ideas, saved notes, RSS feeds, and past performance
- **Platform-aware adaptation** — a single idea gets rewritten for X (short, punchy), LinkedIn (professional, story-driven), and Threads (casual, conversational)
- **Evergreen lifecycle** — posts don't die after publishing. AI analyzes performance and decides what to repost, when to repost, and how to refresh it
- **Consistency enforcement** — AI detects gaps in your posting schedule and fills them proactively
- **Tone calibration** — learns from your past posts and engagement patterns to match your voice

### 2. ✍️ Smart Composition

- **Idea capture** — drop a thought, sentence, or link. AI expands it into platform-ready posts
- **AI thread generation** — single idea → multi-tweet X thread or LinkedIn carousel
- **One-click repurposing** — take any existing post and adapt it for another platform
- **Template library** — community-contributed, open-source templates for viral formats
- **Distraction-free editor** — minimal writing surface when you do want to write manually

### 3. ⏰ Evergreen Scheduling Engine

Not a static queue — an intelligent scheduler that:

- **Analyzes performance** — learns which post types, tones, and times work best per platform
- **Auto-reposts** — revives high-performing posts at optimal times (different platforms, different schedules)
- **Intelligently refreshes** — rewrites reposted content so it's not identical (avoids spam, maintains freshness)
- **Handles timezones** — schedules across global audiences
- **Fills gaps** — if you haven't added new ideas, AI repurposes your best evergreen content

### 4. 📊 Analytics (Lightweight but Actionable)

| Metric | What It Tells You |
|--------|-------------------|
| **Engagement rate** | Per post, per platform |
| **Best posting times** | Learned from your data |
| **Content archetype performance** | Which formats/topics work |
| **AI effectiveness score** | How well the AI's generated content performs vs your manual posts |
| **Evergreen health** | How much of your content is actively circulating vs buried |

No vanity dashboards. Just the signal you need to feed back into the AI.

### 5. 🧩 Open & Extensible

- **BYO API keys** — OpenAI / Anthropic for generation, platform APIs for publishing
- **Plugin system** — community-contributed integrations, custom AI models, alternative schedulers
- **Self-hosted or managed** — deploy on Vercel or your own infrastructure
- **Data exportable** — your content, your analytics, your audience data — always portable

---

## What Tweetifi Does NOT Do (By Design)

| Not a goal | Reason |
|------------|--------|
| Multi-channel in MVP | 3 focused platforms > 8 half-baked ones |
| Native mobile app | Responsive web is enough for MVP |
| Team collaboration | Single-user focus first |
| Paid tiers | Open source + BYO keys = free forever |
| Ad-based monetization | Not the model |
| Built-in CRM / lead gen | Not an AI sales tool |
| Image/video generation | Text-first. Images come from platform-native tools |
| Auto-DM / engagement farming | No dark patterns. Genuine growth only. |

---

## User Flows

### Flow A: The Set-It-and-Forget-It

```
1. Connect accounts (X, LinkedIn, Threads)
2. Add API keys (OpenAI)
3. Drop 5 ideas into the idea board
4. AI takes over: generates posts, schedules them, tracks performance, repurposes winners
5. Check in once a week → review → add fresh ideas → repeat
```

### Flow B: The Hands-On Creator

```
1. Write a post manually in the editor
2. Hit "Repurpose" → AI generates versions for the other 2 platforms
3. Review & tweak
4. AI schedules all 3 versions at optimal times
5. Later, AI auto-reposts the best performer with a refresh
```

### Flow C: The Idea Spark

```
1. Paste a link to an article/video/podcast
2. AI extracts key insights
3. AI drafts 3 platform-specific posts (X take, LinkedIn analysis, Threads thread)
4. Approve or edit → AI schedules
```

---

## Success Metrics (for the product, not users)

| Metric | Target |
|--------|--------|
| Time saved per week per user | > 3 hours |
| Posts generated by AI vs manual | > 80% |
| Cross-platform adoption | > 60% of users on 2+ platforms |
| GitHub stars (6 months post-launch) | > 1,000 |
| Active open source contributors | > 20 |

---

## Open Source Model

| Aspect | Detail |
|--------|--------|
| **License** | MIT |
| **Repository** | `github.com/Justmalhar/tweetifi` |
| **Core** | Fully open — no "open core" bait-and-switch |
| **Contributions** | Feature proposals via GitHub Issues + PRs |
| **Plugin registry** | Community-curated, documented in AGENTS.md |
| **Docs** | Public, contributor-friendly, updated with every release |

---

## Tech Stack

| Layer | Choice | Why |
|-------|--------|-----|
| **Frontend** | Next.js 16 (App Router) + TypeScript + Tailwind CSS v4 | Fast, modern, deployable |
| **UI** | shadcn/ui + framer-motion + lucide-react | Polished, accessible, fast to build |
| **AI** | OpenAI API / Anthropic API (BYO key) | Best-in-class generation |
| **Platform APIs** | X API v2, LinkedIn API, Threads API | Direct publishing |
| **Auth** | NextAuth.js | OAuth for all 3 platforms |
| **Database** | SQLite (dev) / PostgreSQL (prod) | Simple, reliable, portable |
| **Queue** | In-app scheduler (no Redis needed for MVP) | Keep it simple |
| **Analytics** | @vercel/analytics + in-app lightweight tracking | Vanity-free |
| **Deployment** | Vercel (managed) or Docker (self-hosted) | Maximum flexibility |
| **Auth (app)** | GitHub OAuth for app login | Open source community standard |
