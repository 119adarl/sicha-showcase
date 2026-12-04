# Sicha: learn Hebrew with AI

**Live at [sichaapp.com](https://sichaapp.com).** Sicha (שיחה, "conversation") is a Hebrew-learning product I designed and built: a full curriculum from the alphabet to advanced level, with an AI tutor, spoken conversation practice and pronunciation feedback. It runs on the web and as iOS and Android apps.

The source code is private because Sicha is a commercial product. This page describes what it is and how it is built. I am happy to walk through the code in an interview.

![Sicha landing page](screenshots/landing.png)

## The product

- **Curriculum:** 48 modules and 510 lessons from beginner to C1, with a prerequisite graph between lessons.
- **AI tutor and conversation:** role-play scenarios, free chat and guided dialogues in Hebrew, with grammar explanations and study coaching.
- **Pronunciation:** voice recording, transcription and phonetic feedback.
- **Spaced repetition:** a flashcard scheduler that decides what to review and when.
- **Practice engines:** verb conjugation, root analysis, gender agreement, letter tracing.
- **Everything around it:** subscriptions and gifting through Stripe, certificates, a daily newsletter, push notifications, offline use, six interface languages.

## How it is built

```mermaid
flowchart LR
    U[Web app and iOS / Android shells] --> E[Edge functions]
    U <--> L[(Local store, works offline)]
    E --> AI[AI proxy: Claude, Gemini, GPT]
    E --> TTS[Speech: text-to-speech and transcription]
    E --> P[Payments]
    E --> DB[(Postgres with row-level security)]
    L <-. sync .-> DB
```

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Tailwind; installable PWA; Capacitor for iOS and Android |
| Backend | Supabase: Postgres, Auth, 39 Edge Functions (Deno) |
| AI | Anthropic Claude, Google Gemini and OpenAI behind one server-side proxy with provider fallback |
| Speech | Several text-to-speech providers in a fallback chain; speech-to-text for pronunciation |
| Payments | Stripe Checkout, customer portal and webhooks |
| Operations | Sentry, synthetic probes, alert rules, staging environment, GitHub Actions to Vercel |

## Engineering I would point a reviewer to

**AI keys never reach the browser.** Every model and speech call goes through a server-side proxy that holds the keys, enforces per-user quotas and rate limits, and falls back between providers. The build fails if a prompt or a key is found in the client bundle.

**The AI is tested like any other dependency.** There are test suites for prompt-injection defence, for what the proxy does when a provider or the rate limiter is down, and for product-safety rules. Hebrew output passes a quality gate built on known error patterns before a learner sees it.

**Content is checked by CI, not by hope.** The curriculum is a knowledge graph, and CI verifies its integrity and validates the Hebrew content on every change. Marketing numbers are pinned to the real content: a test recomputes the lesson and module counts and fails if the site claims more than ships.

**Authorization is tested against a real database.** A CI job starts a disposable Postgres, applies all 111 migrations and verifies row-level security, function privileges and concurrent budget limits with real queries, instead of trusting that the policies look right.

**The release gate is wide.** Lint, type checks, dependency advisories, locale parity across six languages, an accessibility sweep, unit tests, Edge Function tests on Deno, and Playwright end-to-end tests.

## Scale of the work

| | |
|---|---|
| Commits on main | 1,139 (January to December 2026) |
| Test files | 770, plus 30 end-to-end specs |
| Database migrations | 111 |
| Edge Functions | 39 |
| Curriculum | 48 modules, 510 lessons |
| Interface languages | 6 |

I built Sicha largely by directing AI coding agents under written plans, with the tests and gates above as the control. That is also why the gates are as strict as they are.

---

Built by [Adar Leibovitch](https://github.com/119adarl). Copyright (c) 2026 Adar Leibovitch. All rights reserved.
