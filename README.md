<div align="center">
  <div>
    <img src="https://img.shields.io/badge/-Next.js-black?style=for-the-badge&logo=nextdotjs&logoColor=white" />
    <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
    <br />
    <img src="https://img.shields.io/badge/-Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white" />
    <img src="https://img.shields.io/badge/-Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
    <img src="https://img.shields.io/badge/-Oxylabs-23E6A8?style=for-the-badge" />
    <img src="https://img.shields.io/badge/-PostHog-F54E00?style=for-the-badge&logo=posthog&logoColor=white" />
    <br />
    <img src="https://img.shields.io/badge/-Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
    <img src="https://img.shields.io/badge/-Vercel_AI_SDK-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  </div>

  <h3 align="center">BiasScope AI | AI-Powered News Bias Analyzer</h3>
</div>

## Table of Contents

1. [Introduction](#introduction)
2. [Tech Stack](#tech-stack)
3. [Features](#features)
4. [Quick Start](#quick-start)

## <a name="introduction">Introduction</a>

BiasScope AI is a full-stack AI news analysis platform that scrapes real articles from configured sources, analyzes each one for sentiment and political framing, and displays a bias breakdown before you open the story. Every article card shows a bias metric and every detail page shows the full AI-estimated framing. *(pgvector-powered Related Articles is planned per `AGENTS.md` §20 and not yet implemented in this repo.)*

Project rules, architecture, and data model conventions are documented in `AGENTS.md`.

## <a name="tech-stack">Tech Stack</a>

- **[Next.js](https://nextjs.org/)** — App Router, server/client rendering, and API routes.
- **[TypeScript](https://www.typescriptlang.org/)** — End-to-end static typing across the app, Supabase queries, and AI output validation.
- **[Tailwind CSS](https://tailwindcss.com/)** — Utility-first styling for the responsive design system.
- **[Supabase](https://supabase.com/)** — Postgres database storing sources, articles, AI analyses, logs, and schedule state. *(Enabling **pgvector** for semantic Related Articles is planned per `AGENTS.md` §20.)*
- **[Clerk](https://clerk.com/)** — Authentication, sign-in/sign-up UI, and protected route middleware.
- **[Oxylabs](https://oxylabs.io/)** — Web Scraper API and Scheduler for scraping active source homepages.
- **[Vercel AI SDK](https://sdk.vercel.ai/)** — Structured AI output generation with Zod validation.
- **[Google Gemini](https://ai.google.dev/)** — Powers article analysis (`gemini-2.5-flash`) via the Vercel AI SDK. *(Embeddings for pgvector Related Articles are planned per `AGENTS.md` §20.)*
- **[PostHog](https://posthog.com/)** — Product analytics and event tracking via a `/ingest` reverse proxy.
- **[Vercel Cron](https://vercel.com/docs/cron-jobs)** — Hourly trigger for `/api/cron/pipeline`.

## <a name="features">Features</a>

- **Real Scraped News Feed**: Home page of real articles pulled from configured sources, with a bias metric on every card.
- **AI Bias & Sentiment Analysis**: Structured sentiment score/label, AI-estimated political framing label, and left/center/right percentages summing to 100 — clearly disclosed as an estimate, not objective truth.
- **News Details Page**: Full article view with AI-generated summary, sentiment, framing breakdown, framing notes, and loaded terms.
- **Related Articles by Meaning (Planned)**: pgvector-powered semantic search (`AGENTS.md` §20) to surface similar stories by meaning rather than shared keywords or source. Not yet implemented in `supabase/schema.sql` or `lib/ai/analyze-article.ts`.
- **Authentication**: Clerk-powered sign-in/sign-up protecting `/news/(.*)` while keeping the home feed public.
- **Automated Pipeline**: Oxylabs Scheduler scrapes active sources hourly, and Vercel Cron processes and analyzes results 15 minutes later.
- **Analytics**: PostHog event tracking for article clicks, views, auth actions, and pipeline runs.

## <a name="quick-start">Quick Start</a>

**Prerequisites**

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en)
- [npm](https://www.npmjs.com/)

**Installation**

```bash
git clone <your-repo-url>
cd biasscope-ai
npm install
```

**Set Up Environment Variables**

Copy `.env.example` to `.env.local` and fill in your credentials from [Clerk](https://clerk.com/), [Supabase](https://supabase.com/), [Oxylabs](https://oxylabs.io/), [Google AI Studio](https://aistudio.google.com/), and [PostHog](https://posthog.com/):

```bash
cp .env.example .env.local
```

> `CRON_SECRET` is injected automatically by Vercel in production for `GET /api/cron/pipeline`. Do not add it to `.env.local`.

**Set Up the Database**

- Open the Supabase dashboard and go to the SQL Editor.
- Run `supabase/schema.sql` to create the `sources`, `articles`, `article_analyses`, `logs`, `oxylabs_schedules`, and `oxylabs_schedule_runs` tables.
- Run `supabase/seed.sql` to seed active news sources.

**Run Locally**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

**Trigger the Pipeline Manually**

With the dev server running, scrape and analyze on demand:

```bash
curl -X POST http://localhost:3000/api/scrape \
  -H "Content-Type: application/json" \
  -H "x-biasscope-admin-secret: YOUR_SECRET" \
  -d '{}'

curl -X POST http://localhost:3000/api/analyze \
  -H "Content-Type: application/json" \
  -H "x-biasscope-admin-secret: YOUR_SECRET" \
  -d '{}'
```

**Automate It (Oxylabs Scheduler + Vercel Cron)**

Once deployed, register one Oxylabs schedule per active source:

```bash
curl -X POST http://localhost:3000/api/oxylabs/schedules \
  -H "Content-Type: application/json" \
  -H "x-biasscope-admin-secret: YOUR_SECRET"
```

`vercel.json` schedules `/api/cron/pipeline` for 15 minutes past every hour.
