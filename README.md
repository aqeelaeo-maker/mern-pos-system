# POS - Point of Sale

A responsive web-based Point of Sale application built with **Next.js 15**, featuring customers, vendors, products, sales records, reports, and receipt printing (thermal + full page).

## Features

- **Dashboard** – KPIs, monthly revenue/profit, sales trend chart, recent sales
- **Customers** – CRUD; link customers to sales
- **Vendors** – CRUD; link vendors to products
- **Products** – CRUD with cost/sell price, stock, optional vendor
- **POS / Sales** – Cart-based sales with optional customer, discount, tax, payment mode
- **Reports**
  - Weekly / Monthly / Annual sales and profit–loss
  - Customer-wise sales
  - Vendor-wise products
- **Receipts** – Thermal (80mm) and full-page receipt print views

## Tech stack

- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS
- Prisma + PostgreSQL (Neon for free hosting)
- Recharts (dashboard)
- Lucide React (icons)

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Set up the database (use a [Neon](https://neon.tech) free PostgreSQL URL in `.env` as `DATABASE_URL`):

   ```bash
   cp .env.example .env
   # Edit .env and set DATABASE_URL to your Neon (or other Postgres) connection string
   npx prisma db push
   ```

3. Run the dev server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000). The app redirects to `/dashboard`.

## Scripts

- `npm run dev` – Start dev server (Turbopack)
- `npm run build` – Production build
- `npm run start` – Start production server
- `npm run lint` – Run ESLint
- `npm run db:generate` – Generate Prisma client
- `npm run db:push` – Push schema to PostgreSQL

## Deploy (make it live)

See **[DEPLOYMENT.md](./DEPLOYMENT.md)** for step-by-step instructions to deploy on **Vercel** with a **Neon** database and get a public URL.

## Receipts

- **Thermal**: Opens a new window with 80mm-width layout; use the browser Print dialog (e.g. “Save as PDF” or a thermal printer).
- **Full page**: Opens a new window with A4-style layout for standard printers.

Both use the browser’s print dialog (Ctrl+P / Cmd+P).
