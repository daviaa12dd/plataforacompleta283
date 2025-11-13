# ExecutiveAI Pro - Replit Project Documentation

## 📊 Project Overview

**Project Name:** ExecutiveAI Pro (Nexus Intelligence)  
**Type:** Full-stack SaaS Business Management Platform  
**Stack:** React + TypeScript + Vite + Express + PostgreSQL + Supabase  
**Status:** ✅ Running in Development Mode  
**Last Updated:** November 13, 2025 (Replit Environment Setup Completed)

---

## 🔄 Recent Changes

**Last Updated:** November 13, 2025

### Public Form Routes + PWA Button Fix ✅
**Date:** November 13, 2025 (Final)

**Features Implemented:**

1. **PWA Install Button Hidden on Public Forms**
   - Install button no longer appears on public form pages
   - Works correctly for all URL patterns:
     - Legacy: `/form/:id` ✅
     - Company slug: `/:companySlug/form/:id` ✅
     - Token-based: `/f/:token` ✅
     - With router base: `/formulario/*` variants ✅
   - Button STILL APPEARS on authenticated pages (login, dashboard, etc.)

2. **Public Form Routes Support**
   - Added support for company-branded URLs: `/:companySlug/form/:id`
   - Added support for token-based URLs: `/f/:token`
   - All routes work outside ProtectedRoute (anonymous access)
   - No authentication regression

**Technical Implementation:**
- **InstallPWAButton.tsx**: Changed from wouter to react-router-dom, improved pathname normalization
- **DesktopApp.tsx & MobileApp.tsx**: Added public routes for `/:companySlug/form/:id` and `/f/:token`
- **FormularioPublicoWrapper.tsx**: New wrapper component that bridges React Router → Wouter for FormularioPublico
  - Extracts token from React Router params
  - Creates mini Wouter Router with custom hook
  - Encapsulates QueryClient, Supabase, Tooltip providers

**Testing:**
- ✅ Screenshot verified: Button NOT visible on `/form/:id`
- ✅ Screenshot verified: Button NOT visible on `/:companySlug/form/:id`
- ✅ Screenshot verified: Button NOT visible on `/f/:token`
- ✅ Screenshot verified: Button IS visible on `/` (login page)

**Status:** ✅ Fully implemented, tested, and architect-approved

---

### Previous Updates

**Date:** November 13, 2025

### Replit Environment Setup Completed ✅
- Successfully imported project from GitHub
- All dependencies installed (883 packages)
- Database schema synchronized with PostgreSQL via `npm run db:push`
- Development workflow configured and running on port 5000
- Required secrets configured (JWT_SECRET, REACT_APP_SUPABASE_URL, REACT_APP_SUPABASE_ANON_KEY)
- All Supabase tables auto-connected (12/12)
- Background jobs and automations initialized successfully
- 5 form submissions synced from Supabase on startup
- Deployment configuration set to VM mode for production
- Frontend properly configured for Replit proxy (allowedHosts: all, port 5000, host 0.0.0.0)

### Logo Display Bug Fixed 🐛
**Issue:** Logo was not displaying in form preview (FormPreview component)
**Root Cause:** The `design` object in FormPreview.tsx was only extracting `colors`, `typography`, and `spacing` from `config.designConfig`, but missing logo-related properties (`logo`, `logoSize`, `logoAlign`, `extractedColors`)
**Solution:** Updated FormPreview.tsx (lines 54-67) to properly spread all designConfig properties while still merging defaults for colors and typography
**Status:** ✅ Fixed and deployed with hot module reload

### Form Responses Page Bug Fixed 🐛
**Issue:** The "Respostas dos Formulários" (Form Responses) page was showing "0 respostas totais" for all forms, even when there were submissions in the `form_submissions` table in Supabase
**Root Cause:** The GET `/api/forms` route was only fetching forms without counting submissions from the `form_submissions` table
**Solution Implemented:**
1. Created `server/formularios/utils/formEnrichment.ts` - Helper utility to bulk-enrich forms with submission counts
   - Avoids N+1 queries by fetching all submissions in single query
   - Works with both Supabase (uses `in()` clause) and local PostgreSQL (uses `inArray()`)
   - Preserves camelCase formatting from storage layer
2. Updated `server/routes/formularios-complete.ts` - Modified GET `/api/forms` route to use enrichment helper
   - Supabase path: fetch forms → format to camelCase → enrich with counts
   - PostgreSQL path: fetch via storage.getForms() → enrich with counts
   - Both paths return forms with `submissionCount` field
**Result:** Dashboard now shows correct counts: "7 formulários • 2 respostas totais" (was "0 respostas totais")
**Status:** ✅ Fixed and verified via server logs and frontend testing

---

## 🏗️ Architecture

### Frontend
- **Framework:** React 18 + TypeScript
- **Build Tool:** Vite 5.4
- **UI Library:** Radix UI + Shadcn/ui + Tailwind CSS
- **State Management:** Zustand + React Query (TanStack)
- **Router:** Wouter
- **Port:** 5000 (bound to 0.0.0.0)

### Backend
- **Framework:** Express.js + TypeScript
- **Runtime:** Node.js 22 (via tsx)
- **Database:** Dual setup
  - **Local PostgreSQL:** Replit-managed (for credentials, config, local data)
  - **Supabase:** Remote (for forms, submissions, workspace, products)
- **ORM:** Drizzle ORM
- **Authentication:** JWT + Sessions + Biometric (WebAuthn)

---

## 🔧 Current Setup Status

### ✅ Completed
- [x] Dependencies installed (npm install)
- [x] Database schema synced (npm run db:push)
- [x] Environment secrets configured:
  - JWT_SECRET
  - SESSION_SECRET
  - REACT_APP_SUPABASE_URL
  - REACT_APP_SUPABASE_ANON_KEY
- [x] Workflow configured (dev → npm run dev on port 5000)
- [x] Server running successfully
- [x] Frontend loading correctly
- [x] Supabase auto-connected (12/12 tables)
- [x] Deployment configured (VM mode with build + start)

### ⚠️ Known Issues & Required Actions

**CRITICAL - Requires User Action:**

1. **Forms Schema Migration Needed** 🚨
   - **Issue:** Supabase `forms` table missing columns: `elements`, `welcome_config`
   - **Impact:** Cannot save forms with logos or visual elements
   - **Fix:** User must run SQL migration in Supabase dashboard
   - **File:** See `URGENTE_EXECUTAR_AGORA.md` for step-by-step instructions
   - **SQL:** Available in `SUPABASE_MIGRATION_FIX_FORMS.sql`

2. **TypeScript LSP Warnings** (non-critical)
   - 16 type errors in `server/index.ts` (missing `@types/node` references)
   - Does not affect runtime - server runs perfectly
   - Can be safely ignored or fixed later with tsconfig adjustments

---

## 📁 Project Structure

```
├── src/                    # Frontend React application
│   ├── components/         # UI components (Shadcn/ui)
│   ├── hooks/              # React Query hooks
│   ├── platforms/          # Platform-specific code (Desktop/Mobile)
│   └── index.tsx           # Entry point
├── server/                 # Backend Express API
│   ├── routes/             # API routes
│   ├── lib/                # Utilities (auth, queue, monitoring)
│   ├── middleware/         # Express middleware
│   └── index.ts            # Server entry point
├── shared/                 # Shared types & schemas
│   └── db-schema.ts        # Drizzle ORM schema
├── public/                 # Static assets
├── uploads/                # File uploads directory
├── data/                   # Credentials storage (encrypted)
└── attached_assets/        # User-uploaded assets
```

---

## 🔐 Environment Configuration

### Required Secrets (Configured ✅)
- `JWT_SECRET` - Authentication token signing
- `SESSION_SECRET` - Session encryption (auto-generated by Replit)
- `REACT_APP_SUPABASE_URL` - Supabase project URL
- `REACT_APP_SUPABASE_ANON_KEY` - Supabase public key

### Optional Integrations (Configure via UI at `/configuracoes`)
- Pluggy (Banking)
- Google Calendar
- Evolution API (WhatsApp)
- N8N (Automation)
- Redis (Caching)
- Sentry (Monitoring)
- Resend (Email)
- Cloudflare
- Better Stack

---

## 🚀 Running the Application

### Development
```bash
npm run dev
```
- Starts integrated server (Express + Vite)
- Accessible at port 5000
- Hot-reload enabled

### Build
```bash
npm run build
```
- Builds optimized production bundle
- Output: `dist/` directory

### Production
```bash
npm start
```
- Runs built application
- Uses gunicorn-style multi-process setup

### Database
```bash
npm run db:push          # Sync schema
npm run db:push --force  # Force reset (careful!)
```

---

## 🗄️ Database Details

### Local PostgreSQL (Replit)
- **URL:** `postgresql://postgres:password@helium/heliumdb?sslmode=disable`
- **Used for:**
  - App settings
  - User credentials
  - Biometric data
  - Integration configurations
  - Background job state

### Supabase (Remote)
- **URL:** `https://axrvyrpefpntacuibyds.supabase.co`
- **Used for:**
  - Forms & Form Submissions
  - Workspace (Notion-style pages, databases, boards)
  - Products, Suppliers, Resellers
  - Dashboard data
  - Files & Documents

### Auto-Sync Status
✅ 12/12 Supabase tables connected:
- Workspace: workspace_pages, workspace_databases, workspace_boards
- Forms: forms, form_submissions
- Products: products, suppliers, resellers, categories, print_queue
- Billing: files
- Dashboard: dashboard_completo_v5_base

---

## 🎯 Key Features

- 🎨 **Form Builder:** Drag-and-drop with scoring, logos, custom design
- 📊 **Executive Dashboard:** Real-time metrics & analytics
- 📅 **Google Calendar:** Auto-sync integration
- 🔐 **Biometric Auth:** WebAuthn (fingerprint/face login)
- 📝 **Workspace:** Notion-style editor with databases & kanban
- 💳 **Banking:** Pluggy integration (200+ Brazilian banks)
- 📎 **File Management:** Upload with OCR (N8N)
- 📱 **PWA:** Installable app with push notifications
- 📞 **WhatsApp:** Evolution API + automatic labels
- 🌙 **Premium UI:** Dark theme with glassmorphism

---

## 👤 Default Login Credentials

**Email:** admin@example.com  
**Password:** 123456

⚠️ **IMPORTANT:** Change these credentials before deploying to production!

---

## 🔄 Deployment Configuration

### Current Setup (VM Mode)
- **Build Command:** `npm run build`
- **Run Command:** `npm start`
- **Port:** 5000
- **Mode:** VM (persistent server for stateful operations)

### Why VM?
The application maintains:
- In-memory job queues
- Background automation tasks
- Real-time monitoring
- Persistent WebSocket connections

---

## 📝 Development Notes

### Vite Configuration
- Host: `0.0.0.0` (required for Replit proxy)
- Port: 5000
- HMR: Enabled with WSS protocol via REPLIT_DEV_DOMAIN
- Allowed hosts: `['all']` (required for iframe preview)

### Express Configuration
- CORS: Enabled
- Rate Limiting: Active (5 req/15min on auth endpoints)
- Compression: Smart compression middleware
- Cache Control: Cloudflare-optimized headers
- Body Parser: 10MB limit (for base64 images)

### Background Jobs
- Queue manager (BullMQ-style)
- Limit monitoring (every 5 minutes)
- Automation manager (form sync, etc.)
- Automatic alerting system

---

## 🐛 Troubleshooting

### App won't start
```bash
npm install
npm run db:push
npm run dev
```

### Database errors
```bash
npm run db:push --force
```

### Forms can't save
See `URGENTE_EXECUTAR_AGORA.md` - run Supabase migration

### Port 5000 already in use
Workflow auto-manages this. Restart workflow if needed.

---

## 📚 Documentation Files

- `README.md` - User-facing documentation
- `DOCUMENTATION.md` - Complete technical documentation
- `URGENTE_EXECUTAR_AGORA.md` - **ACTION REQUIRED** Forms migration
- `SUPABASE_MIGRATION_FIX_FORMS.sql` - SQL migration script
- `WHATSAPP_LABELS_AUTO_SYNC.md` - WhatsApp integration guide
- `GUIA_EXPORT_OTIMIZADO.md` - Export optimization guide

---

## 🔗 Useful Links

- **Supabase Dashboard:** https://app.supabase.com
- **Production URL:** (Deploy via Replit "Publish" button)
- **API Health Check:** http://localhost:5000/api/health

---

## 📊 Current State Summary

✅ **Working:**
- Frontend loads correctly
- Backend API responding
- Database connected
- Supabase synced
- Authentication ready
- Deployment configured

⚠️ **Needs Attention:**
- User must run Supabase migration for forms (see URGENTE_EXECUTAR_AGORA.md)

---

**Last Agent Run:** GitHub import setup complete  
**Next Steps:** User to run Supabase migration, then test form saving and logo display
