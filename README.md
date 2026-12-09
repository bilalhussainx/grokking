# KairosLearn

[![CI](https://github.com/bilalhussainx/grokking/actions/workflows/ci.yml/badge.svg)](https://github.com/bilalhussainx/grokking/actions/workflows/ci.yml)
![Unit tests](https://img.shields.io/badge/unit%20tests-1%2C277%20passing-brightgreen)
![Next.js 16](https://img.shields.io/badge/Next.js-16-black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6)

**An AI admissions counselor for students applying to universities in the US, UK and Canada.** Coach Kairos helps with the whole application cycle (school list, essays, interviews, activities, recommendations, financial aid) in 18 languages, and the student writes every essay themselves.

**Live:** https://kairoslearn.com

![KairosLearn landing page](docs/readme/landing.webp)

## What it does

| | |
|---|---|
| ![Toolkit](docs/readme/toolkit.webp) | **Application toolkit.** Essay Studio (brainstorm, outline, draft coaching for personal statements and supplementals), Interview Prep with alumni-style AI personas, an Activities Optimizer, a Recommendations Coach, a School List Builder with chancing estimates, and a share link for a student's counselor. |
| ![Languages](docs/readme/languages.webp) | **Coach Kairos speaks the student's language.** Voice and text coaching in 18 languages, including Hindi, Punjabi, Urdu (right-to-left), Bengali, Tamil and Arabic. The dashboard stays in English so handoffs to counselors and parents still work. |
| ![Pricing](docs/readme/pricing.webp) | **Free where it counts.** Every account starts with a 7-day Pro trial with no card. Free keeps 200 AI credits, Pro is $15/month or $99/year, and first-generation or low-income students can apply for free Pro access. |
| ![Mobile](docs/readme/landing-mobile.webp) | **Built for phones first.** The three-question start ("your stage, where you might study, what's on your mind") gives one concrete next step with no signup, and the layout is designed for phone screens first. |

Signed-in features not shown above: the Coach Kairos chat and voice sessions, essay review, a parent view, a counselor/agency workspace with student rosters and invite codes, and verifiable course credentials minted as soulbound tokens (Base Sepolia testnet).

## Architecture

```
Browser (Next.js App Router, React 19)
  ├── Coach Kairos chat ──► /api/counselor/* ──► LLM router (Claude via OpenRouter, Kimi K2, Gemini fallback)
  ├── Voice sessions ─────► Deepgram Agent WebSocket (STT + LLM + TTS)
  │                         └─ Sarvam pipeline for Hindi / Punjabi (streamed NDJSON)
  ├── Essays, schools, interviews ──► Supabase Postgres (RLS) + pgvector
  ├── Billing ────────────► Stripe checkout + webhooks
  └── Credentials ────────► Privy wallet ─► viem ─► ERC-5192 contract, metadata on IPFS
```

## Stack

- **App:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Radix UI, Framer Motion
- **Data and auth:** Supabase (Postgres, Auth, row-level security, pgvector), 70+ SQL migrations
- **AI:** Claude (via OpenRouter), Moonshot Kimi K2, Gemini (fallback and embeddings)
- **Voice:** Deepgram Nova-3 / Aura-2, Sarvam Saaras / Bulbul for Indic languages
- **Payments:** Stripe
- **Web3:** Privy embedded wallets, viem, Pinata/IPFS, Base Sepolia
- **Testing:** Vitest (unit and route tests), Playwright (end-to-end)

## Run it locally

Requires Node 20+ and pnpm 10.

```bash
pnpm install
cp .env.local.example .env.local   # fill in Supabase, AI and voice keys
pnpm dev                     # http://localhost:3000
```

Public pages (landing, pricing, onboarding, toolkit) render with placeholder Supabase values. Signed-in features need a real Supabase project.

## Tests

```bash
pnpm exec tsc --noEmit                              # type check
pnpm exec vitest run --exclude 'tests/unit/cc/**'   # 1,277 unit and route tests, no secrets needed
pnpm test:unit                                      # adds the Supabase integration tests (needs .env.local)
pnpm test:counselor                                 # Playwright end-to-end suite for the counselor flow
```

CI runs the type check and the no-secrets unit suite on every pull request. The counselor end-to-end suite runs against a test Supabase project when counselor code changes.

## My role

I designed and built KairosLearn end to end as a solo founder-engineer: product and UX, the Next.js app, the Supabase schema and security policies, the LLM and voice pipelines, Stripe billing, the credential contracts, and the test suites.

**Bilal Hussain**, full-stack and AI engineer, Toronto · https://www.bilalhussain.dev
