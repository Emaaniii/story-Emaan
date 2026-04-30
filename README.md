# story-Emaan

A public website that turns a topic into an illustrated short story.

You type something — *"a samurai who befriends a fox spirit"*, *"the last lighthouse keeper on Mars"* — and the site generates a four-section story, with one image per section.

## Status

Early scaffold. Repo is private until the first usable build is online.

## Stack (planned)

- **Next.js** (App Router, JavaScript)
- **Text generation:** [OpenRouter](https://openrouter.ai) → `openai/gpt-4o-mini`
- **Image generation:** [LumenPro](https://lumenpro.io)

All AI calls run server-side in Next.js Route Handlers. API keys live in `.env.local` and never reach the browser.

## Local development

```bash
# requires Node 20+
npm install
npm run dev
```

You'll need a `.env.local` with:

```
OPENROUTER_API_KEY=...
LUMENPRO_API_KEY=...
```

Neither key should ever be committed.
