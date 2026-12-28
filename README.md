# ChatGPT Clone

This repository contains a React/Vite frontend and an Express/MySQL backend. They are deployed as separate services; the frontend calls the backend over its public HTTPS URL.

## Run locally

1. Create a MySQL database and run [`Backend/db/schema.sql`](Backend/db/schema.sql).
2. Copy `Backend/.env.example` to `Backend/.env` and set the database credentials and Gemini API key.
3. In `Backend/`, run `npm install` and `npm start`.
4. In `Frontend/`, run `npm install`, then `npm run dev`.

The API listens on port `3001` by default. Its health endpoint is `http://localhost:3001/health`.

## Deploy

Deploy `Backend/` and `Frontend/` as separate services. Set each service's project/root directory to its corresponding folder.

### Backend service

- Install command: `npm install`
- Start command: `npm start`
- Health check path: `/health`
- Configure these environment variables in the hosting dashboard:
  - `PORT`: usually assigned by the hosting platform; the app uses `3001` only as a local/default port.
  - `FRONTEND_URL`: the public frontend origin, such as `https://your-app.example.com`. Multiple allowed origins can be comma-separated.
  - `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`: credentials for a MySQL database reachable from the backend service.
  - `GEMINI_API_KEY`: server-side Gemini API key. Do not expose it in frontend variables.
  - `GEMINI_MODEL`: optional; set only to a model available to your Gemini API key.

Create the hosted database and apply [`Backend/db/schema.sql`](Backend/db/schema.sql) before starting the service. Keep the database credentials and Gemini key in the backend's secret/environment settings, never in source control.

### Frontend service

- Install command: `npm install`
- Build command: `npm run build`
- Publish/output directory: `dist`
- `VITE_API_BASE_URL` can be set to the backend's public origin (no `/api` suffix). If it is unset in production, the frontend defaults to `https://backend-bg5g.vercel.app`.

Vite embeds `VITE_API_BASE_URL` into the frontend at build time. Set it before building or redeploy after changing it. The backend's `FRONTEND_URL` must match the deployed frontend origin so browser requests pass CORS checks.

After deployment, verify the backend's `/health` endpoint returns `{"status":"ok"}`, then open the frontend and test loading and sending a conversation.
