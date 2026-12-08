# Snyprr.ai — Deployment Guide

Complete instructions for setting up, configuring, and deploying this project from scratch.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Prerequisites](#2-prerequisites)
3. [Project Structure](#3-project-structure)
4. [Step 1 — Supabase Setup (Database)](#4-step-1--supabase-setup-database)
5. [Step 2 — Apply Database Migrations](#5-step-2--apply-database-migrations)
6. [Step 3 — Google Gemini AI Key](#6-step-3--google-gemini-ai-key)
7. [Step 4 — Gmail App Password (Email OTP)](#7-step-4--gmail-app-password-email-otp)
8. [Step 5 — Run Locally](#8-step-5--run-locally)
9. [Step 6 — Deploy Backend (Render)](#9-step-6--deploy-backend-render)
10. [Step 7 — Deploy Frontend (Vercel)](#10-step-7--deploy-frontend-vercel)
11. [Step 8 — Supabase Auth Configuration](#11-step-8--supabase-auth-configuration)
12. [Step 9 — Custom Domain (Optional)](#12-step-9--custom-domain-optional)
13. [Step 10 — Verify Everything Works](#13-step-10--verify-everything-works)
14. [Environment Variable Reference](#14-environment-variable-reference)
15. [Troubleshooting](#15-troubleshooting)

---

## 1. Project Overview

**Snyprr.ai** is a trading intelligence and signal platform.

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React 19 + TypeScript + Vite + Tailwind | User interface |
| Backend | Node.js + Express + TypeScript | REST API |
| Database | PostgreSQL via Supabase | All persistent data |
| Auth | Supabase Auth | Signup, login, OTP, password reset |
| AI | Google Gemini API | Trade analysis |
| Email | Gmail (Nodemailer) | OTP delivery, notifications |
| Charts | Lightweight Charts + Binance WebSocket | Live price charts |

The backend (`apps/api`) and frontend (`frontend`) are independent services deployed separately.

---

## 2. Prerequisites

Install these before starting:

- **Node.js 20+** — https://nodejs.org (LTS version)
- **npm 10+** — comes with Node.js
- **Git** — https://git-scm.com

Accounts you need to create (all free):

| Service | URL | Used for |
|---|---|---|
| Supabase | https://supabase.com | Database + Auth |
| Google AI Studio | https://aistudio.google.com | Gemini API key |
| Gmail | https://gmail.com | Email OTP sending |
| Render | https://render.com | Backend hosting |
| Vercel | https://vercel.com | Frontend hosting |

---

## 3. Project Structure

```
snyprr.ai/
├── apps/
│   └── api/                  ← Node.js backend (Express)
│       ├── src/
│       │   ├── routes/       ← API route definitions
│       │   ├── controllers/  ← Request handlers
│       │   ├── services/     ← Business logic
│       │   ├── middleware/   ← Auth, RBAC, error handling
│       │   └── db/           ← Database pool connection
│       ├── tests/            ← Backend test suite (vitest)
│       ├── .env.example      ← Backend env template
│       └── package.json
│
├── frontend/                 ← React frontend (Vite)
│   ├── src/
│   │   ├── features/         ← Page-level components
│   │   ├── components/       ← Shared UI components
│   │   ├── services/         ← API client, data fetching
│   │   └── state/            ← Zustand stores
│   ├── public/               ← Static assets
│   ├── .env.example          ← Frontend env template
│   └── package.json
│
├── supabase/
│   └── migrations/           ← SQL migration files (run in order)
│
└── DEPLOYMENT_GUIDE.md       ← This file
```

---

## 4. Step 1 — Supabase Setup (Database)

Supabase provides the PostgreSQL database AND the authentication system.

### 4.1 Create a Supabase project

1. Go to https://supabase.com and sign up / log in
2. Click **New project**
3. Fill in:
   - **Name**: `snyprr-ai` (or anything you prefer)
   - **Database password**: choose a strong password and **save it** — you need it later
   - **Region**: choose the closest to your users (e.g. `South Asia (Mumbai)` for India)
4. Wait ~2 minutes for provisioning

### 4.2 Get your credentials

Go to your project → **Settings (gear icon)** → **API**

Copy these values — you will need them shortly:

| Value | Where to find it |
|---|---|
| **Project URL** | Labelled "Project URL" — looks like `https://xxxx.supabase.co` |
| **Anon key** | Under "Project API Keys" → `anon public` |
| **Service role key** | Under "Project API Keys" → `service_role` — **keep this secret** |

Go to **Settings** → **Database** → **Connection string** tab → select **URI** → copy both:

| Value | Port |
|---|---|
| **Transaction pooler URL** | 6543 — use this as `DATABASE_URL` |
| **Direct connection URL** | 5432 — use this as `DIRECT_URL` |

Replace `[YOUR-PASSWORD]` in those URLs with the database password you set in step 4.1.

---

## 5. Step 2 — Apply Database Migrations

The database schema lives in `supabase/migrations/`. You must run these SQL files against your Supabase project **in order** before the app will work.

### Method: Supabase SQL Editor (recommended — no CLI needed)

1. Go to your Supabase project → **SQL Editor** (left sidebar)
2. Click **New query**
3. Open each migration file from `supabase/migrations/` in a text editor, copy the contents, paste into the SQL editor, and click **Run**
4. Run them **in this exact order**:

| Order | File |
|---|---|
| 1 | `20260905000000_phase1_rbac_schema.sql` |
| 2 | `20260909000000_extend_trading_signals.sql` |
| 3 | `20261018000000_paper_trading_engine.sql` |
| 4 | `20261018100000_phone_otp.sql` |
| 5 | `20261106000000_14day_free_trial.sql` |
| 6 | `20261106000000_email_verified_activation.sql` |
| 7 | `20261106100000_profiles_bio.sql` |
| 8 | `20261107000000_contact_messages.sql` |
| 9 | `20261107100000_phone_otp_unique_phone.sql` |
| 10 | `20261107200000_trial_15_days.sql` |
| 11 | `20261107300000_phone_10_digits.sql` |
| 12 | `20261115000000_fix_handle_new_user_phone.sql` |

Each run should show **"Success. No rows returned"** (some may show row counts for seed data).

> **Important**: If any migration fails, do not skip it. Fix the error first. Migrations depend on each other.

### After running migrations — seed subscription plans

Run this in the SQL editor to insert the subscription plan data:

```sql
INSERT INTO public.subscription_plans (name, description, price, billing_interval)
VALUES
  ('Free Trial',         'Free 15-day access on signup',           0,       'FREE_TRIAL'),
  ('Standard Monthly',   'Standard plan billed monthly',           999,     'MONTHLY'),
  ('Standard Yearly',    'Standard plan billed yearly',            9999,    'YEARLY'),
  ('Premium Monthly',    'Premium plan billed monthly',            1999,    'MONTHLY'),
  ('Premium Yearly',     'Premium plan billed yearly',             19999,   'YEARLY')
ON CONFLICT DO NOTHING;
```

---

## 6. Step 3 — Google Gemini AI Key

The AI analysis feature requires a Google Gemini API key.

1. Go to https://aistudio.google.com/apikey
2. Sign in with a Google account
3. Click **Create API key**
4. Copy the key (starts with `AIza...` or similar)
5. Keep it — you will add it to the backend environment variables

> Free tier: 60 requests/minute, 1,500 requests/day. Sufficient for development and low-traffic production.

---

## 7. Step 4 — Gmail App Password (Email OTP)

The platform sends OTP codes and password-change verification via Gmail.

### 7.1 Enable 2-Step Verification on the Gmail account

1. Go to https://myaccount.google.com/security
2. Under "How you sign in to Google" → enable **2-Step Verification**

### 7.2 Generate an App Password

1. Same security page → scroll to **App passwords** (only visible after 2FA is on)
2. Click App passwords → choose **Mail** → **Other** → name it `Snyprr`
3. Google generates a 16-character password like `xxxx xxxx xxxx xxxx`
4. Copy it — you will add it to the backend env as `GMAIL_APP_PASSWORD`
   - Spaces are fine — the code strips them automatically

> If you don't set up Gmail, the app still works. OTP codes will appear in the backend logs during development (console fallback). Users just won't receive emails.

---

## 8. Step 5 — Run Locally

### 8.1 Install dependencies

Open a terminal in the project root:

```bash
# Install backend dependencies
cd apps/api
npm install

# Install frontend dependencies
cd ../../frontend
npm install
```

### 8.2 Configure backend environment

```bash
cd apps/api
cp .env.example .env
```

Open `apps/api/.env` and fill in every value:

```env
PORT=4000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173

SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

DATABASE_URL=postgresql://postgres.your-ref:your-password@aws-0-region.pooler.supabase.com:6543/postgres?pgbouncer=true
DIRECT_URL=postgresql://postgres.your-ref:your-password@aws-0-region.pooler.supabase.com:5432/postgres

GEMINI_API_KEY=your-gemini-key

# Optional — required for email OTP delivery
GMAIL_USER=your-gmail@gmail.com
GMAIL_APP_PASSWORD=xxxx xxxx xxxx xxxx
```

### 8.3 Configure frontend environment

```bash
cd frontend
cp .env.example .env
```

Open `frontend/.env` and fill in:

```env
VITE_API_BASE_URL=http://localhost:4000
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_GOCHARTING_LICENSE_KEY=demo-550e8400-e29b-41d4-a716-446655440000
```

### 8.4 Start the backend

```bash
cd apps/api
npm run dev
```

Expected output:
```
====================================================
🚀 Snyprr.ai API running on port 4000
📊 Health Check: http://localhost:4000/health
====================================================
```

Verify: open http://localhost:4000/health in your browser — should return `{"status":"ok"}`.

### 8.5 Start the frontend

In a second terminal:

```bash
cd frontend
npm run dev
```

Expected output:
```
  VITE ready in 500ms
  ➜  Local:   http://localhost:5173/
```

Open http://localhost:5173 in your browser.

### 8.6 Run tests (optional)

```bash
# Backend tests (39 tests)
cd apps/api
npm run test

# Frontend build verification
cd frontend
npm run build
```

---

## 9. Step 6 — Deploy Backend (Render)

Render hosts the Node.js API. Free tier is available.

### 9.1 Create a Render account

https://render.com — sign up with GitHub is easiest.

### 9.2 Create a Web Service

1. Render dashboard → **New** → **Web Service**
2. Connect your GitHub repository (push the code to GitHub first if you haven't)
3. Configure:

| Setting | Value |
|---|---|
| **Name** | `snyprr-api` (or anything) |
| **Root Directory** | `apps/api` |
| **Runtime** | `Node` |
| **Build Command** | `npm install` |
| **Start Command** | `npx tsx src/server.ts` |
| **Instance Type** | Free (or Starter for better performance) |

### 9.3 Add environment variables

In Render → your service → **Environment** tab, add every variable:

| Key | Value |
|---|---|
| `NODE_ENV` | `production` |
| `PORT` | `10000` |
| `FRONTEND_URL` | Your Vercel frontend URL (e.g. `https://www.snyprr.in`) |
| `SUPABASE_URL` | Your Supabase project URL |
| `SUPABASE_ANON_KEY` | Your Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Your Supabase service role key |
| `DATABASE_URL` | Your transaction pooler URL |
| `GEMINI_API_KEY` | Your Gemini API key |
| `GMAIL_USER` | Your Gmail address (optional) |
| `GMAIL_APP_PASSWORD` | Your Gmail app password (optional) |

4. Click **Deploy**. First deploy takes ~3 minutes.

### 9.4 Verify the backend is live

Visit `https://your-render-url.onrender.com/health` — should return `{"status":"ok"}`.

> Note your Render URL — you will need it for the frontend's `VITE_API_BASE_URL`.

---

## 10. Step 7 — Deploy Frontend (Vercel)

Vercel hosts the React frontend. Free tier is available.

### 10.1 Create a Vercel account

https://vercel.com — sign up with GitHub.

### 10.2 Import the project

1. Vercel dashboard → **Add New** → **Project**
2. Import your GitHub repository
3. Configure:

| Setting | Value |
|---|---|
| **Root Directory** | `frontend` |
| **Framework Preset** | `Vite` |
| **Build Command** | `npm run build` |
| **Output Directory** | `dist` |
| **Install Command** | `npm install` |

### 10.3 Add environment variables

In Vercel → project → **Settings** → **Environment Variables**, add:

| Key | Value |
|---|---|
| `VITE_API_BASE_URL` | Your Render backend URL e.g. `https://snyprr-api.onrender.com` |
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Your Supabase anon key |
| `VITE_GOCHARTING_LICENSE_KEY` | `demo-550e8400-e29b-41d4-a716-446655440000` |

4. Click **Deploy**.

### 10.4 Note your Vercel URL

After deploy, Vercel gives you a URL like `https://snyprr-ai.vercel.app`.
Go back to Render and update `FRONTEND_URL` to this URL, then redeploy the backend.

---

## 11. Step 8 — Supabase Auth Configuration

**This step is required for password reset and email OTP to work correctly.**

Go to your Supabase project → **Authentication** → **URL Configuration**:

### 11.1 Site URL

Set to your production frontend URL:
```
https://www.yourdomain.com
```

### 11.2 Redirect URLs

Add all of these (one per line):
```
https://www.yourdomain.com/reset-password
https://yourdomain.com/reset-password
http://localhost:5173/reset-password
```

### 11.3 Email OTP Settings

Go to **Authentication** → **Providers** → **Email**:

- **Enable Email provider**: ON
- **Confirm email**: ON (required — users must verify email before accessing the app)
- **Secure email change**: ON (recommended)

### 11.4 Custom SMTP (Optional — for branded emails)

If you want OTP and reset emails to come from your own domain instead of Supabase's default sender:

Go to **Authentication** → **SMTP Settings**:
- Enable Custom SMTP: ON
- Host: `smtp.gmail.com`
- Port: `587`
- Username: your Gmail address
- Password: your Gmail App Password
- Sender email: your Gmail address
- Sender name: `Snyprr.ai`

---

## 12. Step 9 — Custom Domain (Optional)

If you have a domain (e.g. `snyprr.in`), connect it to Vercel.

### 12.1 Add domain in Vercel

1. Vercel → project → **Settings** → **Domains**
2. Add `yourdomain.com` and `www.yourdomain.com`
3. Vercel shows you the exact DNS records to add

### 12.2 Add DNS records at your registrar

Add these records in your domain registrar's DNS panel:

| Type | Name | Value |
|---|---|---|
| A | `@` | Vercel IP (shown in Vercel dashboard) |
| CNAME | `www` | Vercel CNAME (shown in Vercel dashboard — looks like `xxxx.vercel-dns.com`) |

DNS propagation takes 5–30 minutes. Vercel issues SSL automatically once DNS resolves.

### 12.3 Update environment variables

After the domain is live, update:
- Render: `FRONTEND_URL` → `https://www.yourdomain.com`
- Vercel: `VITE_API_BASE_URL` → your Render URL (unchanged)
- Supabase: Site URL + Redirect URLs (Step 8 above)

---

## 13. Step 10 — Verify Everything Works

Run through this checklist after deployment:

### Backend
- [ ] `GET /health` returns `{"status":"ok"}`
- [ ] `GET /health/db` returns `{"status":"healthy"}` with Supabase connected

### Auth flow
- [ ] Sign up with a new email → OTP arrives in inbox
- [ ] Enter OTP → account activated, redirected to dashboard
- [ ] Log out → log back in
- [ ] Forgot password → reset email arrives → new password works

### Core features
- [ ] Live chart loads with price data
- [ ] AI Analysis button returns analysis (not an error)
- [ ] Paper trading page loads and shows wallet balance
- [ ] Admin dashboard accessible with admin account

### Create an admin account

After signing up normally, run this in the Supabase SQL Editor to promote your account to admin:

```sql
-- Replace the email with your admin account email
UPDATE public.user_roles
SET role_id = (SELECT id FROM public.roles WHERE name = 'admin')
WHERE user_id = (
  SELECT id FROM auth.users WHERE email = 'your-admin@email.com'
);
```

### Create a trader account

```sql
-- Replace the email with the trader's account email
UPDATE public.user_roles
SET role_id = (SELECT id FROM public.roles WHERE name = 'trader')
WHERE user_id = (
  SELECT id FROM auth.users WHERE email = 'trader@email.com'
);

-- Then insert their trader profile
INSERT INTO public.trader_profiles (user_id, display_name, bio, is_active)
VALUES (
  (SELECT id FROM auth.users WHERE email = 'trader@email.com'),
  'Trader Display Name',
  'Trader bio here',
  true
);
```

---

## 14. Environment Variable Reference

### Backend (`apps/api/.env`)

| Variable | Required | Description |
|---|---|---|
| `PORT` | Yes | Server port. Use `4000` locally, `10000` on Render |
| `NODE_ENV` | Yes | `development` or `production` |
| `FRONTEND_URL` | Yes | Frontend origin for CORS. Must match exactly |
| `SUPABASE_URL` | Yes | Your Supabase project URL |
| `SUPABASE_ANON_KEY` | Yes | Supabase public anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Supabase service role key — **never expose this** |
| `DATABASE_URL` | Yes | PostgreSQL transaction pooler connection string (port 6543) |
| `DIRECT_URL` | No | Direct connection (port 5432) — only needed for migrations |
| `GEMINI_API_KEY` | Yes | Google Gemini API key for AI analysis |
| `GMAIL_USER` | No | Gmail address for sending OTP emails |
| `GMAIL_APP_PASSWORD` | No | Gmail App Password (16-char, spaces ok) |

### Frontend (`frontend/.env`)

| Variable | Required | Description |
|---|---|---|
| `VITE_API_BASE_URL` | Yes | Backend API URL. `http://localhost:4000` locally |
| `VITE_SUPABASE_URL` | Yes | Supabase project URL (same as backend) |
| `VITE_SUPABASE_ANON_KEY` | Yes | Supabase anon key (same as backend) |
| `VITE_GOCHARTING_LICENSE_KEY` | No | GoCharting SDK key. Demo key works for development |

> All `VITE_` variables are bundled into the frontend JavaScript and **visible to users**. Never put secret keys here.

---

## 15. Troubleshooting

### "Database error saving new user" on signup
The `handle_new_user` trigger failed. Run migration `20261115000000_fix_handle_new_user_phone.sql` in Supabase SQL Editor.

### "Something went wrong sending the reset email" (429)
Supabase rate limit hit. Wait 60 minutes. Increase the email rate limit in Supabase → Authentication → Rate Limits.

### "Link Expired or Invalid" on the reset password page
The reset redirect URL is not in the Supabase allowlist. Add `https://www.yourdomain.com/reset-password` to Supabase → Authentication → URL Configuration → Redirect URLs.

### CORS errors in the browser console
The `FRONTEND_URL` in the backend does not match the frontend origin exactly. Update it in Render environment variables and redeploy.

### AI analysis returns an error
Check that `GEMINI_API_KEY` is set in the backend environment. Test with `GET /health/db`.

### Backend on Render goes to sleep (free tier)
Render's free tier spins down after 15 minutes of inactivity. The first request after sleep takes ~30 seconds. Upgrade to Starter ($7/month) to keep it always-on. Alternatively, use a free uptime monitor like UptimeRobot to ping `/health` every 5 minutes.

### OTP email not arriving
1. Check spam/junk folder first
2. If `GMAIL_USER` / `GMAIL_APP_PASSWORD` are not set, OTP codes appear only in the backend logs
3. Verify Gmail 2FA is enabled and the App Password is correct (16 chars, no spaces required — the code strips them)
4. Check Render logs: Render dashboard → your service → Logs

### "Mobile number already registered" on signup
A previous signup attempt with that phone number left a partial record. Run in Supabase SQL Editor:
```sql
DELETE FROM public.profiles
WHERE phone = '0000000000'  -- replace with the actual phone number
AND account_status = 'PENDING_VERIFICATION';
```

---

## Notes for the development team

- **No real-money trading** — this is a signal and analysis platform. No exchange integrations or order execution.
- **AI is advisory only** — Gemini provides commentary on trader-uploaded setups. It does not make trading decisions.
- **Signals are immutable** — published signals are never deleted. Status changes create audit logs.
- **Paper trading** — the paper trading feature uses a simulated $10,000 wallet with no real funds involved.
- **Subscription tiers** — Free Trial (15 days), Standard, Premium. Plans are stored in `public.subscription_plans`. Payment processing is not implemented in V1.

---

*Snyprr.ai — For educational and informational purposes only. Not financial advice.*
