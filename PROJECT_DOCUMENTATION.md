# Who Took My Money?? - Project Documentation

> **Version:** 1.0.0  
> **Last Updated:** December 2024  
> **Platform:** Web Application (React + Vite + Supabase)

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Core Philosophy](#core-philosophy)
3. [Technology Stack](#technology-stack)
4. [Architecture Overview](#architecture-overview)
5. [Database Schema](#database-schema)
6. [Features & Implementation](#features--implementation)
7. [Component Reference](#component-reference)
8. [Edge Functions](#edge-functions)
9. [Design System](#design-system)
10. [User Flows](#user-flows)
11. [Security](#security)
12. [Future Roadmap](#future-roadmap)

---

## Project Overview

**"Who Took My Money??"** is a personal income and expenditure tracker designed for people who want to gain control over their finances through discipline and awareness. Unlike automated finance apps that sync with bank accounts, this app requires **manual input** for every transaction—building conscious spending habits through intentional tracking.

### Target Audience
- Individuals seeking financial discipline
- People who want to understand their spending patterns
- Users who prefer active engagement with their finances over passive tracking
- Young professionals building their first budgeting habits

### Value Proposition
- **Discipline-first approach**: Manual entry creates awareness
- **AI-powered insights**: Get personalized spending analysis and advice
- **Mobile-optimized**: Track expenses on-the-go with a native-feeling experience
- **Multi-currency support**: Works with NGN, USD, EUR, GBP, JPY
- **Dark/Light mode**: Comfortable viewing in any environment

---

## Core Philosophy

The app is built around three pillars:

### 1. Conscious Tracking
Every transaction recorded is a deliberate act. This friction is intentional—it builds awareness of spending behavior that automatic syncing cannot achieve.

### 2. AI-Powered Accountability
The integrated AI assistant doesn't just show data—it analyzes patterns, identifies areas for improvement, and provides actionable advice in a relatable, Gen-Z friendly tone.

### 3. Visual Clarity
Clear visualizations of income vs. expenses, category breakdowns, and trends help users understand their financial story at a glance.

---

## Technology Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **React 18** | UI framework |
| **TypeScript** | Type safety |
| **Vite** | Build tool & dev server |
| **Tailwind CSS** | Styling |
| **shadcn/ui** | Component library |
| **React Router** | Client-side routing |
| **React Query** | Server state management |
| **Recharts** | Data visualization |
| **Lucide React** | Icons |
| **Zod** | Schema validation |

### Backend (Lovable Cloud / Supabase)
| Technology | Purpose |
|------------|---------|
| **Supabase Auth** | User authentication |
| **Supabase Database** | PostgreSQL database |
| **Supabase Edge Functions** | Serverless backend logic |
| **Row Level Security** | Data protection |

### AI Integration
| Service | Purpose |
|---------|---------|
| **Lovable AI Gateway** | AI-powered insights & chat |
| **Google Gemini 2.5 Flash** | Language model for analysis |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT (React App)                        │
├─────────────────────────────────────────────────────────────────┤
│  Pages: Index, Login, Signup, Dashboard, Analytics, NotFound    │
├─────────────────────────────────────────────────────────────────┤
│  Components:                                                     │
│  ├── TransactionForm    ├── AIAssistant     ├── DailyTracker    │
│  ├── MobileNav          ├── ProfileTab      ├── ThemeToggle     │
│  ├── GroupedTransactionList  ├── CategoryManager  ├── etc.      │
├─────────────────────────────────────────────────────────────────┤
│  Hooks: use-toast, use-mobile                                   │
│  Utils: currencyUtils, utils                                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    SUPABASE (Lovable Cloud)                      │
├─────────────────────────────────────────────────────────────────┤
│  Auth Service                                                    │
│  ├── Email/Password authentication                              │
│  ├── Session management                                         │
│  └── Auto-refresh tokens                                        │
├─────────────────────────────────────────────────────────────────┤
│  Database (PostgreSQL)                                          │
│  ├── transactions    (user financial data)                      │
│  ├── profiles        (user preferences)                         │
│  ├── custom_categories (user-defined categories)                │
│  └── updates         (app changelog)                            │
├─────────────────────────────────────────────────────────────────┤
│  Edge Functions                                                  │
│  ├── analyze-spending  (AI insights generation)                 │
│  └── ai-chat          (Conversational AI)                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ API Call
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    LOVABLE AI GATEWAY                            │
│  └── Google Gemini 2.5 Flash                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Database Schema

### `transactions` Table
Stores all user financial transactions.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key |
| `user_id` | UUID | Owner (links to auth.users) |
| `amount` | NUMERIC | Transaction amount |
| `type` | TEXT | "income" or "expense" |
| `category` | TEXT | Transaction category |
| `source_destination` | TEXT | Where money came from/went |
| `description` | TEXT | Optional notes |
| `transaction_date` | TIMESTAMPTZ | When transaction occurred |
| `created_at` | TIMESTAMPTZ | Record creation time |

**RLS Policies:** Users can only CRUD their own transactions.

### `profiles` Table
Stores user preferences and settings.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key |
| `user_id` | UUID | Owner (unique) |
| `currency` | TEXT | Preferred currency (default: NGN) |
| `display_name` | TEXT | User's display name |
| `daily_limit` | NUMERIC | Daily spending limit |
| `email_reports_enabled` | BOOLEAN | Email report preference |
| `email_report_frequency` | TEXT | How often to send reports |
| `email_report_time` | TEXT | Preferred time for reports |
| `email_report_day` | TEXT | Day for weekly reports |
| `avatar_url` | TEXT | Profile picture URL |
| `created_at` | TIMESTAMPTZ | Record creation time |
| `updated_at` | TIMESTAMPTZ | Last update time |

**RLS Policies:** Users can only CRUD their own profile.

### `custom_categories` Table
User-defined transaction categories.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key |
| `user_id` | UUID | Owner |
| `name` | TEXT | Category name |
| `type` | TEXT | "income" or "expense" |
| `created_at` | TIMESTAMPTZ | Record creation time |

**RLS Policies:** Users can only CRUD their own categories.

### `updates` Table
App changelog/release notes.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID | Primary key |
| `version` | TEXT | Version number |
| `title` | TEXT | Update title |
| `description` | TEXT | Detailed description |
| `created_at` | TIMESTAMPTZ | Release date |

**RLS Policies:** Anyone can SELECT (public read), no INSERT/UPDATE/DELETE.

---

## Features & Implementation

### 1. User Authentication
**Files:** `src/pages/Login.tsx`, `src/pages/Signup.tsx`, `src/App.tsx`

- Email/password authentication via Supabase Auth
- Auto-confirm email signups enabled
- Session persistence with auto-refresh
- Protected routes with redirect to login
- SessionMonitor component for handling token refresh and sign-out events

### 2. Transaction Management
**Files:** `src/components/TransactionForm.tsx`, `src/components/GroupedTransactionList.tsx`

- Add income/expense transactions
- Categorize with default or custom categories
- Input validation with Zod
- Transactions grouped by date
- Full CRUD operations

### 3. Daily Overview
**Files:** `src/components/DailyTracker.tsx`

- Today's income, expenses, net balance
- Transaction count
- Daily spending limit warnings
- Mobile-optimized card layout

### 4. AI Features
**Files:** `src/components/AIAssistant.tsx`, `supabase/functions/analyze-spending/index.ts`, `supabase/functions/ai-chat/index.ts`

**Spending Insights:**
- Analyzes all transactions
- Provides pattern recognition
- Actionable recommendations
- Downloadable as text file

**AI Chat:**
- Conversational interface
- Ask questions about spending
- Context-aware responses based on transaction history
- Gen-Z friendly tone

### 5. Analytics Dashboard
**Files:** `src/pages/Analytics.tsx`

- Expense breakdown by category (Pie Chart)
- Income sources visualization (Bar Chart)
- Monthly trends (Line Chart)
- Top expense categories list
- Responsive charts with Recharts

### 6. Multi-Currency Support
**Files:** `src/lib/currencyUtils.ts`, `src/components/ProfileTab.tsx`

- Supports: NGN (₦), USD ($), EUR (€), GBP (£), JPY (¥)
- User selects preferred currency in Profile
- Currency symbol displayed throughout app

### 7. Custom Categories
**Files:** `src/components/CategoryManager.tsx`

- Add custom income/expense categories
- Edit and delete categories
- Merged with default categories in transaction form

### 8. Profile & Security
**Files:** `src/components/ProfileTab.tsx`, `src/components/PasswordChange.tsx`

- Profile settings (name, currency, daily limit)
- Email report preferences
- Password change with validation
- Account deletion
- Sign out

### 9. Theme System
**Files:** `src/components/ThemeToggle.tsx`, `src/index.css`

- Light/dark mode toggle
- Persisted with next-themes
- Semantic color tokens for consistent theming

### 10. Mobile Navigation
**Files:** `src/components/MobileNav.tsx`

- Fixed bottom navigation bar (mobile only)
- 7 nav items: Today, Analytics, AI, New, Profile, Updates, Feedback
- Toggle transaction form with "New" button
- Active state highlighting

### 11. Skeleton Loaders
**Files:** `src/pages/Dashboard.tsx`, `src/pages/Analytics.tsx`

- Full-page skeleton while loading
- Matches final layout structure
- Improves perceived performance

### 12. What's New
**Files:** `src/components/WhatsNewTab.tsx`

- Displays app changelog from `updates` table
- Formatted with version badges
- Chronological order

### 13. Feedback
**Files:** `src/components/FeedbackTab.tsx`

- Text area for user feedback
- Character counter
- Submission confirmation (simulated)
- Ready for email integration

---

## Component Reference

### Pages

| Component | Path | Description |
|-----------|------|-------------|
| `Index` | `/` | Landing page with hero & features |
| `Login` | `/login` | User login form |
| `Signup` | `/signup` | User registration form |
| `Dashboard` | `/dashboard` | Main app interface |
| `Analytics` | `/analytics` | Charts & visualizations |
| `NotFound` | `*` | 404 error page |

### Core Components

| Component | Description |
|-----------|-------------|
| `TransactionForm` | Form for adding new transactions |
| `GroupedTransactionList` | Transactions grouped by date |
| `DailyTracker` | Today's summary cards |
| `AIAssistant` | AI insights & chat interface |
| `ProfileTab` | User settings (profile, categories, security) |
| `CategoryManager` | CRUD for custom categories |
| `PasswordChange` | Password update form |
| `MobileNav` | Bottom navigation for mobile |
| `ThemeToggle` | Dark/light mode switch |
| `WhatsNewTab` | App changelog display |
| `FeedbackTab` | User feedback form |

### UI Components (shadcn/ui)
Located in `src/components/ui/`:
- Button, Card, Input, Label, Textarea
- Select, Tabs, Dialog, AlertDialog
- Skeleton, ScrollArea, Tooltip
- Toast, Toaster, Sonner
- And many more...

---

## Edge Functions

### `analyze-spending`
**Path:** `supabase/functions/analyze-spending/index.ts`

**Purpose:** Generate AI-powered spending insights

**Flow:**
1. Verify user authentication
2. Fetch user's transactions from database
3. Calculate totals and category breakdowns
4. Send data to Lovable AI Gateway (Gemini)
5. Return formatted insights

**Security:**
- JWT verification required
- Fetches only authenticated user's data
- Input sanitization

### `ai-chat`
**Path:** `supabase/functions/ai-chat/index.ts`

**Purpose:** Conversational AI for financial questions

**Flow:**
1. Verify user authentication
2. Validate question input (max 500 chars)
3. Fetch user's transactions
4. Build context-aware prompt
5. Query Lovable AI Gateway
6. Return conversational response

**Security:**
- JWT verification required
- Input length validation
- User-scoped data access

---

## Design System

### Color Tokens (HSL)

**Light Mode:**
| Token | Value | Usage |
|-------|-------|-------|
| `--primary` | 280 90% 60% | Primary brand color |
| `--accent` | 170 90% 60% | Secondary accent |
| `--success` | 142 76% 36% | Success states |
| `--income` | 142 76% 36% | Income amounts |
| `--expense` | 0 84% 60% | Expense amounts |
| `--background` | 280 70% 98% | Page background |
| `--card` | 0 0% 100% | Card backgrounds |

**Dark Mode:**
| Token | Value | Usage |
|-------|-------|-------|
| `--primary` | 217 91% 60% | Primary brand color |
| `--background` | 222 47% 11% | Page background |
| `--card` | 217 33% 17% | Card backgrounds |

### Typography
- Font family: System default (-apple-system, BlinkMacSystemFont, etc.)
- Responsive text sizing (text-xs to text-7xl)

### Spacing
- Consistent use of Tailwind spacing scale
- Mobile-first responsive breakpoints (sm, md, lg)

### Gradients
```css
--gradient-primary: linear-gradient(135deg, primary, primary-light)
--gradient-success: linear-gradient(135deg, success, success-light)
--gradient-expense: linear-gradient(135deg, expense, expense-light)
```

---

## User Flows

### New User Registration
```
Landing Page → Click "Start Your Journey" 
→ Signup Form → Enter email/password 
→ Auto-confirmed → Redirect to Dashboard
→ Profile created automatically (handle_new_user trigger)
```

### Adding a Transaction
```
Dashboard → Click "Add Transaction" (or "New" on mobile)
→ Select type (Income/Expense)
→ Enter amount, category, source/destination
→ Optional: Add description
→ Submit → Transaction saved → List refreshed
```

### Getting AI Insights
```
Dashboard → AI Tab → Click "Generate Insights"
→ Edge function called → Transactions analyzed
→ AI response displayed → Option to download
```

### Changing Currency
```
Dashboard → Profile Tab → Select currency
→ Save Settings → Currency updated
→ All amounts displayed in new currency
```

---

## Security

### Authentication
- Supabase Auth with email/password
- Session tokens with auto-refresh
- SessionMonitor for handling expired sessions

### Database Security
- Row Level Security (RLS) on all tables
- Users can only access their own data
- Policies enforce `auth.uid() = user_id`

### Edge Function Security
- JWT verification required
- Data fetched server-side (not client-provided)
- Input validation and sanitization
- Error messages don't leak sensitive info

### Input Validation
- Zod schemas for form validation
- Maximum input lengths enforced
- Numeric bounds checking
- HTML/XSS sanitization

---

## Future Roadmap

### Planned Features

#### Email Integration (Resend)
- [ ] Feedback form sends email to support
- [ ] Weekly spending report emails
- [ ] Scheduled report delivery (pg_cron)

#### Enhanced Analytics
- [ ] Year-over-year comparisons
- [ ] Budget vs. actual tracking
- [ ] Savings goals

#### Data Management
- [ ] Export transactions to CSV
- [ ] Data import functionality
- [ ] Backup/restore

#### Social Features
- [ ] Share spending summaries
- [ ] Group expense tracking
- [ ] Family accounts

#### PWA Features
- [x] Service worker registered
- [x] Web manifest configured
- [ ] Offline transaction caching
- [ ] Push notifications

---

## File Structure

```
├── public/
│   ├── icon-512.png
│   ├── manifest.json
│   ├── robots.txt
│   └── sw.js
├── src/
│   ├── components/
│   │   ├── ui/                    # shadcn/ui components
│   │   ├── AIAssistant.tsx
│   │   ├── AIChatTab.tsx
│   │   ├── AIInsights.tsx
│   │   ├── CategoryManager.tsx
│   │   ├── DailyTracker.tsx
│   │   ├── FeedbackTab.tsx
│   │   ├── GroupedTransactionList.tsx
│   │   ├── MobileNav.tsx
│   │   ├── PasswordChange.tsx
│   │   ├── ProfileTab.tsx
│   │   ├── ThemeToggle.tsx
│   │   ├── TransactionForm.tsx
│   │   ├── TransactionList.tsx
│   │   └── WhatsNewTab.tsx
│   ├── hooks/
│   │   ├── use-mobile.tsx
│   │   └── use-toast.ts
│   ├── integrations/
│   │   └── supabase/
│   │       ├── client.ts
│   │       └── types.ts
│   ├── lib/
│   │   ├── currencyUtils.ts
│   │   └── utils.ts
│   ├── pages/
│   │   ├── Analytics.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Index.tsx
│   │   ├── Login.tsx
│   │   ├── NotFound.tsx
│   │   └── Signup.tsx
│   ├── App.css
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
├── supabase/
│   ├── functions/
│   │   ├── ai-chat/
│   │   │   └── index.ts
│   │   └── analyze-spending/
│   │       └── index.ts
│   └── config.toml
├── docs/
│   └── PROJECT_DOCUMENTATION.md   # This file
├── .env
├── eslint.config.js
├── index.html
├── tailwind.config.ts
├── tsconfig.json
├── vite.config.ts
└── README.md
```

---

## Getting Started (Development)

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation
```bash
# Clone the repository
git clone <YOUR_GIT_URL>

# Navigate to project
cd <YOUR_PROJECT_NAME>

# Install dependencies
npm install

# Start development server
npm run dev
```

### Environment Variables
The following are automatically configured via Lovable Cloud:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`
- `VITE_SUPABASE_PROJECT_ID`

---

## Contributing

1. Make changes in Lovable editor (recommended)
2. Or clone locally and push changes
3. Changes sync automatically with Lovable

---

## Support

For questions or issues:
1. Use the in-app Feedback form
2. Check the "What's New" section for recent updates
3. Review this documentation

---

*Built with ❤️ using [Lovable](https://lovable.dev)*
