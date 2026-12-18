# Rugby OS — Supabase-connected web app

A mobile-first React/Vite app for rugby player readiness, training logs, nutrition guidance, recovery and match statistics.

## 1. Configure Supabase credentials

1. In Supabase, open **Project Settings → API** (or **API Keys**).
2. Copy the **Project URL**.
3. Copy the **publishable key** (`sb_publishable_...`) or legacy `anon` key. Never use the `service_role` or secret key in a browser app.
4. Copy `.env.example` to a new file named `.env` in this project root.
5. Replace the two placeholder values in `.env`.

Example:

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=sb_publishable_your_key
```

## 2. Run locally

Install Node.js 20 or newer, then from this folder:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. On a phone on the same Wi-Fi, use the network URL printed by Vite (or deploy as below).

## 3. Deploy

Push this folder to a private GitHub repository, import it into Vercel or Netlify, and set the two environment variables from `.env` in the hosting dashboard. Build command: `npm run build`; output folder: `dist`.

For Supabase Auth email confirmation, set the deployed app URL in **Authentication → URL Configuration → Site URL** and add any preview/development URLs to Redirect URLs.

## Database

The app expects the `profiles`, `daily_checkins`, `training_logs`, `performance_tests`, and `match_stats` tables created by the SQL setup. Row Level Security should remain enabled. The client only uses the public publishable/anon key; RLS protects user rows.

## Current scope

- Supabase email/password sign-up and sign-in
- Persistent daily readiness check-in (one per user per date)
- Training session logging and history
- Match statistics logging and history
- Mobile navigation and iPhone-friendly layout
- Nutrition and recovery guidance screens

The performance test table is created and ready for a test-entry form in the next iteration. This project is a starter implementation; test authentication, RLS, and deployment in your own Supabase project before relying on it for team-wide use.
