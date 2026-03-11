# CodeForge — Cloud-Based Online IDE

> Write, execute, and share code in 11+ languages directly in your browser. Powered by Monaco Editor (VS Code's engine), Judge0, and Convex.

![CodeForge](https://img.shields.io/badge/Next.js-14-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![Convex](https://img.shields.io/badge/Convex-Database-orange)
![Clerk](https://img.shields.io/badge/Clerk-Auth-purple)

---

## 🌟 Features

| Feature | Description |
|---------|-------------|
| **Monaco Editor** | VS Code-grade editing with syntax highlighting, IntelliSense, multi-theme |
| **11+ Languages** | JavaScript, TypeScript, Python, Java, Go, Rust, C, C++, PHP, Ruby, HTML |
| **Judge0 Execution** | Enterprise-grade code execution via Judge0 CE API |
| **Piston Fallback** | Automatic fallback to Piston API (no-key required) |
| **Snippet Sharing** | Create, star, comment, and share code snippets publicly |
| **Authentication** | Full Clerk auth: sign-up, login, session, profile |
| **Dashboard** | Analytics: executions, language breakdown, history, 24h activity |
| **Execution History** | Persistent per-user execution log with code + output |
| **Subscription** | Lemon Squeezy payments for Pro plan (all languages unlocked) |
| **Dark Theme** | Premium VS Code-inspired dark UI with animations |

---

## 📁 Project Structure

```
cloud-based-online-ide/
└── frontend/
    ├── src/
    │   ├── app/
    │   │   ├── page.tsx              # Landing page
    │   │   ├── layout.tsx            # Root layout (Clerk + Convex)
    │   │   ├── editor/page.tsx       # Monaco code editor
    │   │   ├── snippets/
    │   │   │   ├── page.tsx          # Community snippets list
    │   │   │   └── [id]/page.tsx     # Snippet detail + comments
    │   │   ├── dashboard/page.tsx    # User analytics dashboard
    │   │   ├── history/page.tsx      # Execution history
    │   │   ├── profile/page.tsx      # User profile
    │   │   ├── pricing/page.tsx      # Subscription plans
    │   │   ├── subscription/page.tsx # Subscription redirect
    │   │   ├── login/page.tsx        # → redirects to /sign-in
    │   │   ├── register/page.tsx     # → redirects to /sign-up
    │   │   ├── sign-in/[[...sign-in]]/page.tsx
    │   │   ├── sign-up/[[...sign-up]]/page.tsx
    │   │   └── api/
    │   │       ├── execute/route.ts          # Code execution (Judge0 + Piston)
    │   │       ├── snippets/route.ts         # Snippet CRUD
    │   │       ├── snippets/[id]/route.ts    # Single snippet
    │   │       ├── snippets/[id]/comments/   # Comments API
    │   │       ├── user/stats/route.ts       # Dashboard stats
    │   │       ├── user/history/route.ts     # Execution history
    │   │       ├── subscription/route.ts     # Subscription status
    │   │       ├── subscription/checkout/    # Lemon Squeezy checkout
    │   │       └── webhooks/lemonsqueezy/    # Payment webhook
    │   │
    │   ├── components/
    │   │   ├── Navbar.tsx            # Sticky nav with auth
    │   │   ├── Sidebar.tsx           # Collapsible sidebar
    │   │   ├── SnippetCard.tsx       # Snippet grid card
    │   │   ├── CommentSection.tsx    # Comments with markdown + code blocks
    │   │   ├── LanguageSelector.tsx  # Language picker with premium locks
    │   │   ├── SaveSnippetModal.tsx  # Save code as snippet modal
    │   │   └── ConvexClientProvider  # Convex React context
    │   │
    │   └── lib/
    │       ├── judge0.ts     # Judge0 API integration
    │       ├── database.ts   # Convex HTTP API helpers
    │       ├── languages.ts  # Language definitions + default code
    │       ├── api.ts        # Client-side API utilities
    │       ├── types.ts      # TypeScript interfaces
    │       ├── hooks.ts      # Custom React hooks
    │       ├── auth.ts       # Auth helpers
    │       └── safe-auth.tsx # Clerk wrapper (graceful degradation)
    │
    └── convex/
        ├── schema.ts         # Database schema
        ├── users.ts          # User mutations/queries
        ├── snippets.ts       # Snippet CRUD + search + stars
        ├── comments.ts       # Comment CRUD
        ├── execution.ts      # Execution history
        ├── subscriptions.ts  # Subscription management
        └── http.ts           # HTTP action handlers
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** 20+ (`node --version`)
- **npm** 9+ (`npm --version`)

### 1. Clone and Install

```bash
cd "c:\Users\DELL\Downloads\cloud-based-online-ide\frontend"
npm install
```

### 2. Configure Environment Variables

```bash
# Copy the example env file
copy .env.example .env.local
```

Edit `.env.local` with your actual keys (see [Service Setup](#-service-setup) below).

### 3. Run Development Server

```bash
# Terminal 1: Start Next.js
npm run dev

# Terminal 2 (optional): Start Convex dev server
npm run convex:dev
```

Open [http://localhost:3000](http://localhost:3000) 🎉

> **Note:** The app works without any API keys in "demo mode":
> - Code execution uses the free Piston API (JavaScript/HTML work out of the box)
> - Authentication, snippets, and history require their respective services

---

## ⚙️ Service Setup

### 🔑 Clerk Authentication (User Accounts)

1. Go to [https://dashboard.clerk.com](https://dashboard.clerk.com)
2. Click **Create Application** → choose **Next.js**
3. Copy from **API Keys** section:
   ```
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
   CLERK_SECRET_KEY=sk_test_...
   ```

### 🗄️ Convex Database (Snippets + History)

1. Go to [https://dashboard.convex.dev](https://dashboard.convex.dev)
2. Click **New Project** → name it (e.g., `codeforge`)
3. In your terminal:
   ```bash
   cd frontend
   npx convex dev
   ```
4. Copy the generated URL to:
   ```
   NEXT_PUBLIC_CONVEX_URL=https://your-project.convex.cloud
   ```

### ⚡ Judge0 Code Execution (Recommended)

Without Judge0, the app falls back to [Piston](https://github.com/engineer-man/piston) (the public Piston API can be unreliable).

1. Go to [https://rapidapi.com/judge0-official/api/judge0-ce](https://rapidapi.com/judge0-official/api/judge0-ce)
2. Sign up for free (**50 free requests/day**)
3. Subscribe and copy your **RapidAPI Key**:
   ```
   RAPIDAPI_KEY=your_rapidapi_key
   ```

> **Self-Hosting Judge0:** See the [Judge0 docs](https://github.com/judge0/judge0/blob/master/CHANGELOG.md) to self-host with unlimited executions.

### 💳 Lemon Squeezy Payments (Premium Subscriptions)

1. Create an account at [https://app.lemonsqueezy.com](https://app.lemonsqueezy.com)
2. Create a **Store** and a **Product** with two variants:
   - **Pro** – Monthly subscription ($9/month)
   - **Lifetime** – One-time payment ($79)
3. Go to **Settings → API** → create an API key
4. Go to **Settings → Webhooks** → add your webhook URL:
   ```
   https://yourdomain.com/api/webhooks/lemonsqueezy
   ```
   Subscribe to events: `order_created`, `subscription_created`, `subscription_updated`, `subscription_cancelled`, `subscription_expired`

5. In your checkout URL, pass the Clerk user ID in custom data:
   ```
   https://app.lemonsqueezy.com/checkout/buy/VARIANT_ID?checkout[custom][clerk_user_id]=USER_CLERK_ID
   ```

6. Add to `.env.local`:
   ```
   LEMON_SQUEEZY_API_KEY=...
   LEMON_SQUEEZY_STORE_ID=...
   LEMON_SQUEEZY_WEBHOOK_SECRET=...
   NEXT_PUBLIC_LEMON_SQUEEZY_PRO_VARIANT_ID=...
   NEXT_PUBLIC_LEMON_SQUEEZY_LIFETIME_VARIANT_ID=...
   ```

---

## 🌐 Available Pages

| Route | Description | Auth Required |
|-------|-------------|:---:|
| `/` | Landing page with hero, features, languages | ❌ |
| `/editor` | Monaco IDE with code execution | ❌ (⚠️ save needs auth) |
| `/snippets` | Community snippet browser with search/filter | ❌ |
| `/snippets/[id]` | Snippet detail with Monaco viewer + comments | ❌ |
| `/dashboard` | Analytics: stats, language breakdown, history | ✅ |
| `/history` | Full execution history with filters | ✅ |
| `/profile` | User profile with snippets | ✅ |
| `/pricing` | Plans comparison + FAQ | ❌ |
| `/subscription` | Subscription management | ✅ |
| `/sign-in` | Clerk sign-in (Hosted or modal) | ❌ |
| `/sign-up` | Clerk sign-up | ❌ |

---

## 🗄️ Database Schema

```typescript
// Convex tables (convex/schema.ts)

users {
  clerkId: string        // Clerk user ID
  name: string
  email: string
  avatarUrl?: string
  isPremium: boolean     // Pro/Lifetime subscription active
}

snippets {
  title: string
  code: string
  language: string
  ownerId: string        // Clerk user ID
  ownerName: string
  isPublic: boolean
  starCount: number
  commentCount: number
}

comments {
  snippetId: Id<"snippets">
  userId: string         // Clerk user ID
  userName: string
  content: string        // Supports code blocks (``` ... ```)
}

stars {
  snippetId: Id<"snippets">
  userId: string         // Clerk user ID
}

executionHistory {
  userId: string         // Clerk user ID
  language: string
  code: string
  output?: string
  error?: string
  status: "success" | "error"
  executionTime: number  // milliseconds
}

subscriptions {
  userId: Id<"users">
  clerkId: string
  lemonSqueezyId?: string
  status: "active" | "cancelled" | "expired" | "past_due"
  plan: "free" | "pro" | "lifetime"
  currentPeriodEnd?: string
  variantId?: string
}
```

---

## 🛡️ Security

- **Input validation** on all API routes (language whitelist, code length limits)
- **Rate limiting**: 30 executions/minute per IP (configurable)
- **Signature verification** on Lemon Squeezy webhooks (HMAC-SHA256)
- **Sandboxed execution**: Judge0/Piston run code in isolated containers
- **Premium enforcement**: Server-side language access checks
- **Auth middleware**: Protected routes via Clerk middleware (`middleware.ts`)
- **Code injection prevention**: No `eval()` or unsafe execution on the server

---

## 🚢 Deployment (Vercel)

```bash
# 1. Push to GitHub
git add .
git commit -m "feat: complete cloud IDE"
git push

# 2. Import to Vercel
# Go to https://vercel.com/new → Import Git Repository

# 3. Set environment variables in Vercel dashboard
# (Add all variables from .env.local)

# 4. Deploy Convex to production
cd frontend
npx convex deploy
```

### Vercel Environment Variables Checklist

```
✅ NEXT_PUBLIC_CONVEX_URL
✅ NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
✅ CLERK_SECRET_KEY
✅ RAPIDAPI_KEY
✅ LEMON_SQUEEZY_API_KEY
✅ LEMON_SQUEEZY_STORE_ID
✅ LEMON_SQUEEZY_WEBHOOK_SECRET
✅ NEXT_PUBLIC_LEMON_SQUEEZY_PRO_VARIANT_ID
✅ NEXT_PUBLIC_LEMON_SQUEEZY_LIFETIME_VARIANT_ID
✅ NEXT_PUBLIC_APP_URL  (set to your Vercel URL)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | Next.js 14 (App Router) |
| **Language** | TypeScript 5 |
| **Styling** | Tailwind CSS 3 |
| **Editor** | Monaco Editor (`@monaco-editor/react`) |
| **Database** | Convex (reactive, serverless) |
| **Auth** | Clerk |
| **Payments** | Lemon Squeezy |
| **Code Execution** | Judge0 CE (primary) + Piston (fallback) |
| **Fonts** | Inter + JetBrains Mono (Google Fonts) |

---

## 📦 Available Scripts

```bash
npm run dev          # Start development server (localhost:3000)
npm run build        # Build production bundle
npm run start        # Run production build
npm run lint         # ESLint check
npm run convex:dev   # Start Convex dev server (hot reload)
npm run convex:deploy # Deploy Convex functions to production
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Editor not loading | Monaco requires SSR disabled; already configured with `dynamic()` |
| Code execution fails | Check Piston/Judge0 connectivity; look at browser Network tab |
| Auth not working | Ensure `pk_test_` or `pk_live_` keys are set in `.env.local` |
| Snippets not saving | Run `npx convex dev` and confirm `NEXT_PUBLIC_CONVEX_URL` is set |
| Payments not activating | Verify Lemon Squeezy webhook URL and `LEMON_SQUEEZY_WEBHOOK_SECRET` |
| `Hydration Error` | Clear `.next` folder: `rm -rf .next` then `npm run dev` |

---

## 📄 License

MIT © CodeForge 2024 — Built for developers, by developers.
