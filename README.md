# HomeAssist — Automated Home Service Platform

**HomeAssist** is an automated smart home service platform built with Next.js, TypeScript, Tailwind CSS, and MongoDB. It connects homeowners with verified local technicians in seconds using multi-variable matching (proximity, rating, pricing, and response speed), conflict-free arrival windows, and dedicated portals for **Customers**, **Service Providers**, and **Admins**.

---

## Key Features

### Automated Dispatch & Instant Booking (`/`)
- **Smart Service Request Form**: Select a service category, enter location, choose **Standard** or **Emergency** dispatch, pick a scheduled date and arrival window, attach problem photos, and run the automated matching engine.
- **Live Top-Match Preview**: Displays the highest-scoring technician with match percentage, rating, distance, and estimated charge before locking the slot.
- **Searchable Service Catalog**: Browse categories including Appliance & Gadget Repair, Plumbing Services, Electrical Systems, Deep Cleaning & Pest Control, Home Care & Carpentry, Relocation & Shifting, On-Demand Car Care, and At-Home Personal Care.

### Role-Based Authentication (`/login`, `/signup`)
- Separate **Customer** and **Service Provider** portals with registration and sign-in flows backed by Next.js API routes (`/api/auth/login`, `/api/auth/signup`), `bcryptjs` password hashing, and Mongoose models.

### Customer Portal (`/dashboard`, `/dashboard/history`)
- KPI overview of active, completed, and cancelled requests plus default payment preferences.
- Interactive active request status stepper, new service booking modal, and detailed service order history with invoices.

### Provider Dispatch Portal (`/provider`, `/provider/earnings`)
- Online/dispatch availability toggle for technicians.
- Incoming job queue with **Accept / Reject** actions and **double-booking prevention** across locked time slots.
- Active job management and earnings & payouts tracking.

### Admin Control Center (`/admin/control`, `/admin/verification`, `/admin/tickets`)
- Platform-wide operations metrics (users, active providers, pending verifications, open tickets).
- Provider KYC verification review (`Approve` / `Reject`) and help-desk dispute management.

### 24/7 Help & Support Desk (`/support`)
- Searchable FAQ, categorized support topics, interactive ticket submission (`/api/tickets`), and emergency contact channels.

---

## Tech Stack

- **Framework**: Next.js 16 (App Router, Turbopack), React 19, TypeScript 5
- **Styling & UI**: Tailwind CSS v4, Lucide React, Framer Motion / Motion, SweetAlert2
- **Database & Auth**: MongoDB, Mongoose, bcryptjs
- **Package Manager**: pnpm (`11.22.0`)

---

## Project Structure

```text
├── app/
│   ├── page.tsx                  # Landing page, dispatch widget & service catalog
│   ├── login/ & signup/          # Role-based authentication pages
│   ├── dashboard/                # Customer dashboard & order history
│   ├── provider/                 # Provider dispatch & earnings portals
│   ├── admin/                    # Admin control, verification & ticket management
│   ├── support/                  # Customer help desk & FAQ
│   └── api/                      # Route handlers (auth, bookings, match-provider, tickets)
├── components/                   # Reusable UI, auth, booking, dashboard & support components
├── models/                       # Mongoose schemas (User, Provider, ServiceRequest, Ticket)
├── lib/                          # MongoDB connection helpers, site data & utilities
├── data/                         # Seed & mock datasets for UI workflows
└── types/                        # Shared TypeScript interfaces
```

---

## Getting Started

### 1. Install Dependencies
```bash
pnpm install
```

### 2. Configure Environment Variables (Optional for UI / Required for DB APIs)
Create a `.env.local` file in the project root to connect MongoDB-backed API routes (auth, bookings, and support tickets):
```env
MONGODB_URI=your_mongodb_connection_string
```

### 3. Run the Development Server
```bash
pnpm dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts
- `pnpm dev` — Start the Next.js development server
- `pnpm build` — Build the production bundle
- `pnpm start` — Start the production server
- `pnpm lint` — Run ESLint
