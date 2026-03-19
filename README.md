# Bharat-Insight 🌱 AI Driven Data Platform

A production-ready, dark-mode SaaS analytics application tailored for Indian Government datasets, built completely on the Next.js App Router paradigm.

![Bharat-Insight](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=1200&q=80) 
*(Example Data Visualization Splash)*

## ✨ Key Features
* **Virtual Data Grids**: Smooth 60FPS scrolling across 100k+ rows utilizing `TanStack Virtual`.
* **Gemini Co-Pilot**: Integrated token-by-token streaming AI analysis directly in the analytics pane.
* **Instant Multi-Tenancy**: Dynamic UI theme and scope switching (Health / Education / Agriculture) leveraging Zustand.
* **Command Palette Native**: Navigate the entire platform with absolute speed via `Cmd+K`.
* **Zero-CLS Layouts**: Native skeleton loading layouts implemented on all grids.
* **Supabase Authentication**: Edge-ready SSR middleware route protection.

## 🛠️ Stack Architecture
* **Framework:** Next.js 14 (App Router, Server Components + Edge API)
* **Design System:** Tailwind CSS v4, Framer Motion, Glassmorphism 
* **State & Data:** Zustand (Global State), TanStack Query (Server State), TanStack Table
* **Auth & DB:** Supabase 
* **AI Provider:** Google Gemini API (`gemini-1.5-pro-latest`) via Vercel AI SDK

## ⚙️ Quick Start

### 1. Clone & Install
```bash
git clone <your-repo>
cd bharat-insight
npm install
```

### 2. Configure Environment variables
Create a `.env.local` to link the database and LLM API:
```env
NEXT_PUBLIC_SUPABASE_URL=your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=ey...
GOOGLE_GENERATIVE_AI_API_KEY=AIzaSy...
```

### 3. Run Development Server
```bash
npm run dev
```

Navigate to [http://localhost:3000](http://localhost:3000). You will be greeted by the SaaS Landing page. Click "Go to Dashboard" to enter the analytics suite.

### 4. Build for Production (Vercel)
```bash
npm run build
npm start
```
The `/api/chat/route.ts` is configured with `export const runtime = 'edge';` for instant Vercel AI latency globally.
