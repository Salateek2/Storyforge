# StoryForge

[![CI](https://github.com/Salateek2/Storyforge/actions/workflows/ci.yml/badge.svg)](https://github.com/Salateek2/Storyforge/actions/workflows/ci.yml)
[![Netlify](https://img.shields.io/badge/demo-live-22c55e?logo=netlify&logoColor=white)](https://storyforge26.netlify.app)

**StoryForge is a writing app for novelists that runs in the browser and has a built-in AI assistant.** It keeps a novel's chapters, characters, notes and drafts in one place. The assistant can continue a scene, rephrase a passage, suggest plot directions and map how the characters relate to each other.

### ▶ [Try the live demo](https://storyforge26.netlify.app)

Choose **Continue as guest** to look around without an account. Guest mode opens two complete example novels.

<!-- TODO: add a screenshot or GIF here, e.g. ![StoryForge editor](docs/screenshot.png) -->

---

## Features

**Writing**
- A rich-text chapter editor with a formatting toolbar, focus mode, several themes (Beige / Dark / Warm / Slate), and a choice of fonts and sizes
- Live word count, reading-time estimate and a progress bar toward a word goal you set for the novel
- Chapter statuses (Draft → In Progress → Done)
- Search across every chapter
- Export one chapter or the whole manuscript to TXT or PDF

**Organising a novel**
- Several novels per account, each with genres (up to 3) and a status; one novel can be pinned
- A chapter info panel for the summary, POV, characters who appear and TODO notes. The character field autocompletes from your cast.
- Character sheets and free-form notes

**AI assistant**
- **Continue writing**: adds 2–3 paragraphs in the chapter's voice and genre
- **Rephrase selection**: rewrites the highlighted text for flow and clarity
- **Suggest what happens next**: gives three plot directions
- **Summarize chapter**: writes the chapter's summary for you
- **Relationship map**: works out how each pair of characters is connected, based on their sheets

**Accounts and sync**
- Email/username sign-in through Supabase Auth. Novels, chapters and settings sync across devices.
- A guest mode that comes with example content

## Architecture

```
┌──────────────────────────┐         ┌───────────────────────────┐
│  React 18 SPA (Vite)     │  REST   │  Supabase                 │
│  src/App.jsx             ├────────►│  Auth + Postgres          │
│  src/lib/supabase.js     │         │  Row-Level Security       │
│  src/lib/ai.js           │         └───────────────────────────┘
└────────────┬─────────────┘
             │ POST /.netlify/functions/ai-*
             ▼
┌──────────────────────────┐         ┌───────────────────────────┐
│  Netlify Functions       │  HTTPS  │  Groq API                 │
│  netlify/functions/*     ├────────►│  llama-3.1-8b-instant     │
│  netlify/shared/ai-utils │         └───────────────────────────┘
└──────────────────────────┘
```

- **The frontend** is a single-page React app. It talks to Supabase's REST and Auth endpoints with a small `fetch` wrapper ([src/lib/supabase.js](src/lib/supabase.js)) rather than the full SDK, which keeps the bundle at about 64 kB gzipped.
- **The AI endpoints** are thin serverless functions. They share a single handler factory ([netlify/shared/ai-utils.mjs](netlify/shared/ai-utils.mjs)), so every endpoint gets the same validation, limits and error format. The Groq key is only ever used on the server.

## Design decisions

- **The AI endpoints are protected without needing a login.** Each function checks the `Origin`/`Referer` header against an allowlist, caps input at 8,000 characters and limits each IP to 30 requests per minute. The rate limit is held in memory, so it applies per function instance and resets on a cold start. That makes it a deterrent against casual abuse, not a guarantee. The next step would be a shared store such as Netlify Blobs or Upstash Redis.
- **Shipping the Supabase key to the browser is intended.** The publishable key is designed to be public. Data access is enforced by Postgres Row-Level Security policies, so each user can read and write only their own rows (see [db/migrations](db/migrations)).
- **The editor syncs its DOM only when you switch chapters.** It's a `contentEditable` editor. Rewriting its HTML on every keystroke would reset the caret, so the DOM is updated only when the chapter changes.
- **AI responses are parsed defensively.** The relationship map accepts output with missing reasons and removes duplicate character pairs, because small models don't always return the exact format requested.

## Getting started

Requirements: Node 18+ (CI uses Node 22).

```bash
git clone https://github.com/Salateek2/Storyforge.git
cd Storyforge
npm install
cp .env.example .env    # add your GROQ_API_KEY
```

To run the app with the AI features locally, use two terminals:

```bash
npm run server   # local AI API on http://localhost:3001
npm run dev      # Vite on http://localhost:5173, proxies /.netlify/functions/ai-* to the AI server
```

Or run the real Netlify Functions with the [Netlify CLI](https://docs.netlify.com/cli/get-started/): `netlify dev`, then open http://localhost:8888.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the Vite dev server |
| `npm run server` | Start the local Express AI server |
| `npm run build` | Production build into `dist/` |
| `npm run lint` | ESLint (fails on any warning) |
| `npm test` | Vitest test suite |

Every push and pull request runs lint, tests and the build in [GitHub Actions](.github/workflows/ci.yml).

## Tech stack

React 18 · Vite · Supabase (Auth + Postgres + RLS) · Netlify Functions · Groq (Llama 3.1) · Vitest + Testing Library · ESLint · GitHub Actions

## Roadmap

- [ ] Split `App.jsx` into feature modules and migrate to TypeScript
- [ ] Wider test coverage (AI response parsing, editor flows)
- [ ] Stream AI responses token by token
- [ ] DOCX / EPUB export
