# Credex — Verified AI, Cloud & Developer Credits Marketplace

**Live Deployment:** [https://credex-green.vercel.app](https://credex-green.vercel.app)

Credex is a B2B marketplace for discovering, validating, and transferring unused **AI, Cloud, and Developer platform credits** (40–60% typical savings) with pre-payment ownership verification and escrow-coordinated handovers.

---

## Key Capabilities

- **Verified Credit Inventory (`/marketplace`)** — Browse AI, cloud, and devtool credit listings with transparent face value, discount rate, validity window, and transfer path notes.
- **Interactive Savings Calculator** — Real-time burn-rate and discount estimator for engineering teams evaluating credit acquisitions.
- **Seller Intake & Verification (`/sell`)** — Structured onboarding flow validating balance, rate limits, eligibility, and ownership before listing.
- **Trust & Escrow Coordination (`/trust`)** — NDA-first buyer/seller matching and protected handover workflows.

---

## Tech Stack

- **Framework:** Next.js 16 (App Router) & React 19 (`TypeScript 5`)
- **Styling & UI:** Tailwind CSS v4, Lucide Icons
- **Backend & Data:** Supabase (`@supabase/supabase-js`), Zod schema validation
- **AI & Messaging:** Anthropic SDK (`@anthropic-ai/sdk`), Resend transactional email
- **Testing:** Vitest

---

## Local Development

```bash
npm install
npm run dev
```

Open `http://localhost:3000` to view the application locally, or run `npm run build` and `npm run lint` to verify production builds.
