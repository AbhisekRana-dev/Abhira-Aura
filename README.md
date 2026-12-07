# Abhira&Aura

Independent source repository for the Abhira&Aura online store.

## Project structure

- `hoop-heart-frontend/` — React + Vite storefront
- `backend/` — Node.js/Express API backed by PostgreSQL
- `backend/migrations/001_initial_schema.sql` — PostgreSQL schema

## Database

The backend uses PostgreSQL only. It does not use a `db.json` file or JSON Server.

Set the `DATABASE_URL` environment variable to your PostgreSQL connection string before starting the API. On startup, the API applies the idempotent SQL schema from `backend/migrations/001_initial_schema.sql`, then connects to PostgreSQL.

Do not commit database passwords, API keys, production connection strings, or local `.env` files.

## Run locally

Frontend:
```bash
cd hoop-heart-frontend
npm install
npm run dev
```

Backend:
```bash
cd backend
npm install
# Set DATABASE_URL in your shell or local .env first.
npm start
```

Live store: https://abhira-aura-store.onrender.com/
