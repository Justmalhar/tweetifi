# Tweetifi — System Design

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                       Browser (Next.js)                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Composer │  │Scheduler │  │Analytics │  │ Settings │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       └──────────────┴─────────────┴──────────────┘         │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                  Next.js API Layer (App Router)               │
│                                                               │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ AI Engine    │  │ Scheduler    │  │ Platform Adapters  │  │
│  │ (Generation) │  │ (Evergreen)  │  │ X │ LI │ Threads  │  │
│  └──────┬──────┘  └──────┬───────┘  └────────┬──────────┘  │
│         │                │                    │             │
│  ┌──────▼────────────────▼────────────────────▼──────────┐  │
│  │                   Database (SQLite/PostgreSQL)          │  │
│  │  users │ posts │ ideas │ analytics │ queue             │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
           │                     │                     │
           ▼                     ▼                     ▼
    ┌──────────┐        ┌──────────────┐      ┌───────────┐
    │  X API   │        │ LinkedIn API  │      │Threads API│
    └──────────┘        └──────────────┘      └───────────┘
```

## System Components

### 1. AI Engine (`lib/ai/`)

The brain of Tweetifi. Responsible for:

| Module | Responsibility |
|--------|---------------|
| **Generator** | Turn ideas into platform-optimized posts |
| **Repurposer** | Adapt a post from one platform to another |
| **Evergreen Analyzer** | Decide which past posts to repost and how to refresh them |
| **Tone Calibrator** | Learn user's voice from past posts and engagement data |
| **Scheduler AI** | Predict optimal posting times per platform per user |

**Prompt Architecture (in `lib/ai/prompts/`):**

```
lib/ai/prompts/
├── system/
│   ├── generator.md        # Base system prompt for content generation
│   ├── repurposer.md       # Cross-platform adaptation prompt
│   ├── evergreen.md        # Repost decision intelligence
│   └── tone-calibrator.md  # Voice learning prompt
├── profiles/
│   ├── default.ts          # Default tone profile
│   ├── witty.ts
│   ├── professional.ts
│   ├── thoughtful.ts
│   └── custom.ts           # User-trained profile
└── templates/
    ├── x-thread.ts
    ├── li-carousel.ts
    └── threads-conversation.ts
```

### 2. Scheduler (`lib/scheduler/`)

Not a static queue — an intelligent engine:

| Module | Responsibility |
|--------|---------------|
| **Queue Manager** | Pending → scheduled → posted lifecycle |
| **Evergreen Engine** | Performance analysis → repost decision → content refresh |
| **Gap Filler** | Detect empty slots in schedule → trigger AI generation |
| **Rate Limiter** | Per-platform rate-limit compliance with exponential backoff |

**Evergreen Algorithm (simplified):**

```
For each post older than 7 days:
  Score = engagement_rate × decay_factor(time) × platform_weight
  If Score > threshold:
    Action = "refresh_and_repost" | "repost_as_is" | "repurpose_to_other_platform"
    Schedule at optimal posting time
```

### 3. Platform Adapters (`lib/platforms/`)

Each platform gets its own adapter with a unified interface:

```typescript
interface PlatformAdapter {
  // Auth
  getAuthUrl(state: string): string;
  exchangeCode(code: string): Promise<Credentials>;
  refreshToken(token: string): Promise<Credentials>;

  // Content
  post(content: PostPayload): Promise<PostResult>;
  deletePost(id: string): Promise<void>;
  getPost(id: string): Promise<PostData>;

  // Analytics
  getEngagement(postId: string): Promise<EngagementData>;
  getProfileStats(): Promise<ProfileStats>;

  // Reading
  getRecentPosts(limit: number): Promise<PostData[]>;
}
```

Platform-specific format rules live in each adapter:

| Concern | X | LinkedIn | Threads |
|---------|---|----------|---------|
| **Max length** | 4000 chars (tweet), 25k (notes) | 3000 chars | 500 chars |
| **Format** | Text + media + polls | Text + carousel + doc | Text + image + video |
| **Tone** | Punchy, conversational | Professional, story-driven | Casual, low-friction |
| **Thread support** | Native reply chain | Carousel PDF | Reply chain |

### 4. Analytics Engine (`lib/analytics/`)

Lightweight, actionable metrics:

```sql
-- Core analytics collected per post per platform
engagement_rate      -- (likes + replies + reposts) / impressions * 100
content_archetype    -- AI-tagged category (hot_take, story, tip, thread, etc.)
ai_generated         -- boolean: was this written by AI or manual?
performance_score    -- normalized score compared to user's historical average
best_time_score      -- how close to optimal posting time it was
```

The analytics feed back into the evergreen engine and AI generator to improve future content.

## Database Schema

```sql
-- Users
CREATE TABLE users (
  id TEXT PRIMARY KEY,
  email TEXT UNIQUE,
  display_name TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Connected platform accounts
CREATE TABLE platform_accounts (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  platform TEXT NOT NULL CHECK(platform IN ('x', 'linkedin', 'threads')),
  platform_user_id TEXT NOT NULL,
  username TEXT,
  display_name TEXT,
  avatar_url TEXT,
  access_token TEXT,
  refresh_token TEXT,
  token_expires_at DATETIME,
  is_active BOOLEAN DEFAULT TRUE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- AI provider configs (BYO keys)
CREATE TABLE ai_providers (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  provider TEXT NOT NULL CHECK(provider IN ('openai', 'anthropic')),
  api_key_encrypted TEXT NOT NULL,
  model TEXT NOT NULL DEFAULT 'gpt-4o',
  is_active BOOLEAN DEFAULT TRUE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Tone profiles
CREATE TABLE tone_profiles (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  config JSON NOT NULL,       -- tone parameters, voice examples
  is_active BOOLEAN DEFAULT FALSE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Ideas (raw input from user)
CREATE TABLE ideas (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  source TEXT DEFAULT 'manual',  -- manual, bookmark, rss, import
  tags TEXT,                    -- comma-separated
  is_used BOOLEAN DEFAULT FALSE,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Posts (draft / scheduled / posted / archived)
CREATE TABLE posts (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  platform_account_id TEXT REFERENCES platform_accounts(id),
  idea_id TEXT REFERENCES ideas(id),
  content TEXT NOT NULL,
  platform TEXT NOT NULL CHECK(platform IN ('x', 'linkedin', 'threads')),
  post_type TEXT DEFAULT 'post', -- post, thread, carousel, reply
  tone_profile_id TEXT REFERENCES tone_profiles(id),
  status TEXT DEFAULT 'draft' CHECK(status IN ('draft', 'scheduled', 'posted', 'failed', 'archived')),
  ai_generated BOOLEAN DEFAULT FALSE,
  source_post_id TEXT,          -- if repurposed from another platform post
  evergreen_generation INTEGER DEFAULT 0, -- how many times repurposed
  scheduled_at DATETIME,
  posted_at DATETIME,
  platform_post_id TEXT,        -- ID on X/LinkedIn/Threads
  error_message TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Post analytics (fetched from platform APIs)
CREATE TABLE post_analytics (
  id TEXT PRIMARY KEY,
  post_id TEXT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  platform TEXT NOT NULL,
  impressions INTEGER DEFAULT 0,
  likes INTEGER DEFAULT 0,
  replies INTEGER DEFAULT 0,
  reposts INTEGER DEFAULT 0,
  bookmarks INTEGER DEFAULT 0,
  engagement_rate REAL DEFAULT 0,
  fetched_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Scheduling queue
CREATE TABLE schedule_queue (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  post_id TEXT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  platform TEXT NOT NULL,
  status TEXT DEFAULT 'pending' CHECK(status IN ('pending', 'published', 'failed', 'skipped')),
  scheduled_at DATETIME NOT NULL,
  published_at DATETIME,
  error_message TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Evergreen decisions log
CREATE TABLE evergreen_log (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  original_post_id TEXT NOT NULL REFERENCES posts(id),
  new_post_id TEXT REFERENCES posts(id),
  decision TEXT NOT NULL,         -- repost, refresh, repurpose, skip
  score REAL NOT NULL,
  platform TEXT NOT NULL,
  decided_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Content archetypes (AI-generated categories)
CREATE TABLE content_archetypes (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL UNIQUE,
  description TEXT,
  prompt_hint TEXT              -- hint for AI when generating this archetype
);

CREATE TABLE post_archetypes (
  post_id TEXT NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  archetype_id TEXT NOT NULL REFERENCES content_archetypes(id),
  PRIMARY KEY (post_id, archetype_id)
);
```

## API Routes

| Route | Method | Description |
|-------|--------|-------------|
| **AI & Content** | | |
| `/api/content/generate` | POST | Generate post(s) from idea + platform(s) + tone |
| `/api/content/repurpose` | POST | Adapt existing post to another platform |
| `/api/content/ideas` | GET/POST | List / Create ideas |
| `/api/content/ideas/:id` | PATCH/DELETE | Update / Delete idea |
| `/api/content/thread` | POST | Generate thread from idea |
| **Scheduling** | | |
| `/api/schedule` | POST | Schedule a post |
| `/api/schedule/queue` | GET | List scheduled posts |
| `/api/schedule/queue/:id` | PATCH/DELETE | Update / Cancel scheduled post |
| `/api/schedule/evergreen` | GET | Evergreen engine status & decisions |
| `/api/schedule/evergreen/run` | POST | Manually trigger evergreen analysis |
| `/api/schedule/gaps` | GET | Detect scheduling gaps |
| **Platforms** | | |
| `/api/platforms` | GET | List connected platforms |
| `/api/platforms/:platform/auth` | GET | Get OAuth URL |
| `/api/platforms/:platform/callback` | POST | Handle OAuth callback |
| `/api/platforms/:platform/disconnect` | POST | Disconnect platform |
| `/api/platforms/:platform/posts` | GET | Fetch recent posts from platform |
| **Analytics** | | |
| `/api/analytics/overview` | GET | Aggregate metrics across platforms |
| `/api/analytics/posts` | GET | Per-post analytics with filters |
| `/api/analytics/performance` | GET | Content archetype performance |
| `/api/analytics/best-times` | GET | Optimal posting times per platform |
| **Settings** | | |
| `/api/settings/ai-providers` | GET/POST | Manage AI providers |
| `/api/settings/ai-providers/:id` | PATCH/DELETE | Update / Remove AI provider |
| `/api/settings/tone-profiles` | GET/POST | Manage tone profiles |
| `/api/settings/tone-profiles/:id` | PATCH/DELETE | Update / Delete tone profile |
| `/api/auth/[...nextauth]` | * | GitHub OAuth for app login |

## Package Dependencies

```json
{
  "dependencies": {
    "next": "^16",
    "react": "^19",
    "react-dom": "^19",
    "next-auth": "^5",
    "openai": "^4",
    "@anthropic-ai/sdk": "^0.30",
    "drizzle-orm": "^0.35",
    "better-sqlite3": "^11",
    "lucide-react": "^0.450",
    "framer-motion": "^12",
    "@vercel/analytics": "^2",
    "date-fns": "^4",
    "zod": "^3",
    "tailwind-merge": "^2"
  },
  "devDependencies": {
    "typescript": "^5",
    "drizzle-kit": "^0.28",
    "@types/better-sqlite3": "^7",
    "tailwindcss": "^4",
    "shadcn/ui": "latest"
  }
}
```

## Security Considerations

- API keys stored encrypted at rest (user-provided key or app-level encryption)
- Platform OAuth tokens stored encrypted
- Rate limiting on all API routes
- No hardcoded AI keys in the codebase
- HTTPS enforced in production
- Input sanitization on all AI prompt inputs (prompt injection defense)
- CSP headers on all pages
- Session tokens httpOnly + secure + sameSite

## Deployment

### Vercel (managed, recommended for most users)

```bash
bun run build
vercel --prod
```

### Docker (self-hosted)

```dockerfile
# Multi-stage build with bun + next build
FROM oven/bun:1 AS builder
WORKDIR /app
COPY . .
RUN bun install && bun run build

FROM oven/bun:1
WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package.json ./
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["bun", "run", "start"]
```
