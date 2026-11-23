# Environment Configuration

This guide walks through configuring `frontend/.env.local` and `backend/.env` for StealOR. Before filling in these files, complete the external service setups below to collect the required credentials.

## Quick Reference: Where to Get Each Credential

| Credentials Needed | Setup Guide (Wiki) | Video Walkthrough |
| :--- | :--- | :--- |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | [Google Sign-In Setup Guide](Google-Sign-In-Setup-Guide) | [OAuth Setup Video](https://youtu.be/qvvXBzdTTwE?si=tfnRrG7pHchbtqlU) |
| `MONGODB_URI` | [MongoDB Atlas Setup](MongoDB-Atlas-Setup) | [MongoDB Setup Video](https://youtu.be/jHJ_nUYFxpc) |
| `VERTEX_AI_PROJECT_ID`, `sa-key.json` | [Vertex AI Setup](Vertex-AI-Setup) | [AI Setup Video](https://youtu.be/tOHYyQhqm3k) |
| `AUTH_SECRET`, `TOR_PROXY_SECRET` | Generated locally (see Step 1 below) | — |

---

## Step 1: Generate Shared Secrets

Generate **two separate** random 32-byte base64 strings — one for `AUTH_SECRET` and one for `TOR_PROXY_SECRET`:

```bash
# macOS / Linux / Git Bash
openssl rand -base64 32
```

```powershell
# Windows PowerShell (using Node.js)
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

> **Important:** `TOR_PROXY_SECRET` **must be identical** in both `frontend/.env.local` and `backend/.env`.

---

## Step 2: Frontend Environment (`frontend/.env.local`)

From the repository root, copy the example template
Fill in `frontend/.env.local`:

```env
# NextAuth v5 - Google OAuth Provider
GOOGLE_CLIENT_ID=your-google-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret

# Auth.js v5 secret (generated in Step 1)
AUTH_SECRET=your-auth-secret

# Base URL of the Next.js app (local dev & Docker)
NEXTAUTH_URL=http://localhost:3000

# Express backend URL used by browser-side requests
NEXT_PUBLIC_API_URL=http://localhost:5000

# Shared secret between Next.js API routes and Express backend (must match backend/.env)
TOR_PROXY_SECRET=YOUR_SHARED_BACKEND_SECRET

# Backend URL used by Next.js server-side proxy routes
INTERNAL_API_URL=http://localhost:5000
```

### Frontend Variable Notes
* **`GOOGLE_CLIENT_ID` & `GOOGLE_CLIENT_SECRET`:** Obtain these from Google Cloud Console after configuring authorized origins (`http://localhost:3000`) and redirect URIs (`http://localhost:3000/api/auth/callback/google`). Follow the [Google Sign-In Setup Guide](Google-Sign-In-Setup-Guide) or watch the [OAuth Setup Video](https://youtu.be/qvvXBzdTTwE?si=tfnRrG7pHchbtqlU).
* **`INTERNAL_API_URL`:** Keep as `http://localhost:5000` for manual local runs. When running via Docker Compose, the container automatically overrides this to `http://backend:5000`.
* **`NEXTAUTH_URL`:** If you use `127.0.0.1` instead of `localhost` for manual development, update both `NEXTAUTH_URL` and your Google OAuth callback URI to match.

## Step 3: Backend Environment (`backend/.env`)

From the repository root, copy the example template:
Fill in `backend/.env`:

```env
# Server Configuration
PORT=5000

# MongoDB Atlas Connection
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>.mongodb.net/stealor_db?retryWrites=true&w=majority

# Google Cloud / Vertex AI (TOR analysis, contractor matching, and smoke test)
VERTEX_AI_PROJECT_ID=YOUR_PROJECT_ID
VERTEX_AI_LOCATION=global
VERTEX_AI_MODEL=gemini-2.5-flash
GOOGLE_APPLICATION_CREDENTIALS=./keys/sa-key.json

# Public e-GP project-service fallback used when the primary price ZIP lookup is empty
EGP_PROJECT_SERVICE_API_KEY=replace-with-current-egp-project-service-key

# Email Notification (optional for local dev, required for deadline reminder emails)
EMAIL_USER=
EMAIL_APP_PASSWORD=
APP_URL=http://localhost:3000

# Automatic in-system TOR analysis and contractor matching (default: enabled)
# Set to false to pause background AI requests during local testing
MATCHING_AUTOMATION_ENABLED=true

# Shared secret matching frontend/.env.local
TOR_PROXY_SECRET=YOUR_SHARED_BACKEND_SECRET
```

### Backend Variable Notes
* **`MONGODB_URI`:** Get your cluster connection string and make sure your IP is whitelisted in Network Access. Follow the [MongoDB Atlas Setup](MongoDB-Atlas-Setup) guide or watch the [MongoDB Setup Video](https://youtu.be/jHJ_nUYFxpc).
* **`VERTEX_AI_*` & `GOOGLE_APPLICATION_CREDENTIALS`:** Save the downloaded Google Cloud service-account JSON key to `backend/keys/sa-key.json`. Docker Compose mounts `./backend/keys` to `/app/keys`, so `./keys/sa-key.json` works for both Docker and manual runs. Follow the [Vertex AI Setup](Vertex-AI-Setup) guide or watch the [AI Setup Video](https://youtu.be/tOHYyQhqm3k).
* **`EGP_PROJECT_SERVICE_API_KEY`:** Used as a fallback when the primary e-GP price-estimate ZIP lookup is empty.
* **`EMAIL_USER`, `EMAIL_APP_PASSWORD`, `APP_URL`:** Used for sending automated email notifications and generating links back to the frontend.
* **`MATCHING_AUTOMATION_ENABLED`:** Scans every 60 seconds (up to 2 TORs per tick). Set to `false` if you want to avoid background Vertex AI calls while developing locally.

## Step 4: Verify Your Configuration

1. **Apply changes in Docker:** Whenever you edit `.env` or `.env.local`, run `docker compose up -d` (not just `restart`) so containers reload the updated environment variables.
2. **Verify MongoDB connection:** Open `http://localhost:5000/health` and confirm `"mongoState": 1`.
3. **Verify Vertex AI connection:** From the repository root, run:
   ```bash
   cd backend && npm run smoke:vertex
   ```

> **Security Reminder:** Never commit `frontend/.env.local`, `backend/.env`, or `backend/keys/sa-key.json` to Git.