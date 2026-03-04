# Mercury GP Calculator

Internal tool for sales reps to estimate 90-day gross profit based on customer usage.

## Rates
All GP rates sourced from the Mercury 2026 Custom Deal Calculator. Treasury fee tiers from support.mercury.com. Subscription pricing from mercury.com/pricing.

## Deploy to Vercel (one-time setup)

1. Push this repo to GitHub
2. Go to vercel.com → "Add New Project" → import your repo
3. Leave all settings as default → click **Deploy**
4. Done — Vercel gives you a URL instantly

## Update rates later

All rates live in the `R` object and tier arrays at the top of `src/App.jsx`. Edit those values and push to GitHub — Vercel redeploys automatically.

## Local dev

```bash
npm install
npm run dev
```
