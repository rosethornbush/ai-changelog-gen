# AI Changelog Generator

Paste a GitHub repo, pick a date range, get a changelog. Publish it and share the URL.

## How It Works

- **Date presets** (today, past 3/7/14/30 days) because "what shipped this week" is the common case.
- **Editable output** — you can edit the AI-generated changelog before publishing, because it's not always right.
- **Publishable URLs** — publishing creates a shareable page at `/{id}`. The URL is the deliverable, not a copy-paste box.
- **Context for readers** — the public page shows the repo owner's avatar and a link back to GitHub, so readers know what they're looking at.

## Setup

```bash
cp .env.example .env.local
pnpm install
pnpm drizzle-kit push
pnpm dev
```

### Environment Variables

| Variable             | Required | Description                                  |
| -------------------- | -------- | -------------------------------------------- |
| `OPENROUTER_API_KEY` | Yes      | From [openrouter.ai](https://openrouter.ai)  |
| `GH_AUTH_TOKEN`      | No       | GitHub PAT, helps with rate limits           |
| `TURSO_DATABASE_URL` | Yes      | Defaults to `file:local.db` for local SQLite |

## Why These Tools

- **OpenRouter + Gemma 4**: no vendor lock-in; Gemma 4 follows instructions well and outputs clean markdown.
- **Turso**: `file:local.db` just works locally; swap to hosted Turso in production without changing code.
- **Drizzle**: type-safe, lightweight, migrations as code.
- **MDX**: AI output renders as styled prose immediately, and you can override components for headings and code blocks.

## AI Tools Used

Claude helped write the prompts in `lib/ai.ts`.
