<div align="center">
  <h1>Genesis 2.0 ✦</h1>
  <p><strong>Institutional-grade equity analytics platform for Indian retail traders and quants.</strong></p>
  <p>Think Bloomberg Terminal meets a quant hedge fund dashboard.</p>
</div>

---

## ⚡ Overview

Genesis is a high-performance, real-time web application designed to bring institutional-level market data, technical analysis, and machine learning capabilities to individual traders. Built with an uncompromising focus on a premium "OLED-dark" terminal aesthetic and ultra-low latency data processing.

## 🚀 Key Features

- **Live Market Telemetry**: Real-time Nifty 50, Sensex, and individual stock tracking via Yahoo Finance v8 proxy.
- **Microstructure Engine (VPVR & Delta)**: Deep dive into volume profile (Point of Control, Value Area) and order flow delta analysis.
- **Macrostructure Engine (SMC)**: Automated Smart Money Concepts detection including Fair Value Gaps (FVG), Break of Structure (BOS), and liquidity pools.
- **Machine Learning Lab**: Serverless predictive models (Random Forest, LSTM, Linear Regression) for forecasting and backtesting equity performance.
- **Gemini AI Market Briefs**: Automated synthesis of live news feeds and portfolio data into actionable intelligence briefs powered by Google's Gemini 1.5 Flash.
- **Portfolio Management**: Secure cloud-synced portfolio tracking backed by PostgreSQL and Firebase Auth.

## 🛠 Tech Stack

- **Framework**: Next.js 16.2.9 (App Router + Turbopack)
- **Runtime**: React 19
- **Styling**: Tailwind CSS v4 + Custom OLED CSS Variables
- **Charting**: TradingView lightweight-charts v5.2.0
- **State Management**: Zustand (with localStorage persistence)
- **Database**: PostgreSQL (Neon.tech) + `pg` driver
- **Authentication**: Firebase Client Auth + Firebase Admin SDK
- **AI Integration**: `@google/generative-ai` (Gemini 1.5 Flash)

## 💻 Running Locally

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/genesis2.0.git
cd genesis2.0
```

### 2. Install dependencies
```bash
npm install
```

### 3. Environment Setup
Create a `.env.local` file in the root directory and populate it with the following keys:
```env
# Google Gemini
GEMINI_API_KEY=

# Neon PostgreSQL
DATABASE_URL=

# Firebase Admin (Server-side)
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

# Firebase Client
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
```

### 4. Start the development server
```bash
npm run dev
```
Navigate to `http://localhost:3000` to access the terminal.

## 📐 Design Philosophy

Genesis strictly adheres to an "OLED Terminal" aesthetic:
- **Colors**: True black (`#000000`) base, subtle panel borders (`#1f1f1f`), and stark indicator accents (Neon Green, Crimson Red, Amber).
- **Typography**: Space Grotesk for display headers, JetBrains Mono for all market data, and Inter for readable prose.
- **Layout**: High-density data visualization without compromising on whitespace and structural hierarchy.

## 📄 License
MIT License
