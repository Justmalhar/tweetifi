# Contributing to Tweetifi

First off, thanks for being here. Tweetifi is open source by design — community contributions are the whole point.

## Code of Conduct

Be decent. No harassment, no gatekeeping, no bad faith. This is a free tool for creators.

## How to Contribute

### Bugs & Feature Requests
- Open a [GitHub Issue](https://github.com/Justmalhar/tweetifi/issues)
- Use the issue templates if available
- Be specific: what happened, what should have happened, how to reproduce

### Pull Requests

1. **Fork the repo** and create your branch from `main`
2. **Branch naming:** `feat/your-feature`, `fix/your-fix`, `docs/improvement`
3. **Run the build** — `bun run build` must pass
4. **Open a PR** with a clear title and description

### Code Style

- TypeScript strict mode
- Modular files — one concern per file
- AI prompts go in `src/lib/ai/prompts/`
- Platform adapters go in `src/lib/platforms/`
- No hardcoded API keys anywhere
- No paid features — everything is MIT

### Setting Up Dev Environment

```bash
git clone https://github.com/Justmalhar/tweetifi
cd tweetifi
bun install
cp .env.example .env.local  # Add your keys
bun dev
```

## What We Need Help With

- AI prompt engineering (making generated content sound less robotic)
- Platform adapters (X, LinkedIn, Threads API integrations)
- UI/UX improvements (especially mobile-responsive polish)
- Documentation and examples
- Plugin system design
- Translations (the app will support multiple languages eventually)

## License

By contributing, you agree that your contributions will be licensed under MIT.
