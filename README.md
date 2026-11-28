# TableTap (DineSmart Hospitality OS)

An end-to-end **QR Table Ordering, Kitchen Display System (KDS), Waiter Android APK, Real-Time Billing, and AI Operations Platform** built for restaurants and hospitality venues.

TableTap connects diners, kitchen chefs, floor waitstaff, and managers on a unified real-time stream backed by **React 19**, **TypeScript**, **Supabase (PostgreSQL)**, **Capacitor Android**, **Groq LLM RAG**, and **scikit-learn**.

---

## Table of Contents

- [Platform Overview & End-to-End Flow](#platform-overview--end-to-end-flow)
- [Core Modules & Features](#core-modules--features)
  - [1. Customer Dining & QR Settlement](#1-customer-dining--qr-settlement)
  - [2. Waiter Console & Native Android APK](#2-waiter-console--native-android-apk)
  - [3. Kitchen Display System (KDS)](#3-kitchen-display-system-kds)
  - [4. Admin Management Dashboard](#4-admin-management-dashboard)
  - [5. Bhakasura AI Operations Copilot & RAG](#5-bhakasura-ai-operations-copilot--rag)
  - [6. Machine Learning Analytics Pipeline](#6-machine-learning-analytics-pipeline)
  - [7. Payment REST API Server](#7-payment-rest-api-server)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Clone & Install Dependencies](#1-clone--install-dependencies)
  - [2. Database Setup (Supabase)](#2-database-setup-supabase)
  - [3. Environment Variables](#3-environment-variables)
  - [4. Run Locally](#4-run-locally)
- [Building the Waiter Android APK](#building-the-waiter-android-apk)
- [Deployment & CI/CD](#deployment--cicd)

---

## Platform Overview & End-to-End Flow

```text
  [Customer scans Table QR] (/table/:tableId?token=...)
             │
             ├──► Browse 120-dish menu, customize items, apply coupons, & place order
             │
             ▼
  [Kitchen Display System] (/kitchen)
             │
             ├──► Auto-splits orders into Food Tab & Ready-Made / Non-Food Tab
             ├──► Chefs expand item customizations & advance prep status
             └──► Marks "Ready to Serve" ──► appears on Waiter Board
             │
             ▼
  [Waiter Web / Android APK] (/waiter or TableTap_Waiter.apk)
             │
             ├──► Accepts service calls, food delivery tasks, & bill requests
             └──► Opens Payment Terminal on table bill request:
                    ├── [Collect Money] ──► Cash tendered & change calc ──► Paid
                    └── [Show QR] ───────► Unique 5-min Bill QR (/pay/:orderId)
                                                  │
                                                  ▼
                                   Customer scans & taps "Confirm Payment"
                                                  │
                                                  ▼
                         All Views Sync to PAID + Table Session Unlocked
                         (Customer View • Waiter APK • Admin Dashboard)
```

---

## Core Modules & Features

### 1. Customer Dining & QR Settlement
*Routes: `/`, `/table/:tableId`, `/pay/:orderId`, `/bill-pay/:orderId`*

- **QR Entry & Scanner (`ScanQrLanding.tsx`)**: Camera-based and image-upload QR scanning powered by `html5-qrcode`, plus a showcase carousel and table status overview.
- **Single-Session Table Lock**: Validates each table's rotating `qr_token` and claims a device lock (`claimTableSession`) to prevent unauthorized outside devices from placing orders on an occupied table.
- **Rich Menu Catalog (`menu.ts`)**: **120 dishes** across **8 categories** (`Breakfast`, `Soups`, `Starters`, `Main Course`, `Combos`, `Breads`, `Desserts`, `Beverages` — 15 items per category) with Veg/Non-Veg filtering, allergen warnings, calorie details, and live daily stock limits.
- **Smart Customizations (`DishDetailModal.tsx`)**: Category-aware cooking instructions (e.g., spice level, crispiness, toppings) and free-text chef notes.
- **ML-Powered Recommendations (`mlService.ts`)**: Highlights *"Best in Hotel"* dishes, time-of-day meal picks, and *"Frequently Ordered Together"* pairings inside the cart.
- **Live 5-Stage Order Tracker (`OrdersScreen.tsx`)**: Real-time timeline (`Confirmed → Preparing → Cooking → Ready to Serve → Delivered`) with timestamped item tracking and multi-order table consolidation.
- **Waiter Paging (`CallWaiterModal.tsx`)**: One-tap table requests for *Water*, *Cutlery*, *Tissue*, *Call Waiter*, and *Request Bill* (with duplicate bill-request prevention).
- **Total-Bill Checkout & Tipping (`CheckoutOverlay.tsx`)**:
  - Coupons & Loyalty redemption (`WELCOME50`, `SAVE20`, `LOYA100`) and 5% GST calculation.
  - **Single-Bill Waiter Tip**: Waiter tip selection (`No Tip`, `₹30`, `₹50`, `₹100`, or `Custom`) is applied once at final table checkout rather than per dish.
  - Real-time status progression from *Requested* → *Waiter Coming to Table* → *Payment Successful*.
- **Self-Serve QR Payment Page (`BillPaymentLanding.tsx`)**: Opened when scanning a waiter's dynamic Bill QR (`/pay/:orderId?table=...&amount=...`). Shows the itemized bill summary and lets the customer confirm payment in a single tap without external payment-gateway keys.
- **Post-Meal Feedback (`FeedbackModal.tsx`)**: One-time rating per delivered order across Food, Service, and Ambience plus written comments.

---

### 2. Waiter Console & Native Android APK
*Web Route: `/waiter` · Android App ID: `com.dinesmart.app` (`TableTap_Waiter`)*

- **Dedicated Waiter APK**: Built with **Capacitor 8** (`@capacitor/android`). When running inside the native Android container (`Capacitor.isNativePlatform()`), `App.tsx` strictly isolates the app to `WaiterModule` for floor staff.
- **Staff Authentication & Profile**: Login via registered Employee ID and password with a 30-minute inactivity timeout, table routing assignment, and editable profile photos (with client-side compression).
- **Live Task Board (`All`, `Pending`, `Accepted`)**:
  - Displays incoming kitchen-ready food pickups, guest assistance calls, and bill collection requests.
  - Multi-waiter **"Accept Task / Accept Payment Request"** locking so other waiters immediately see a request is claimed.
- **Built-In Payment Terminal (`WaiterPaymentTerminal.tsx`)** — zero external gateway dependencies:
  - **Collect Money**: Accepts cash/direct payment with quick-tender presets, automatic change-to-return calculation, and 1-tap settlement confirmation.
  - **Show QR**: Generates a unique high-contrast QR code encoding `/pay/:orderId?table=...&amount=...` with a 5-minute countdown timer, *Regenerate* action, link copy, and live polling + audio chime when the customer completes payment.
  - **Auto-Release Table**: Automatically completes pending bill requests and unlocks the table session upon settlement.
- **Floor Table Status & Tip Earnings**: View active tables, manually unlock stuck table sessions, and review cumulative, today's, monthly, and day-by-day waiter tip history.

---

### 3. Kitchen Display System (KDS)
*Route: `/kitchen`*

- **Dual-Station Auto-Splitting (`KitchenDashboard.tsx`)**: Automatically separates incoming orders into **Food Tab** and **Ready-Made / Non-Food Tab** tickets (`water`, `coffee`, `tea`, `soft drinks`, `desserts`, etc.), ordered strictly FIFO with elapsed-time badges, 15+ minute overdue alerts, and a **Maximize Board / Restore View** full-screen toggle.
- **Audio Kitchen Alerts**: Web Audio API notification chimes when new confirmed orders enter the queue.
- **Persistent Expandable Order Customizations**:
  - Every ticket includes a *View Customizations / Collapse Customizations* toggle.
  - Highlights in amber when an item contains special instructions or guest notes, and stays neutral when standard preparation applies.
  - Expansion state is tracked per card ID at the parent dashboard level so open cards **stay open** across 3-second live polling refreshes and 10-second clock ticks until manually collapsed.
- **Today's Menu Availability Controls**: Switch dishes between *Unlimited* and *Fixed Daily Limit* with live remaining stock updates reflected on the customer menu.
- **Customer Reviews using NLP (`nlpSentiment.ts`)**: Aspect-based NLP sentiment analysis categorizing guest feedback (*Positive / Neutral / Negative* across Food, Service, and Speed) and surfacing critical kitchen alerts.

---

### 4. Admin Management Dashboard
*Route: `/admin` (Protected by Admin Login with 5-minute inactivity auto-logout)*

- **Operations Overview**: Live revenue, order volume, Average Order Value (AOV), area revenue trends, and table occupancy distribution.
- **Menu Catalog Management**: Create, edit, toggle availability, and delete menu items across all 8 categories.
- **QR Code Manager**: Initialize Tables `1–12` or add custom tables, rotate encrypted table `qr_token`s, preview/download printable QR codes, and release active sessions.
- **Waiter Management**:
  - Add, edit, and onboard waiters in dense **Table** or **Card Grid** views with shift assignments, table routing, attendance, and performance metrics.
  - Direct **`Download Waiter APK (Latest)`** button serving `/downloads/TableTap_Waiter.apk` for quick installation onto floor Android phones.
- **Loyalty Programs & Promotions Builder**: Configure points-per-₹100 earning rules, Silver/Gold tier thresholds, and promotional campaign coupons.
- **Accurate Revenue Reporting (`AccurateRevenueReport.tsx`)**: Calculates settled revenue in `Asia/Kolkata` timezone across *Today*, *This Week*, *This Month*, and *Custom Date Ranges* with Cash vs. QR/UPI channel reconciliation.
- **Reports & Export (`reportGenerator.ts`)**: Export daily/weekly/custom accounting summaries and item sales breakdowns to formatted **PDF** (`jsPDF` + `jspdf-autotable`) and styled **Excel** (`.xlsx` via `xlsx-js-style`).
- **Reviews Sentiment, Settings & Security Audit Logs**: Inspect customer sentiment breakdowns, edit restaurant GST/profile configuration, and search or CSV-export immutable activity logs.

---

### 5. Bhakasura AI Operations Copilot & RAG
*Components: `BhakasuraChatBot.tsx`, `groq.ts`, `src/services/rag/`*

- **Hybrid RAG + Tool Calling Architecture**: Combines Groq LLM inference (`openai/gpt-oss-120b` & `openai/gpt-oss-20b` fallback chain) with live parameterized tool calls (`liveTools.ts`) and verified restaurant knowledge (`knowledgeBase.ts`).
- **Guarded Read-Only Analytics SQL Proxy**: Supports read-only PostgreSQL queries via Vite dev middleware (`/api/analytics-sql` → Supabase RPC `execute_readonly_sql`) locked down with the `chatbot_ro` PostgreSQL role, column-level grants (excluding `staff.password`), AST parsing (`pgsql-ast-parser`), and a 10-second timeout.
- **Executive Consulting Mode**: Beyond database lookups (sales, food cost %, RevPASH, top/bottom sellers, low stock, SLA prep times), acts as a hospitality operations advisor for holiday/festival prep, staffing plans, and menu engineering.
- **Chat UX**: Streaming/structured card formatting, prompt-injection security guards, collapsible SQL provenance blocks, copy-to-clipboard, and browser Text-to-Speech readout.

---

### 6. Machine Learning Analytics Pipeline
*Scripts: `dinesmart/generate_1year_dataset.py`, `dinesmart/train_models.py`, `dinesmart/enrich_ml.py`*

- **1-Year Operational Dataset**: Generates **23,708** synthetic order records and daily aggregates in `dinesmart/ml_dataset/` spanning Indian meal sessions, weekends, and holidays.
- **Trained Predictive Models (`ml_insights.json`)**:
  - **Preparation Time Predictor**: `RandomForestRegressor` predicting kitchen prep duration based on queue length, base prep time, item count, hour of day, and guest count (`R² = 0.957`, `MAE = 1.27 min`).
  - **Composite "Best in Hotel" Scoring**: Ranks menu items using weighted guest ratings, log-scaled order popularity, and prep-delay penalties.
  - **Market Basket Association Rules**: Computes co-order confidence scores to drive real-time cart pairing suggestions.

---

### 7. Payment REST API Server
*Entry point: `dinesmart/backend/server.js`*

A lightweight Node.js HTTP service managing bill state transitions (`OPEN → PAYMENT_REQUESTED → ACCEPTED → PAID`):

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Service health check and endpoint discovery |
| `POST` | `/orders/:id/request-payment` | Transitions order state to `PAYMENT_REQUESTED` |
| `POST` | `/orders/:id/accept-payment` | Locks request under accepting waiter (`ACCEPTED`) |
| `POST` | `/orders/:id/generate-upi-qr` | Generates dynamic payment URL payload with 5-minute expiry |
| `POST` | `/orders/:id/pay-cash` | Marks order `PAID` via cash and computes change to return |
| `POST` | `/webhooks/payment` | Handles callback settlement confirmation (`PAID`) |
| `GET` | `/orders/:id/status` | Live polling endpoint returning current bill state |

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend Web** | React 19, TypeScript 6, Vite 8, Tailwind CSS v4, React Router 7, Lucide React, Recharts 3 |
| **Mobile (Waiter APK)** | Capacitor 8 (`@capacitor/core`, `@capacitor/android`), Gradle (Java 17 compatibility, Android SDK 24–36) |
| **Database & Persistence** | Supabase (`@supabase/supabase-js` v2) with PostgreSQL RLS policies, custom read-only RPC, and browser cache fallback |
| **QR & Exports** | `html5-qrcode` (scanner), `qrcode` (generator), `jsPDF` + `jspdf-autotable` (PDF), `xlsx-js-style` (Excel) |
| **AI & RAG** | Groq Chat Completions API (`openai/gpt-oss-120b`, `openai/gpt-oss-20b`), `pgsql-ast-parser` |
| **Backend & ML** | Node.js `http` REST Server, Python (`pandas`, `numpy`, `scikit-learn`) |
| **Hosting & CI** | Vercel / Netlify SPA routing, GitHub Actions (Node 22 CI build verification) |

---

## Project Structure

```text
HOTEL_MANAGEMENT_PROJECT/
├── .github/workflows/ci.yml           # GitHub Actions CI (Node 22 type-check & build)
├── package.json                       # Root workspace scripts (build, start, backend)
├── vercel.json                        # Vercel build & SPA rewrite configuration
├── supabase/migrations/               # Database migrations (chatbot_ro & readonly SQL RPC)
└── dinesmart/
    ├── schema.sql                     # Full Supabase schema (14 tables + revenue indexes)
    ├── generate_1year_dataset.py      # Generates 1-year synthetic order & daily CSV datasets
    ├── train_models.py                # Trains RandomForest & association models -> ml_insights.json
    ├── enrich_ml.py                   # Enriches ML insights & dish scoring
    ├── ml_dataset/                    # Generated 1-year order & analytics CSV files
    ├── backend/
    │   └── server.js                  # Node.js payment state-machine REST API server
    └── frontend-web/
        ├── capacitor.config.ts        # Capacitor config (com.dinesmart.app / TableTap_Waiter)
        ├── vite.config.ts             # Vite 8 + Tailwind v4 + /api/analytics-sql proxy
        ├── public/downloads/
        │   └── TableTap_Waiter.apk    # Compiled Waiter Android APK served to Admin Dashboard
        ├── android/                   # Native Android Studio / Gradle project
        └── src/
            ├── App.tsx                # Web routes + native Capacitor Waiter-only isolation
            ├── supabase.ts            # Supabase client + full data & reconciliation layer
            ├── data/                  # 120-item menu catalog & trained ML JSON outputs
            ├── context/AppContext.tsx # Cart, session, loyalty, and live order/bill polling
            ├── pages/
            │   ├── customer/          # ScanQrLanding, Welcome, Home, Search, Cart, Orders, Profile, BillPaymentLanding
            │   ├── waiter/            # WaiterModule (Tasks board, Floor tables, Profile, Tip Earnings)
            │   ├── kitchen/           # KitchenDashboard & KitchenModule (KDS, Limits, NLP Reviews)
            │   └── admin/             # AdminLogin, AdminModule, AdminDashboard, BhakasuraChatBot, groq.ts
            ├── components/
            │   ├── customer/          # DishDetailModal, CallWaiterModal, CheckoutOverlay, FeedbackModal
            │   ├── waiter/            # WaiterPaymentTerminal (Show QR & Collect Money)
            │   └── admin/             # AccurateRevenueReport
            ├── services/
            │   ├── api/billPaymentService.ts
            │   ├── mlService.ts
            │   └── rag/               # Orchestrator, liveTools, SQL validator/executor, glossary
            └── utils/                 # nlpSentiment.ts, reportGenerator.ts, photoHelper.ts, soundEffects.ts
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 22.0.0` (matches `@capacitor/cli` and `.github/workflows/ci.yml`) and **npm**
- **Supabase Project** (PostgreSQL database + anon key)
- **Groq API Key** (for Bhakasura AI Copilot)
- **Optional (Android APK Builds)**: JDK 17 + Android SDK (`compileSdk 36`, `minSdk 24`)
- **Optional (ML Scripts)**: Python 3 with `pandas`, `numpy`, and `scikit-learn`

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/sanapalasaimani/tabletap.git
cd tabletap

# Install root workspace dependencies
npm install

# Install frontend dependencies
cd dinesmart/frontend-web
npm install
```

### 2. Database Setup (Supabase)

1. Open your **Supabase SQL Editor** and run [`dinesmart/schema.sql`](dinesmart/schema.sql) to create all 14 operational tables (`menu_items`, `orders`, `waiter_requests`, `loyalty_profiles`, `feedback`, `inventory`, `staff`, `tables`, `promotions`, `reviews`, `activity_logs`, `pending_staff`, `payment_transactions`, `payment_audit_logs`) and revenue indexes.
2. *(Optional for AI SQL analytics)* Run [`supabase/migrations/20261030_readonly_sql_rpc.sql`](supabase/migrations/20261030_readonly_sql_rpc.sql) to set up the `chatbot_ro` role and `execute_readonly_sql(query_text)` RPC function.

### 3. Environment Variables

Create `dinesmart/frontend-web/.env`:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_GROQ_API_KEY=your_groq_api_key
VITE_GROQ_MODEL=openai/gpt-oss-120b

# Optional: Server-side analytics proxy / backend port
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
PORT=5000
```

### 4. Run Locally

**Frontend (Vite Dev Server):**
```bash
cd dinesmart/frontend-web
npm run dev
```

**Payment REST API Backend (Optional Standalone Server):**
```bash
# From the repository root
npm run backend
```

**Production Build Check:**
```bash
cd dinesmart/frontend-web
npm run build
```

**Refresh ML Dataset & Insights (Optional):**
```bash
cd dinesmart
python generate_1year_dataset.py
python train_models.py
python enrich_ml.py
```

---

## Building the Waiter Android APK

The Capacitor Android project builds a standalone Waiter-only app (`TableTap_Waiter`) configured to compile with **Java 17** in `dinesmart/frontend-web/android/app/build.gradle`.

```bash
cd dinesmart/frontend-web

# 1. Build the latest web bundle
npm run build

# 2. Sync web assets into Android native project
npx cap sync android

# 3. Compile Debug APK (Windows: gradlew.bat / macOS & Linux: ./gradlew)
cd android
./gradlew assembleDebug
```

The compiled APK is generated at:
`dinesmart/frontend-web/android/app/build/outputs/apk/debug/app-debug.apk`

To update the downloadable APK served in **Admin Dashboard → Waiter Management**, copy the built APK to `dinesmart/frontend-web/public/downloads/TableTap_Waiter.apk` (and run `npm run build`).

---

## Deployment & CI/CD

- **CI Pipeline (`.github/workflows/ci.yml`)**: Automatically runs `npm ci` and `npm run build` on Node.js 22 for every push or pull request to `main`.
- **Vercel / Netlify**: Configured via [`vercel.json`](vercel.json) and `dinesmart/frontend-web/public/_redirects` with SPA fallback rewrites so direct links like `/table/1?token=...`, `/pay/:orderId`, `/waiter`, `/kitchen`, and `/admin` resolve cleanly.
