# Deploying to Vercel (Checklist & Copy/Paste)

This document lists the exact steps and environment variables needed to deploy the project to Vercel.

## 1) Prepare repository
- Commit and push your branch to GitHub/GitLab/Bitbucket.

## 2) Environment variables (set in Vercel Dashboard -> Settings -> Environment Variables)
Add these keys for both `Preview` and `Production` (values are examples — replace with your real secrets):

- `DATABASE_URL` — Postgres connection string from Supabase, single-line. Example:
  `postgresql://postgres:MY_PASSWORD@db.YOURPROJECT.supabase.co:5432/postgres?sslmode=require`
- `DIRECT_URL` — (optional) same pattern if you use `directUrl` with Prisma.
- `CLERK_SECRET_KEY` — Clerk secret key
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` — Clerk publishable key
- `NEXT_PUBLIC_CLERK_SIGN_IN_URL` — e.g. `/sign-in`
- `NEXT_PUBLIC_CLERK_SIGN_UP_URL` — e.g. `/sign-up`
- `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL` — e.g. `/onboarding`
- `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` — e.g. `/onboarding`
- `ARCJET_KEY` — ArcJet key
- `GEMINI_API_KEY` — Google Generative Language (Gemini) key
- `RESEND_API_KEY` — Resend key (if used)

Notes:
- Do NOT commit `.env` to git. Use Vercel to store secrets.
- Ensure `DATABASE_URL` contains `?sslmode=require` if Supabase requires SSL.

## 3) Vercel project settings
- Framework: Next.js (auto-detected)
- Build Command: `pnpm build` (Vercel auto-detects pnpm if `pnpm-lock.yaml` present)
- Install Command: `pnpm install`
- Output directory: leave blank

## 4) Prisma migration on production
After the initial build/deploy, run migrations on production once:

```bash
# Run this on your local machine or CI with `DATABASE_URL` pointed to production DB
npx prisma migrate deploy
```

You can automate this with the included GitHub Action `/.github/workflows/prisma-deploy.yml` that runs `prisma migrate deploy` when a commit is pushed to `main` (make sure repository secrets are set in GitHub).

## 5) Clerk & Google settings
- Clerk: add your Production and Preview domains to allowed redirect URLs and origins.
- Google Cloud: ensure Generative Language API is enabled for the project that owns `GEMINI_API_KEY`.

## 6) Optional: Use Vercel CLI
- Install and login: `npm i -g vercel` then `vercel login`
- Link project (from repo root): `vercel` or `vercel --prod`
- Add env via CLI: `vercel env add DATABASE_URL production` (repeat for others)

---

If you want, I can:
- Prepare these env variable values in a template file (without secrets) in the repo for you to copy.
- Run `vercel --prod` from this environment (I will need a Vercel token and confirmation).
- Configure the GitHub Action to run `prisma migrate deploy` after merges to `main` (already included in this repo).
