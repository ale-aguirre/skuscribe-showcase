<div align="center">

# SKUscribe

**AI listing generator for Amazon and Etsy sellers.**

[skuscribe.com](https://skuscribe.com) · source private

</div>

---

## What it does

Sellers describe a product and get SEO-ready titles, bullet points and descriptions
formatted for Amazon and Etsy, generated through an LLM pipeline.

Built solo: auth, subscription tiers, Stripe billing, the generation pipeline and the
whole frontend. About 37k lines of TypeScript, deployed and running.

## Engineering notes

- **Structured generation** — each marketplace has hard limits (title length, bullet
  count, forbidden characters). The pipeline validates against those constraints
  before a listing is shown, so output is never rejected by the platform later.
- **Tiered billing** — Stripe subscriptions with usage limits per tier, enforced
  server side rather than in the UI.
- **Multi-tenant data** — per-user isolation through Supabase row level security.

## Stack

| Layer | Tech |
|---|---|
| Frontend | Next.js · TypeScript · Tailwind |
| Backend | Supabase (Postgres, auth, RLS) · Prisma · Node.js |
| AI | LLM prompt pipeline with per-marketplace constraints |
| Payments | Stripe subscriptions |
| Deploy | Vercel |

---

<div align="center">
<sub>Source is private. Happy to walk through the architecture.</sub><br>
<sub><a href="mailto:aguirrealexis.cba@gmail.com">aguirrealexis.cba@gmail.com</a></sub>
</div>
