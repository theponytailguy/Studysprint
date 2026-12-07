# StudySprint

## A playful stationery storefront demo

StudySprint is a student project exploring an e-commerce interface for study kits and stationery. It combines product browsing, a custom kit builder, a cart and wishlist, and small games and study-themed interactions.

[Project site](https://studysprintecom.vercel.app) · [Source code](https://github.com/theponytailguy/Studysprint)

**Project status:** demonstration app. Checkout and order tracking are simulated; the app does not process real payments or fulfil orders.

## Features in the code

- Product search, category filtering, and sorting.
- A custom stationery kit builder.
- Cart, wishlist, and order history stored in the current browser.
- Simulated checkout and order-tracking flows.
- Light and dark themes.
- Study-themed games, achievements, and interactive modals.
- An optional study assistant backed by the server's `/api/chat` endpoint.

## Stack

React · TypeScript · Vite · Tailwind CSS · Express · Google GenAI SDK · Vitest

## Run locally

The repository includes `bun.lock`. With Bun and a compatible Node.js runtime installed:

```bash
git clone https://github.com/theponytailguy/Studysprint.git
cd Studysprint
bun install
bun run dev
```

The Express development server starts on port `3000` by default and uses Vite middleware for the interface. Set `PORT` in the environment to use another port.

### Optional chat setup

The chat endpoint reads `GEMINI_API_KEY` from the server environment. Configure that variable when you want live assistant responses. The repository includes `.env.example` as a reference; keep actual credentials out of tracked files.

The selected model must be available to the configured API account. The storefront's demo interactions can be explored separately from the chat integration.

### Available commands

| Command | Purpose |
| --- | --- |
| `bun run dev` | Start Express with the Vite development interface |
| `bun run build` | Build the frontend into `dist/` |
| `bun run preview` | Preview the frontend build with Vite |
| `bun run start` | Run `server.ts`; its mode depends on `NODE_ENV` |
| `bun run lint` | Run the TypeScript check |
| `bun run test` | Run the configured Vitest suite |

The Vite preview serves the frontend only. The optional `/api/chat` feature needs the Express server and its environment configuration.

## Project map

| Location | Purpose |
| --- | --- |
| `src/App.tsx` | Storefront, cart, checkout, and demo orders |
| `src/components/` | Header, wishlist, and product presentation |
| `src/components/fun/` | Games, assistant UI, and playful interactions |
| `src/lib/fun/` | Shared state, browser storage, sound, and game constants |
| `server.ts` | Chat API, health endpoint, and development server |
| `audit/` | Existing development reports and supporting material |

## Data and deployment

Cart, wishlist, orders, and other demo state use browser storage. They are local to that browser rather than a shared commerce database.

A static deployment can serve the built storefront. Hosting the assistant also requires a server deployment for `/api/chat`. Review the current build, TypeScript checks, and tests when preparing a release; historical reports in `audit/` describe earlier work rather than the result of a new verification run.

## Contributing

Useful contributions include clearer demo flows, accessibility improvements, responsive layouts, and focused tests for cart and game behaviour. Keep changes small and describe how they were checked.

## License

A repository-wide license has not been specified. Existing notices in individual source files still apply.

