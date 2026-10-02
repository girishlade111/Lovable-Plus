# Lovable Plus — AI-Powered Web App Builder

Lovable Plus is an open-source, AI-powered web application builder (a "Lovable clone") that turns natural-language prompts into complete, working Next.js applications — generated live inside secure E2B sandboxes and streamed back to the browser in real time. Describe what you want, watch the agent plan, write code, install packages, and fix errors autonomously, then preview and download the result.

## Features

- **Prompt-to-app generation** — Describe your idea in plain text; an AI agent plans the build, writes files, installs dependencies, and iterates until the app works.
- **Live sandbox execution** — Code runs inside E2B cloud sandboxes, so every generation is executed and verified, not just drafted.
- **Real-time streaming** — Agent progress, tool calls, and code diffs stream live to the UI via tRPC subscriptions.
- **Project management** — Projects, message history, versioning, and fragment previews; pick up any project where you left off.
- **Authentication** — Sign-in/sign-up via Clerk with protected project routes.
- **Usage tracking & pricing** — Per-user usage meters and a pricing page with credits model.
- **Background jobs** — Inngest-powered agent orchestration and cron jobs (e.g. AI settings sync).
- **PostgreSQL persistence** — Projects, messages, fragments, and usage stored via Prisma.
- **Modern UI** — Tailwind CSS, Radix UI primitives, dark/light themes with next-themes, shadcn-style components.

## Tech stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **AI orchestration:** Inngest Agent Kit, E2B Code Interpreter, OpenAI
- **Data:** PostgreSQL, Prisma ORM (@prisma/adapter-pg)
- **API layer:** tRPC v11 with TanStack React Query
- **Auth:** Clerk (@clerk/nextjs)
- **Styling:** Tailwind CSS v4, Radix UI, class-variance-authority, lucide-react icons
- **Tooling:** pnpm workspaces, ESLint, Prettier

## Quick start

**Prerequisites:** Node.js 20+, pnpm 9+, a PostgreSQL database, and API keys for Clerk, OpenAI, E2B, and Inngest.

```bash
# 1. Clone and install
git clone https://github.com/girishlade111/Lovable-Plus.git
cd Lovable-Plus
pnpm install          # postinstall runs: prisma generate

# 2. Configure environment
cp .env.example .env
# Fill in: DATABASE_URL, E2B_API_KEY, E2B_SANDBOX_TEMPLATE_NAME,
# NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY, CLERK_SECRET_KEY,
# OPENAI_API_KEY (or your model provider key), INNGEST keys, CRON_SECRET

# 3. Set up the database
pnpm db:migrate

# 4. Run everything (Next.js + webhook tunnel + Inngest dev + Prisma Studio)
pnpm dev
# or just the app:
pnpm dev:next
```

Open http://localhost:3000, sign in, and describe the app you want to build.

## Project structure

```
src/
  app/            # Next.js App Router — pages, layouts, API routes (trpc, inngest, cron)
  modules/        # Feature modules: auth, home, projects, messages, settings, pricing, usage
  components/     # Shared UI components (Radix/shadcn-style)
  trpc/           # tRPC routers (client + server)
  inngest/        # Background agent functions and event handlers
  lib/            # Utilities, db client, rate limiting
  env/            # Type-safe env validation (@t3-oss/env-nextjs)
prisma/           # Schema + migrations
sandbox-templates/# E2B sandbox build scripts (nextjs template)
public/           # Static assets
```

## Environment variables

All required variables are documented in `.env.example`:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `E2B_API_KEY` / `E2B_SANDBOX_TEMPLATE_NAME` | Sandbox code execution |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` / `CLERK_SECRET_KEY` | Authentication |
| `OPENAI_API_KEY` | AI model access for the agent |
| Inngest keys | Background agent orchestration |
| `CRON_SECRET` / `VERIFICATION_SECRET` | Securing cron + webhook endpoints |

## Deploy notes

This is a **dynamic full-stack app** — it cannot be statically exported. Recommended targets: Vercel or Netlify with Node runtime. You must set all environment variables above on the host, provision PostgreSQL, and configure the Inngest endpoint (`/api/inngest`) plus cron secrets. See `vercel.ts` for Vercel-specific config.

## License

MIT — see [LICENSE](./LICENSE).

---

Built by Girish Lade — https://ladestack.in
