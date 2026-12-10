# Enterprise NexPay AI — Real-Time Fintech & Fraud Detection Platform

[![Live Demo](https://img.shields.io/badge/Live_Demo-enterprise--nexpay--ai.vercel.app-0EA5E9?style=for-the-badge&logo=vercel&logoColor=white)](https://enterprise-nexpay-ai.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![XGBoost](https://img.shields.io/badge/ML-XGBoost-189AB4?style=for-the-badge)](https://xgboost.readthedocs.io/)

Full-stack fintech platform combining a **Next.js 16 + Recharts** analytics dashboard with a **FastAPI** serverless backend and an **XGBoost** fraud detection pipeline for real-time transaction monitoring and risk scoring.

## Architecture & Tech Stack

- **Frontend (`src/app/`)**: Next.js 16 (`React 19`), TypeScript, Tailwind CSS v4, Axios, and Recharts interactive transaction telemetry charts.
- **Backend API (`api/`)**: FastAPI (`api/index.py`) deployed via Vercel Python runtime (`vercel.json` rewrites `/api/(.*)`), SQLAlchemy ORM (`pg8000`), Pydantic schemas, and JWT OAuth2 authentication (`PyJWT`).
- **ML Pipeline (`api/ai/train_xgboost.py`)**: Trains an `XGBClassifier` over transaction amount, transaction type, geographic indicator (`local`/`international`), and user velocity, persisting `xgboost_fraud.pkl`, paired with real-time rule + risk scoring in `/api/v1/transactions`.

## API Endpoints

- `POST /api/v1/auth/register` — Register user account
- `POST /api/v1/auth/login` — Issue OAuth2 JWT bearer token
- `GET /api/v1/transactions` — Retrieve authenticated user transaction history
- `POST /api/v1/transactions` — Score and persist transaction with real-time fraud flag

## Local Development

```bash
# Install frontend dependencies
npm install
npm run dev

# Optional: retrain XGBoost fraud classifier
pip install -r requirements.txt
python api/ai/train_xgboost.py
```
