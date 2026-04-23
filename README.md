# 🚁 SiDO Academy — UAPL Theory Test Prep

**Singapore's practitioner-built preparation platform for the CAAS Unmanned Aircraft Pilot Licence (UAPL) theory assessment.**

![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?style=flat&logo=vercel&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=flat&logo=stripe&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%26%20DB-3ECF8E?style=flat&logo=supabase&logoColor=white)

> Live demo available — controlled 10-question experience

---

## Problem Solved

Most UAPL candidates study from static PDFs and generic flashcard apps that provide no exam simulation, no time pressure, and no performance feedback. This platform delivers a structured, timed, and interactive preparation environment engineered to mirror real CAAS test conditions — built by practitioners who have sat the exam.

---

## Live Demo

🔗 **[sido-uapl.vercel.app](https://sido-uapl.vercel.app)**

> Try 10 questions free — no account required. Demo access is intentionally limited to a representative subset of the question bank.

---

## Platform Capabilities

- **Stateful session handling** — quiz progress preserved within session, no accidental loss on tap/click
- **Timer integrity** — 80-minute countdown per 50 questions (deliberately tighter than the CAAS 90-minute standard to over-prepare candidates), enforced at application level to prevent reset exploits
- **Controlled access model** — tiered demo vs paid access, attempt gates, and access expiry enforced per user
- **Bonus Challenge system** — 15 advanced synthesis questions gated behind exam attempt milestones (Pro: 10 attempts, Premium: 5 attempts)
- **Category-level drill-down** — select up to 3 domains for targeted practice; question count options dynamically adjust to available pool
- **Mobile-safe interaction** — touch-optimised, viewport-locked, prevents accidental navigation during timed sessions
- **Score analytics** — per-topic breakdown with improvement targeting after every session
- **Content protection** — session watermarking and content distribution deterrence measures across all quiz pages

---

## Demo Access

This repository references a **limited demo deployment** of the platform.

- Demo users access a 10-question session drawn from difficulty 1–2 questions only
- Full question bank (300+ questions) is not included in the public demo
- Bonus Challenge questions and tier-specific content remain proprietary
- Core session logic, question engine, and dataset are not publicly distributed

---

## Knowledge Domains

| Domain | Questions |
|---|---|
| Air Law & Regulations | 50+ |
| Aerodynamics | 60+ |
| GPS & Navigation | 20+ |
| Human Factors | 30+ |
| Meteorology & Weather | 40+ |
| Aircraft Types & Systems | 10+ |
| Safety & Operations | 10+ |
| Radio Telephony | 10+ |

All questions are original, authored against CAAS ANA 101 and ANR-101 (2026 standards). Not reproduced from official CAAS materials.

---

## Pricing Tiers

| Tier | Price | Questions | Attempts | Access |
|---|---|---|---|---|
| Basic | S$12.80 | 150 | 8 | 30 days |
| Pro | S$19.80 | 300 + Bonus unlock | 15 | 30 days |
| Premium | S$29.80 | 300 + Bonus unlock | Unlimited | 60 days |

One-time payment via Stripe (Card and PayNow supported).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML5 / CSS3 / ES6 — single-file deployment |
| Auth & Database | Supabase (PostgreSQL + JWT) — architecture designed for production integration |
| Payments | Stripe Checkout (Card + PayNow) — architecture designed for production integration |
| Serverless Functions | Vercel (checkout session, webhook handler, access verification) |
| Hosting | Vercel |

---

## Design Approach

The platform is intentionally built as a single-file deployment to maximise portability and minimise infrastructure overhead, while maintaining full control over user flow, session logic, and performance.

This architecture allows rapid iteration and zero-cost static hosting at the current stage, while preserving a clean upgrade path to a full backend-supported architecture — Supabase for auth and persistence, Stripe for payment processing, and Vercel serverless functions for access verification — when the product moves into production.

This trade-off is deliberate: prove the product before building the infrastructure.

---

## Disclaimer

SiDO Academy is an independent study resource and is not affiliated with, endorsed by, or connected to the Civil Aviation Authority of Singapore (CAAS). All mock test results are indicative of preparation level only and do not guarantee success in the official UAPL theory test.

All quiz content and questions are the original work of SiDO Academy. Unauthorised reproduction, distribution, or public sharing of any content is strictly prohibited and protected under applicable copyright and intellectual property laws.

---

## Licence

© 2026 SiDO Academy · Independent Study Resource · All rights reserved.

This repository is published for portfolio and reference purposes. The source code, question bank, and associated content are proprietary. No licence is granted to reproduce, fork, or deploy this codebase.
