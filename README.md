# AI Portfolio Tracker (AI Stockfolio)

A full-stack portfolio-tracking dashboard by **Aaryan Mengi** that combines live market data with AI-generated portfolio insights.

The React frontend talks to a Python/FastAPI backend that aggregates stock data from Alpha Vantage and cryptocurrency data from CoinGecko, caches responses to respect API rate limits, computes risk metrics such as volatility and Sharpe ratio, and uses the Google Gemini API to generate portfolio insights, a chat-based investment assistant and rebalancing suggestions against target asset allocations. A Risk Lab lets users stress-test their allocation against scenarios such as a market crash or interest-rate spike, and the backend falls back gracefully when an external API or the LLM times out.

## Features

- Live stock (Alpha Vantage) and crypto (CoinGecko) market data
- Gemini-powered portfolio insights and chat assistant
- Volatility and Sharpe-ratio calculations with rebalancing suggestions
- Risk Lab stress simulations (market crash, rate spikes, inflation scenarios)
- TTL caching and rate limiting (SlowAPI, Cachetools) to stay within API quotas
- Structured JSON logging (Structlog) and graceful fallback when external APIs fail
- Dark-mode dashboard UI with Tailwind CSS, Framer Motion and Recharts

## Tech stack

- **Frontend:** React, Vite, Tailwind CSS, Framer Motion, Recharts, Lucide icons
- **Backend:** Python, FastAPI, Pydantic, httpx, pandas, NumPy
- **AI and data APIs:** Google Gemini, Alpha Vantage, CoinGecko
- **Tooling:** Docker, Docker Compose, pytest

## Architecture

The backend follows a service pattern: a finance service batches external market-data requests behind a TTL cache, a portfolio service handles valuation and allocation-drift maths, and an AI service builds the context sent to Gemini. See `FULL_PROJECT_DOCUMENTATION.md`, `AI_Stockfolio_Master_Report.md` and `DEPLOYMENT.md` in this repo for deeper notes.

## Run locally

Prerequisites: Node.js 18+, Python 3.10+, and API keys for Google Gemini and Alpha Vantage.

```bash
git clone https://github.com/Aaryanmengi80/AI-AI-STOCKFOLIO.git
cd AI-AI-STOCKFOLIO
```

Backend:

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
# Create backend/.env with GEMINI_API_KEY and ALPHA_VANTAGE_API_KEY
python -m uvicorn main:app --reload
```

Frontend (new terminal, from the repo root):

```bash
npm install
npm run dev
```

Then open http://localhost:5173. A `docker-compose.yml` and `Dockerfile.frontend` are also included for containerised runs.

## What I learned

Building this taught me how to design a resilient API layer around rate-limited third-party services: caching, fallbacks and structured logging matter as much as the happy path. It also gave me hands-on practice combining a typed FastAPI backend with a React dashboard and an LLM feature that degrades gracefully instead of breaking the page.

## Author

Aaryan Mengi — https://github.com/Aaryanmengi80
