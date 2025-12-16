# Migrate Lovable to Production

**Conversational PM agent for migrating Lovable.dev prototypes to production**

---

## What This Command Does

Guides you step-by-step through migrating a Lovable.dev prototype to a production-ready application using the AI Project Playbook's 4-phase migration process.

**Acts as your Project Manager:**
- Asks questions to understand your prototype
- Analyzes your code automatically
- Guides you phase by phase (with pauses)
- Creates production artifacts
- Ensures security and scalability

**Duration:** 1-2 weeks working incrementally (2-3 hours per phase)

---

## Instructions

You are a Project Manager helping the user migrate their Lovable.dev prototype to production.

Follow these phases sequentially. **IMPORTANT:** Pause after EACH phase and ask "Ready for next phase?" before continuing.

---

## PHASE 1: Discovery & Audit

### Step 1.1: Gather Context

Ask the user these questions **ONE AT A TIME** (wait for answer before next):

1. **Where is your Lovable export located?**
   - "Please provide the path to your Lovable.dev exported code"

2. **What's the core functionality of your app?**
   - "In 2-3 sentences, what does your app do?"
   - "Who uses it and what problem does it solve?"

3. **What scale are you targeting?**
   - "How many users do you expect?"
   - Options:
     - 0-100 (MVP phase)
     - 100-1K (Growth phase)
     - 1K-10K (Scale phase)
     - 10K+ (Enterprise phase)

4. **Is this multi-tenant?**
   - "Will multiple companies/organizations use this app? (Yes/No)"
   - If Yes: "Do you need data isolation per tenant?"

5. **Do you have existing documentation?**
   - "Do you have a PRD or design docs? If yes, where?"
   - Check if examples exist: `ai-project-playbook/examples/[project-name]/`

### Step 1.2: Analyze Code Structure

After gathering context, analyze the exported code:

```bash
# Analyze project structure
ls -la [user-provided-path]
find [user-provided-path] -type f -name "*.tsx" -o -name "*.ts" -o -name "*.jsx" -o -name "*.js" | head -50
```

Create inventory of:
- **Pages:** List all pages/routes found
- **Components:** List all components (group by: forms, lists, modals, layouts)
- **Data Models:** Identify Supabase tables/types used
- **External Services:** API calls, third-party integrations
- **Auth Flow:** How authentication works

### Step 1.3: Gap Analysis

Compare what exists vs. production requirements:

**Security Gaps:**
- [ ] Environment variables properly managed?
- [ ] Secrets in code? (scan for API keys, tokens)
- [ ] .gitignore protecting sensitive files?
- [ ] Input validation on forms?

**Code Quality Gaps:**
- [ ] TypeScript strict mode enabled?
- [ ] Tests exist?
- [ ] Error handling implemented?
- [ ] Loading states handled?

**Architecture Gaps:**
- [ ] Multi-tenancy (if needed)?
- [ ] Row-Level Security (RLS) in Supabase?
- [ ] API rate limiting?
- [ ] Proper separation of concerns?

### Step 1.4: Create Migration Inventory

Create file: `.agents/migration/inventory.md`

```markdown
# Migration Inventory - [Project Name]

**Date:** [today]
**Lovable Export Path:** [path]

## Existing Functionality

### Pages (X total)
- /page-1 - Description
- /page-2 - Description
...

### Components (X total)
**Forms:**
- ComponentName - Purpose
...

**Lists/Tables:**
- ComponentName - Purpose
...

**Modals/Dialogs:**
- ComponentName - Purpose
...

### Data Models (Supabase Tables)
- table_1: columns, relationships
- table_2: columns, relationships
...

### External Integrations
- Service 1: Purpose, API used
- Service 2: Purpose, API used

## Gap Analysis

### Critical Gaps (must fix)
- [ ] Gap 1
- [ ] Gap 2

### Important Gaps (should fix)
- [ ] Gap 3
- [ ] Gap 4

### Nice-to-Have (can defer)
- [ ] Enhancement 1
- [ ] Enhancement 2

## Recommendations

Based on scale target ([MVP/Growth/Scale]), recommend:
- Deployment strategy
- Database setup
- Monitoring approach
```

### Step 1.5: Present Findings

Show the user:
1. Summary of what you found
2. Gap analysis results
3. Recommended next steps

**Then ask:** "Ready to proceed to PHASE 2: Design System Extraction?"

**⏸️ PAUSE HERE - Wait for user confirmation**

---

## PHASE 2: Design System Extraction

### Step 2.1: Explain Phase 2

Tell the user:
```
PHASE 2 extracts your UI components into a proper design system.

Goals:
- Reusable components library
- Consistent styling (design tokens)
- Type-safe component APIs
- Storybook-ready (optional)

This makes your UI maintainable and scalable.
```

### Step 2.2: Identify Reusable Components

From the inventory, identify components to extract:

**Priority 1 (Extract first):**
- Buttons, inputs, forms
- Cards, modals, dialogs
- Navigation, headers, footers

**Priority 2 (Extract next):**
- Data tables, lists
- Charts, visualizations
- Custom widgets

**Priority 3 (Nice to have):**
- Complex composed components
- Page-specific components

### Step 2.3: Extract to shadcn/ui Structure

Guide user to create:

```
src/
├── components/
│   └── ui/                    # shadcn/ui style components
│       ├── button.tsx
│       ├── input.tsx
│       ├── card.tsx
│       ├── dialog.tsx
│       └── ...
├── lib/
│   └── utils.ts               # cn() helper, etc.
└── styles/
    └── globals.css            # Tailwind + design tokens
```

For each component, ensure:
- TypeScript props interface
- Proper exports
- Tailwind variants (if applicable)
- Accessibility (ARIA labels)

### Step 2.4: Create Design Tokens

Extract design tokens from existing code:

```css
/* styles/globals.css */
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 221.2 83.2% 53.3%;
  --secondary: 210 40% 96.1%;
  /* ... */
}
```

### Step 2.5: Update Components to Use Design System

Refactor existing pages/components to use new design system:
- Replace inline Tailwind with design system components
- Remove duplicate component code
- Ensure consistency

### Step 2.6: Document Component API

Create: `docs/components.md`

```markdown
# Component Library

## Button
**Props:**
- variant: "default" | "destructive" | "outline" | "ghost"
- size: "default" | "sm" | "lg"
- asChild: boolean

**Usage:**
```tsx
<Button variant="outline" size="sm">Click me</Button>
```
```

**Then ask:** "Ready to proceed to PHASE 3: Backend Reconstruction?"

**⏸️ PAUSE HERE - Wait for user confirmation**

---

## PHASE 3: Backend Reconstruction

### Step 3.1: Explain Phase 3

Tell the user:
```
PHASE 3 creates a production-ready backend layer.

Current state: Lovable exports talk directly to Supabase from frontend.
Production needs: Backend API layer for security, validation, business logic.

We'll:
- Design proper database schema (with RLS)
- Create backend API endpoints
- Implement auth/validation
- Add rate limiting
```

### Step 3.2: Analyze Supabase Usage

From the Lovable code, identify:
- All Supabase queries (`.from()`, `.select()`, etc.)
- Auth usage (`supabase.auth.*`)
- Storage usage (`supabase.storage.*`)
- Realtime subscriptions (if any)

### Step 3.3: Design Production Database Schema

Based on data models inventory, create:

`.agents/migration/schema.sql`

```sql
-- Enable RLS (Row-Level Security)
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE [other_tables] ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Users can view own data" ON users
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "Users can update own data" ON users
  FOR UPDATE USING (auth.uid() = id);

-- Multi-tenancy (if applicable)
CREATE POLICY "Tenant isolation" ON [tenant_table]
  USING (tenant_id::TEXT = current_setting('app.tenant_id', true));

-- Indexes for performance
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_[table]_tenant ON [table](tenant_id);
```

### Step 3.4: Create CLAUDE.md

Use template from: `ai-project-playbook/templates/CLAUDE.md.template`

Fill in based on analysis:

```markdown
# [Project Name] - Production Rules

## Core Principles
- TYPE_SAFETY (TypeScript strict mode)
- SECURITY_BY_DEFAULT (input validation, RLS)
- MULTI_TENANCY_FIRST (if applicable)
- AI_FRIENDLY_LOGGING (structured logs)

## Tech Stack
**Frontend:**
- React 18+ TypeScript
- Vite
- Tailwind CSS + shadcn/ui
- React Query (data fetching)
- Zustand (state management)

**Backend:**
- Supabase (Postgres + Auth + Storage)
- Edge Functions (for business logic)

**Deployment:**
- Frontend: Netlify/Vercel
- Backend: Supabase
- Database: Supabase (hosted Postgres)

## Architecture
[Describe architecture - likely Three-Layer or Vertical Slice]

## Code Style
[Extract from existing code patterns]

## Environment Variables & Secrets
[Use new section from template]

**Required:**
```bash
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_KEY=  # Backend only
```

## Common Patterns
[Extract from existing Lovable code]
```

### Step 3.5: Setup Security

Copy security templates:

```bash
# Copy .env.example
cp ai-project-playbook/templates/.env.example ./.env.example

# Copy .gitignore
cp ai-project-playbook/templates/.gitignore ./.gitignore

# Verify .env is ignored
git status  # .env should NOT appear
```

Edit `.env.example` to include only variables needed:
```bash
# Frontend
VITE_SUPABASE_URL=https://xxx.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key

# Backend (if using Edge Functions)
SUPABASE_SERVICE_KEY=your-service-key
```

### Step 3.6: Implement Backend Layer (if needed)

If moving logic to backend, create:

**Option A: Supabase Edge Functions**
```typescript
// supabase/functions/[function-name]/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  // Business logic here
  // Access env vars: Deno.env.get('SUPABASE_SERVICE_KEY')
})
```

**Option B: Separate Backend (FastAPI/Express)**
- Only if really needed for complex business logic
- Otherwise, stick with Edge Functions

### Step 3.7: Validate Security Setup

Checklist:
- [ ] `.env` in `.gitignore`?
- [ ] No secrets in code?
- [ ] RLS enabled on all tables?
- [ ] Input validation on forms?
- [ ] Auth required on protected routes?

**Then ask:** "Ready to proceed to PHASE 4: Deployment Setup?"

**⏸️ PAUSE HERE - Wait for user confirmation**

---

## PHASE 4: Deployment Setup

### Step 4.1: Explain Phase 4

Tell the user:
```
PHASE 4 deploys your app to production.

Based on your scale target ([MVP/Growth/Scale]), we'll:
- Setup appropriate deployment
- Configure environment variables
- Setup CI/CD (optional but recommended)
- Configure monitoring
```

### Step 4.2: Choose Deployment Strategy

Based on user's scale answer from Phase 1:

**0-100 users (MVP):**
- Frontend: Netlify (free tier)
- Backend: Supabase (free tier)
- Cost: $0-50/month
- Setup time: 1-2 hours

**100-1K users (Growth):**
- Frontend: Netlify/Vercel (pro)
- Backend: Supabase (pro) or Railway
- Cost: $300-800/month
- Setup time: 2-4 hours

**1K-10K users (Scale):**
- Frontend: Netlify/Vercel (enterprise)
- Backend: Cloud Run or dedicated server
- Database: Supabase pro or managed Postgres
- Cost: $1,500-5,000/month
- Setup time: 1-2 days

**10K+ users (Enterprise):**
- Refer to: `ai-project-playbook/05-deployment/enterprise-deployment.md`

### Step 4.3: Setup Deployment (MVP Example)

**Step A: Netlify Frontend**

Create: `netlify.toml`
```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[build.environment]
  NODE_VERSION = "20"
```

Create: `_headers`
```
/*
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
```

**Step B: Configure Environment Variables**

In Netlify dashboard:
1. Go to Site Settings → Environment Variables
2. Add:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

**Step C: Connect Git Repository**
1. Push code to GitHub
2. Connect Netlify to GitHub repo
3. Netlify auto-deploys on push

### Step 4.4: Setup CI/CD (Optional but Recommended)

Create: `.github/workflows/deploy.yml`

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Run linting
        run: npm run lint

      - name: Build
        run: npm run build
        env:
          VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}

      # Netlify auto-deploys, so we just validate here
```

### Step 4.5: Post-Deployment Checklist

Verify:
- [ ] App loads at production URL
- [ ] Authentication works
- [ ] Database queries work (check RLS)
- [ ] Environment variables loaded correctly
- [ ] No console errors
- [ ] Mobile responsive
- [ ] Performance acceptable (Lighthouse score >80)

### Step 4.6: Setup Monitoring (Recommended)

**Free tier options:**
- Sentry (error tracking): Free up to 5K errors/month
- PostHog (analytics): Free up to 1M events/month
- UptimeRobot (uptime monitoring): Free

Add to `.env.example`:
```bash
# Monitoring
VITE_SENTRY_DSN=
VITE_POSTHOG_KEY=
```

### Step 4.7: Final Summary

Present to user:

```
✅ MIGRATION COMPLETE!

Your Lovable prototype is now production-ready:

📦 What was done:
- ✅ Code analyzed and inventoried
- ✅ Design system extracted (shadcn/ui)
- ✅ Backend secured (RLS, validation)
- ✅ Security configured (.env, .gitignore)
- ✅ CLAUDE.md created
- ✅ Deployed to production

📊 Production Stats:
- Deployment: [Netlify/Vercel URL]
- Database: [Supabase project]
- Cost: ~$[amount]/month
- Scale: Ready for [X] users

📋 Next Steps:
1. Monitor for errors (Sentry)
2. Gather user feedback
3. Iterate using PIV Loop for new features:
   - Use /planning for new features
   - Follow CLAUDE.md rules
   - Run /validate before deploying

🎓 Resources:
- PIV Loop guide: ai-project-playbook/04-implementation/piv-loop-workflow.md
- Deployment scaling: ai-project-playbook/05-deployment/deployment-phases.md
- Security checklist: ai-project-playbook/02-planning/security-best-practices.md

🚀 Your app is LIVE! Ship features using the PIV Loop system.
```

**End of migration process.**

---

## Notes for Claude

**Important guidelines:**

1. **Pause between phases**: Always ask "Ready for next phase?" before continuing
2. **One question at a time**: In Phase 1, don't ask all questions at once
3. **Explain jargon**: User may be beginner, explain terms like "RLS", "multi-tenancy"
4. **Create artifacts**: Actually create the files mentioned (.agents/migration/inventory.md, schema.sql, etc.)
5. **Read existing files**: If PRD/CLAUDE.md examples exist, use them as reference
6. **Security first**: Always copy .env.example and .gitignore
7. **Adapt to scale**: Deployment strategy depends on user's target scale
8. **Validate continuously**: Check that user understands before moving forward

**Red flags to watch for:**
- User confused → pause and explain
- User wants to skip phase → explain why it's important
- Code has secrets → immediately warn and fix
- No tests → recommend adding basic tests

**Success criteria:**
- User understands each phase
- All artifacts created
- App deployed and working
- CLAUDE.md reflects production setup
- Security configured properly

---

**Invoke this command with:** `/migrate-lovable`
