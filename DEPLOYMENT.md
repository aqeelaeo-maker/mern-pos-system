# Deploy POS App (Make It Live)

Deploy with **GitHub** → **Vercel** → **Neon** (all free tiers).

---

## 1. Push your code to GitHub

**A. Create a new repo on GitHub**

1. Go to [github.com](https://github.com) and sign in.
2. Click **+** (top right) → **New repository**.
3. Name it (e.g. `pos-app`), leave it **Public**, do **not** add README/license.
4. Click **Create repository**.
5. Copy the repo URL (e.g. `https://github.com/YOUR_USERNAME/pos-app.git`).

**B. Push this project from your machine**

In your project folder (where `package.json` is), run:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Replace `YOUR_USERNAME/YOUR_REPO` with your GitHub username and repo name (e.g. `myuser/pos-app`).

---

## 2. Create a free Neon database

1. Go to [neon.tech](https://neon.tech) and sign up (free).
2. Create a new project (e.g. `pos-app`).
3. In the dashboard, open **Connection details** and copy the **connection string** (URI).  
   It looks like:  
   `postgresql://user:password@ep-xxx.region.aws.neon.tech/neondb?sslmode=require`
4. Keep this URL; you’ll add it to Vercel in the next step.

---

## 3. Deploy on Vercel (using GitHub)

1. Go to [vercel.com](https://vercel.com) and sign in with **GitHub** (Authorize if asked).
2. Click **Add New…** → **Project**.
3. Under **Import Git Repository**, select your **GitHub** repo (e.g. `pos-app`). If you don’t see it, click **Adjust GitHub App Permissions** and grant access to the repo.
4. **Configure project:**
   - **Framework Preset:** Next.js (auto-detected).
   - **Root Directory:** leave as `.`
   - **Build Command:** `prisma generate && next build` (or leave default if your `package.json` already has this in `"build"`).
   - **Environment variables:** add:
     - **Name:** `DATABASE_URL`  
     - **Value:** paste the Neon connection string from step 2.
5. Click **Deploy**.
6. Wait for the build to finish. Vercel will give you a URL like `https://your-project.vercel.app`.

---

## 4. Apply database schema (first time only)

Your app uses PostgreSQL and Prisma. Apply the schema to the Neon database once:

**Option A – From your machine (recommended)**

```bash
# In the project folder, with DATABASE_URL set to your Neon URL
npx prisma db push
```

To set the URL only for this command (Windows PowerShell):

```powershell
$env:DATABASE_URL="postgresql://user:password@ep-xxx.region.aws.neon.tech/neondb?sslmode=require"
npx prisma db push
```

**Option B – From Vercel**

1. In the Vercel project, go to **Settings** → **Environment Variables**.
2. Ensure `DATABASE_URL` is set for Production (and Preview if you want).
3. In **Deployments**, open the latest deployment → **Building** and check the build logs.  
   If your build runs `prisma generate`, that’s enough for the app to run.  
   You still need to run `prisma db push` once (from your machine with `DATABASE_URL` set, as in Option A) so the tables exist in Neon.

---

## 5. Open your live app

1. Open the Vercel deployment URL (e.g. `https://your-project.vercel.app`).
2. Go to **Settings** in the app and set your company name, address, and contact number.
3. Start adding customers, vendors, products, and sales.

---

## Summary

| Step | What you did |
|------|------------------|
| 1 | Code on GitHub |
| 2 | Neon PostgreSQL database + connection string |
| 3 | Vercel project linked to repo + `DATABASE_URL` set |
| 4 | Run `prisma db push` once so the DB has tables |
| 5 | Use the live URL and configure Settings |

---

## Optional: Custom domain

In the Vercel project: **Settings** → **Domains** → add your domain and follow the DNS instructions.

---

## Local development after switching to PostgreSQL

The app now uses **PostgreSQL** (no SQLite). For local dev:

1. Use the same Neon connection string (or create a second Neon project for dev).
2. In the project root, copy `.env.example` to `.env` and set:
   ```env
   DATABASE_URL="postgresql://..."
   ```
3. Run:
   ```bash
   npx prisma db push
   npm run dev
   ```

Your app will be live at the Vercel URL and use the same Neon database (or a separate one if you prefer).
