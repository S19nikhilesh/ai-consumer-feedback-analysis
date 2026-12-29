# FeedbackAI — AI Consumer Feedback Analysis

**🔗 Live:** [ai-consumer-feedback-analysis.vercel.app](https://ai-consumer-feedback-analysis.vercel.app/)

Full-stack web app that uploads consumer feedback (CSV) and uses AI to extract sentiment, issue categories, and actionable insights.

## Features

- **Auth** — JWT-based signup/login, protected routes
- **CSV Upload** — drag & drop, 5 MB limit, client-side validation
- **AI Analysis** — sentiment (Positive / Negative / Neutral), issue categories, AI-generated insights (Gemini via backend)
- **Dashboard** — stat cards, sentiment distribution, category × sentiment bar chart (Recharts)
- **Review Explorer** — search, sentiment filter, category filter, pagination
- **Analysis History** — list, search, view, delete datasets
- **Profile Settings** — update name/email

## Tech Stack

**Frontend:** React 19, Parcel, Tailwind CSS v4, react-router-dom v6, Recharts, Lucide React  
**Backend:** Node.js, Express, MongoDB, Gemini API, JWT *(private repo)*

## Architecture

- **Frontend** (this repo) — React SPA, calls the deployed API
- **Backend** — Express API + MongoDB + Gemini integration *(private repo)*

### Pages

| Route | Description |
|---|---|
| `/login`, `/signup` | Public auth pages |
| `/` | Dashboard — overview of latest analysis |
| `/upload` | CSV upload |
| `/analysis` | Sentiment, categories, AI insights, review explorer |
| `/analysis/processing` | Analysis progress screen |
| `/history` | Previous analyses with delete |
| `/settings` | Profile settings |

### Backend endpoints used

- `POST /api/auth/signup`, `POST /api/auth/login`
- `POST /api/datasets/upload`
- `GET /api/datasets`, `GET /api/datasets/:id`, `DELETE /api/datasets/:id`
- `PUT /api/auth/profile` (update profile)

## Setup

```bash
npm install
npm run dev
