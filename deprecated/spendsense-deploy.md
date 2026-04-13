> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: spendsense-deploy
description: "SpendSense deployment, infrastructure, and DevOps. MANDATORY TRIGGERS: Deploying SpendSense, Railway issues, Vercel issues, Docker problems, environment variables, CORS errors, database migrations, health checks failing, build errors, deployment logs, PWA installation, Clerk auth setup, SSL, domains, or any infrastructure/hosting question related to the finance app. Also trigger when someone mentions 'deploy', 'hosting', 'production', 'staging', or 'server' in the context of SpendSense."
---

# SpendSense Deployment Skill

This skill contains everything needed to deploy, debug, and maintain SpendSense infrastructure. It eliminates guesswork around environment setup, common errors, and deployment workflows.

## Architecture Overview

```
[User's Phone/Browser]
        │
        ▼
[Vercel - Frontend]  ←→  [Railway - Backend]
  Next.js 15              FastAPI + Uvicorn
  Clerk Auth JS           ├── PostgreSQL 16
  PWA + Service Worker    ├── Redis 7
                          └── Alembic Migrations
```

## Deployment Targets

### Frontend → Vercel
- **Root directory**: `spendsense/frontend`
- **Framework**: Next.js (auto-detected)
- **Build command**: `npm run build`
- **Install command**: `npm install`
- **Output directory**: `.next`

### Backend → Railway
- **Root directory**: `spendsense/backend` (THIS IS THE #1 ISSUE — must be set correctly)
- **Builder**: Dockerfile
- **Start command** (from railway.json): `alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port $PORT --workers 2`
- **Health check**: `GET /health`

## Environment Variables

### Backend (Railway)

```bash
# Required - Database
SPENDSENSE_DATABASE_URL=postgresql://user:pass@host:port/dbname  # From Railway Postgres addon

# Required - Cache
SPENDSENSE_REDIS_URL=redis://default:pass@host:port             # From Railway Redis addon

# Required - Security
SPENDSENSE_SECRET_KEY=<random-64-char-string>                    # python3 -c "import secrets; print(secrets.token_urlsafe(32))"

# Required - Auth
SPENDSENSE_CLERK_SECRET_KEY=sk_test_...                          # From Clerk dashboard
SPENDSENSE_CLERK_API_URL=https://api.clerk.com                   # Or your Clerk frontend API

# Required - AI (at least one)
SPENDSENSE_ANTHROPIC_API_KEY=sk-ant-...                          # Claude for chat
SPENDSENSE_OPENAI_API_KEY=sk-...                                 # OpenAI for classification

# Required - CORS
SPENDSENSE_CORS_ORIGINS=["https://your-app.vercel.app"]          # Must include Vercel URL

# Optional
SPENDSENSE_DEBUG=false
SPENDSENSE_LOG_LEVEL=INFO
SPENDSENSE_OLLAMA_BASE_URL=http://localhost:11434                # Local AI fallback
```

### Frontend (Vercel)

```bash
NEXT_PUBLIC_API_URL=https://your-backend.up.railway.app          # Railway backend URL
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...                    # From Clerk dashboard
CLERK_SECRET_KEY=sk_test_...                                     # For server-side auth
```

## Common Deployment Issues & Fixes

### "Railpack could not determine how to build the app"
**Cause**: Railway is looking at the repo root instead of `spendsense/backend`.
**Fix**: Railway → Service → Settings → Source section → Root Directory → set to `spendsense/backend`.
**If you can't find Root Directory**: Delete the service, create a new one from GitHub, and set root directory during initial setup.

### CORS errors in browser console
**Cause**: Backend's SPENDSENSE_CORS_ORIGINS doesn't include the frontend URL.
**Fix**: Update the variable to include the exact Vercel URL (with https://, no trailing slash).
```bash
SPENDSENSE_CORS_ORIGINS=["https://spendsense-abc123.vercel.app"]
```

### Clerk auth "Invalid token" or 401 errors
**Cause**: Mismatched Clerk keys between frontend and backend, or wrong API URL.
**Fix**: Ensure `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` (frontend) and `SPENDSENSE_CLERK_SECRET_KEY` (backend) are from the SAME Clerk application.

### Database migration fails on deploy
**Cause**: `SPENDSENSE_DATABASE_URL` not set, or Postgres addon not provisioned.
**Fix**:
1. Ensure Railway has a Postgres addon attached to the project
2. Copy the `DATABASE_URL` from the Postgres service's Variables tab
3. Set it as `SPENDSENSE_DATABASE_URL` on the backend service

### Health check failing (Railway restarts in loop)
**Cause**: Backend crashes on startup (usually missing env vars or bad database URL).
**Fix**: Check Railway deploy logs. Look for Python tracebacks. Most common:
- `sqlalchemy.exc.OperationalError` → bad database URL
- `KeyError: 'SPENDSENSE_...'` → missing required env var
- `ModuleNotFoundError` → requirements.txt issue, check Dockerfile

### Frontend shows demo data instead of real data
**Cause**: `NEXT_PUBLIC_API_URL` not set, or backend isn't running.
**Fix**: Set the variable to the Railway backend URL. The hybrid data provider automatically tries the backend first and falls back to demo data silently.

### PWA not installable on phone
**Cause**: Missing HTTPS, bad manifest, or service worker not registered.
**Fix**: Vercel provides HTTPS automatically. Check that `/manifest.json` and `/sw.js` are accessible. On iOS, use Safari (not Chrome) → Share → Add to Home Screen.

## Deployment Workflow

### First Deploy
1. Push code to GitHub
2. Railway: New Project → Deploy from GitHub → set root to `spendsense/backend` → add Postgres & Redis addons → set env vars → deploy
3. Wait for health check to pass
4. Vercel: New Project → Import repo → set root to `spendsense/frontend` → set env vars → deploy
5. Update Railway's `SPENDSENSE_CORS_ORIGINS` with the Vercel URL
6. Redeploy backend

### Subsequent Deploys
Both Railway and Vercel auto-deploy on git push to main. Just push and wait.

### Rolling Back
- **Railway**: Deployments tab → click on a previous successful deployment → Redeploy
- **Vercel**: Deployments tab → click the three dots on a previous deployment → Promote to Production

## Cost Monitoring

| Service | Free Tier | Expected Cost |
|---------|-----------|---------------|
| Vercel | 100GB bandwidth, serverless functions | $0/mo |
| Railway | $5 credit/mo | $5-10/mo |
| Clerk | 10,000 MAU | $0/mo |
| Anthropic | Pay per token | $3-8/mo |
| OpenAI | Pay per token | $1-3/mo |

**Total target**: $9-21/month for ~10 users.

## Local Development

```bash
# Start everything
docker-compose up -d

# Or run separately:
# Backend
cd spendsense/backend && pip install -r requirements.txt && uvicorn app.main:app --reload

# Frontend
cd spendsense/frontend && npm install && npm run dev
```

Local dev works without any API keys — Clerk auth is optional, AI falls back to rules, and the frontend falls back to demo data.
