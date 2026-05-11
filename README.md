# ✨ Lumière Beauty — Luxury Beauty E-Commerce Platform

A modern full-stack luxury beauty and skincare ecommerce platform built with a scalable pnpm monorepo architecture.

Designed with  AI-powered recommendations, loyalty rewards, and a complete customer/admin experience.

---

# 🌟 Features

- Full-featured luxury ecommerce storefront
- AI-powered skincare quiz & beauty assistant
- Secure JWT authentication
- Cart & checkout flow
- Loyalty rewards system
- Admin dashboard with analytics
- Product reviews & wishlist
- Animated modern UI/UX
- Responsive mobile-first design
- Voice-enabled AI chat assistant
- PostgreSQL database with Drizzle ORM
- OpenAPI-based API generation

---

# 🛠 Tech Stack

## Frontend
- React
- TypeScript
- Vite
- Wouter
- TanStack Query
- Framer Motion
- Recharts

## Backend
- Express 5
- Node.js 24
- PostgreSQL
- Drizzle ORM
- Zod Validation
- JWT Authentication
- bcryptjs

## Monorepo & Tooling
- pnpm workspaces
- esbuild
- Orval API code generation

## AI Integrations
- Anthropic Claude
- OpenAI Whisper Transcription

---

# 📁 Monorepo Structure

```bash
apps/
  web/
  api-server/

lib/
  db/
  api-client-react/
  api-spec/
```

---

# 🚀 Getting Started

## 1. Clone Repository

```bash
git clone https://github.com/Fama-02/EcommerceStore.git
cd EcommerceStore
```

## 2. Install Dependencies

```bash
pnpm install
```

## 3. Setup Environment Variables

Create a `.env` file:

```env
DATABASE_URL=
JWT_SECRET=

AI_INTEGRATIONS_ANTHROPIC_API_KEY=
AI_INTEGRATIONS_ANTHROPIC_BASE_URL=

AI_INTEGRATIONS_OPENAI_API_KEY=
AI_INTEGRATIONS_OPENAI_BASE_URL=
```

---

# 🗄 Database

Push schema changes:

```bash
pnpm --filter @workspace/db run push
```

---

# ▶️ Development

Run frontend + backend:

```bash
pnpm dev
```

Run API server only:

```bash
pnpm --filter @workspace/api-server run dev
```

---

# 🔨 Build

```bash
pnpm run build
```

Typecheck:

```bash
pnpm run typecheck
```

---

# ⚡ API Code Generation

Regenerate API hooks and schemas:

```bash
pnpm --filter @workspace/api-spec run codegen
```

---

# 🔐 Authentication

- JWT access token authentication
- Refresh token stored in httpOnly cookies
- Anonymous cart sessions supported
- Secure password hashing using bcryptjs

---

# 🧠 AI Features

## AI Beauty Assistant
- Claude-powered chat assistant
- Personalized beauty/skincare guidance
- Voice-to-text support

## AI Quiz Recommendations
- 5-step skincare quiz
- Personalized product recommendations
- AI-generated reasoning & routines

---

# 🎁 Loyalty Rewards System

- Earn 1 point per $1 spent
- Redeem rewards discounts
- Tier-based membership system

## Reward Tiers

| Tier | Points |
|------|--------|
| Silver | 0–499 |
| Gold | 500–1499 |
| Platinum | 1500+ |

---

# 🛍 Store Features

## Customer Features
- Product catalog
- Advanced filters
- Wishlist
- Reviews & ratings
- Cart & checkout
- Order tracking
- Customer account dashboard

## Admin Features
- Sales analytics dashboard
- Product management
- Order management
- Customer management
- Review moderation

---

# 🎨 Design System

| Token | Value |
|---|---|
| Background | `#0a0a0a` |
| Primary | Champagne Gold |
| Accent | Dusty Rose |
| Heading Font | Cormorant Garamond |
| Body Font | Jost |

---

# 📦 Seeded Data

- 40 luxury beauty products
- 4 product categories
- Admin dashboard demo account

```txt
Email: admin@lumierebeauty.com
Password: admin123
```

---

# 📱 Pages

| Route | Description |
|---|---|
| `/` | Home |
| `/products` | Product listing |
| `/products/:slug` | Product detail |
| `/quiz` | AI skincare quiz |
| `/cart` | Shopping cart |
| `/checkout` | Checkout |
| `/auth` | Authentication |
| `/account` | User account |
| `/orders/:id` | Order tracking |
| `/admin` | Admin dashboard |

---

# 🧪 Developer Notes

- Shared package versions managed via `pnpm-workspace.yaml`
- API hooks generated via Orval
- Custom fetch handles JWT injection
- Cart sessions tracked with `x-session-id`

---

# 📄 License

This project is for educational and portfolio purposes.

---

