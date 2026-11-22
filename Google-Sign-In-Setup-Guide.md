# Google Sign-In Setup Guide for Teams Cloning StealOR

StealOR already supports Google Sign-In through NextAuth. Follow the steps below to create your own Google OAuth client, configure the frontend and backend, test sign-in locally, and enable public sign-in for your deployed application. Follow the steps in order: create the Google project and OAuth client, configure public access and branding, set up the application, then test sign-in. Each team running its own copy must configure its own Google Cloud project and credentials.

## 1. Create a Google Cloud Project

1. Sign in with the Google account your team will use to manage the project. If you need an account, sign up at [Google Accounts](https://accounts.google.com/signup).

2. Open [Google Cloud Console](https://console.cloud.google.com/)

![1. Create a Google Cloud Project — screenshot 01](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-01.png)

3. Click the project selector at the top, then select New Project.

![1. Create a Google Cloud Project — screenshot 02](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-02.png)

4. Enter a project name such as StealOR Development.

![1. Create a Google Cloud Project — screenshot 03](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-03.png)

5. Click Create, then select the new project.

Google Sign-In requires an OAuth Client ID and Client Secret. You will create them in Step 3.

## 2. Configure the Google OAuth Consent Screen

1. Open Google Auth Platform by clicking APIs & Services.

![2. Configure the Google OAuth Consent Screen — screenshot 04](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-04.png)

2. Select OAuth consent screen in the left sidebar.

![2. Configure the Google OAuth Consent Screen — screenshot 05](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-05.png)

3. Click Get started if it appears, then configure the settings below.

![2. Configure the Google OAuth Consent Screen — screenshot 06](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-06.png)

| Setting | Value |
| --- | --- |
| Branding → App name | The name shown during sign-in, such as StealOR Development |
| Branding → User support email | Your team's support email address |
| Contact information | The email address your team uses to receive notifications from Google |
| Audience | Select External |
| Data Access | Use the basic sign-in scopes openid, email, and profile. |

4. Save the settings when you are done. [Google's OAuth consent screen setup guide](https://developers.google.com/workspace/guides/configure-oauth-consent)

![2. Configure the Google OAuth Consent Screen — screenshot 07](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-07.png)

## 3. Create an OAuth Client ID and Client Secret

1. As shown in the screenshot above, click Create OAuth client.

2. Select Web application.

3. Enter a name such as StealOR Local Development.

4. Enter the URLs in the table below, then click Create.

| Field | Value |
| --- | --- |
| Authorized JavaScript origins | http://localhost:3000 |
| Authorized redirect URIs | http://localhost:3000/api/auth/callback/google |

![3. Create an OAuth Client ID and Client Secret — screenshot 08](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-08.png)

5. Save the Client ID and Client Secret in your team's secret manager. You will use them to configure the frontend in Step 8.

After sign-in, Google redirects the user to NextAuth on frontend port 3000. The redirect URI must match the app's actual URL, including the protocol, hostname, port, and path. [Google's OAuth guide for web applications](https://developers.google.com/identity/protocols/oauth2/web-server)

## 4. Enable Public Sign-In and Publish Branding

Follow this section to configure an **External** application in **In production** mode before continuing with the application setup. Prepare a public website and domain for branding verification first; if those are not available yet, continue with the local setup and return to the branding steps once they are ready. Publishing your team's Google project does not configure other teams' cloned copies automatically.

### 4.1. Prepare Your Public Website and Domain

1. Deploy your application on an HTTPS domain your team controls, such as `https://your-domain.com`.
2. Provide a public homepage that identifies and describes the application. A page containing only a login form is insufficient for brand verification.
3. Publish a Privacy Policy describing how the application accesses, uses, stores, and shares Google user data, and link it from the homepage. Provide a Terms of Service page as required by the Branding form and Google's production guidance.
4. Verify ownership of the domain through Google Search Console as required for brand verification. Add it under **Google Auth Platform → Branding → Authorized domains**.

Do not enter localhost as your public homepage or use it to demonstrate ownership of a public domain. Keep localhost callback URLs in the development OAuth client.

### 4.2. Configure the Production OAuth Client

1. Go to **Google Auth Platform → Clients** and create a separate **Web application** client for production.
2. Set **Authorized JavaScript origins** to `https://your-domain.com`.
3. Set **Authorized redirect URIs** to `https://your-domain.com/api/auth/callback/google`.
4. Store the new Client ID and Client Secret securely.
5. Keep these production credentials for Step 8. Use the local-development client from Step 3 when running on localhost.
6. When you reach Steps 8–9, use your deployed frontend URL for `NEXTAUTH_URL` and `APP_URL`, and backend addresses appropriate to your hosting setup. Do not use localhost values in a public deployment.

Replace `your-domain.com` with your actual domain. The current repository's Docker Compose configuration is for local development; running it locally does not publish a public HTTPS website.

### 4.3. Set the Audience to In Production

1. Open **Google Auth Platform → Audience**.
2. Confirm that the user type is **External**.
3. Click **Publish app** and confirm the change.
4. Check that the publishing status is **In production**.

This enables production audience access. Google Workspace administrators and other account restrictions can still affect individual users. **Publish app** changes the audience publishing status; it does not publish your app's branding or complete scope verification.

[Google: Manage App Audience](https://support.google.com/cloud/answer/15549945?hl=en)

### 4.4. Verify and Publish Your Branding

1. Open **Google Auth Platform → Branding**.
2. Complete the app name, support email, developer contact details, homepage, Privacy Policy, Terms of Service, authorized domains, and logo if used.
3. If **Verify Branding** is shown, click it to submit the branding for review.
4. If Google reports issues, open **View issues**, correct the listed information, and request verification again.
5. When the status becomes **Ready to publish**, click **Publish branding**.
6. Publish within **7 days** of successful verification; otherwise, Google requires re-verification.
7. Confirm that your intended information appears as **Published Branding**, rather than only **Draft Branding**.

For External production apps, brand verification is required for the application name and/or logo to appear to all users on the consent screen. Publishing branding does not itself change Audience to In production. Branding and data-access verification are separate: basic `openid`, `email`, and `profile` sign-in scopes are non-sensitive; additional sensitive or restricted scopes may require a separate review. Published branding is required before requesting that data-access verification.

[Google: Manage OAuth App Branding](https://support.google.com/cloud/answer/15549049?hl=en)

## 5. Review Audience and Testing Access

Open the Audience settings and keep the user type set to **External**. If you selected **In production** in Step 4, you do not need to add test users. The following Testing instructions are an optional reference for development.

**Basic sign-in exception:** Google states that requests limited to `openid`, `email`, and `profile` do not require users to be added to the test-user list, even while the app is in Testing. This also applies to Sign in with Google. If you later request additional scopes, this exception no longer applies. The screenshots below show how to add test users when needed; they are retained for reference.

1. Open Google Auth Platform → Audience.

![5. Add Test Accounts — screenshot 09](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-09.png)

2. Under Test users, click Add users.

![5. Add Test Accounts — screenshot 10](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-10.png)

3. If test-user restrictions apply to your requested scopes, enter your teammates' Google email addresses, then save. For basic Google Sign-In only, this is optional.

[Google's audience settings guide](https://support.google.com/cloud/answer/15549945?hl=en)

## 6. Clone the Project and Install Dependencies

Replace `<repository-url>` with the Git repository URL. The commands below assume the cloned directory is named StealOR.

```bash
git clone <repository-url>
cd StealOR

cd backend
npm install

cd ../frontend
npm install

cd ..
```

After running these commands, your terminal will be back in the project root.

## 7. Generate Application Secrets

Run this command twice to generate two separate secrets.

```bash
openssl rand -base64 32
```

| Variable | Value to use | Purpose |
| --- | --- | --- |
| AUTH_SECRET | Output from the first run | Protects the NextAuth session |
| TOR_PROXY_SECRET | Output from the second run | Authenticates requests from the frontend server to the backend |

**Use the same TOR_PROXY_SECRET value in the frontend and backend.**

## 8. Configure the Frontend

1. From the project root, create frontend/.env.local from the example file.

```bash
cp frontend/.env.example frontend/.env.local
```

2. Set the following values in frontend/.env.local.

```env
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-google-client-secret

AUTH_SECRET=your-first-generated-secret
NEXTAUTH_URL=http://localhost:3000

NEXT_PUBLIC_API_URL=http://localhost:5000
INTERNAL_API_URL=http://localhost:5000

TOR_PROXY_SECRET=your-second-generated-secret
```

3. Replace the placeholders with the **Client ID** and **Client Secret** from Step 3 and the two secrets from Step 7. Use the variable names shown above because **frontend/lib/auth.ts** reads **GOOGLE_CLIENT_ID** and **GOOGLE_CLIENT_SECRET** directly.

4. Keep **GOOGLE_CLIENT_SECRET**, **AUTH_SECRET**, and **TOR_PROXY_SECRET** as server-side variables with the names shown above.

## 9. Configure the Backend and MongoDB

1. If backend/.env does not exist, create it from the example file.

```bash
cp backend/.env.example backend/.env
```

2. Set the following values in backend/.env and keep the other settings your team needs.

```env
PORT=5000
MONGODB_URI=your-working-mongodb-connection-string

TOR_PROXY_SECRET=your-second-generated-secret
APP_URL=http://localhost:3000
```

1. Set **MONGODB_URI** to a database the backend can reach. If you use MongoDB Atlas, ask the database administrator for a connection string and permission to connect.

2. Use the same **TOR_PROXY_SECRET** value as in **frontend/.env.local**.

During sign-in, NextAuth calls the backend to create or synchronize the user's record in MongoDB. If this step fails, StealOR rejects the sign-in even if Google successfully authenticates the user. Google Sign-In uses the credentials and secrets listed in this guide. The Vertex AI service account supports the project's AI features.

## 10. Start the Backend and Frontend

Choose **one** of the following methods:

- **Option A:** Run locally with Node.js.
- **Option B:** Run with Docker.

Before starting, configure `backend/.env` and `frontend/.env.local` as described in the previous steps.

### Option A: Run Locally Without Docker

Make sure Node.js and npm are installed.

#### Terminal 1: Backend

From the project root, install the backend dependencies and start the server:

```bash
cd backend
npm install
npm run dev
```

Open http://localhost:5000/health and confirm that the response includes:

```json
{
  "status": "ok",
  "mongoState": 1
}
```

A `mongoState` value of `1` means the backend is connected to MongoDB.

#### Terminal 2: Frontend

Open a separate terminal at the project root, then install the frontend dependencies and start the development server:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000/login.

Keep both terminals running while using the application. To stop the servers, press `Ctrl + C` in each terminal.

**Note:** Install dependencies during the initial setup, or again when the project's dependencies change.

### Option B: Run with Docker

Install and open Docker Desktop before continuing. You do not need to install Node.js or run `npm install` on your machine when using this method.

Make sure these configuration files exist and contain the required values:

```text
backend/.env
frontend/.env.local
```

If you use a Google service account for Vertex AI, place the credential file at:

```text
backend/keys/sa-key.json
```

Set the credential path inside `backend/.env` to the location available inside the backend container:

```env
GOOGLE_APPLICATION_CREDENTIALS=/app/keys/sa-key.json
```

Docker runs the frontend and backend. MongoDB Atlas and Google Vertex AI remain external services and require valid configuration.

#### Build and Start the Application

From the project root—the directory containing `docker-compose.yml`—run:

```bash
docker compose up --build -d
```

Docker installs the dependencies, builds the images, and starts both services in the background. The first build may take several minutes.

#### Check Container Status

```bash
docker compose ps
```

Confirm that the frontend and backend containers are running.

Open:

- **Backend health check:** http://localhost:5000/health
- **Frontend login:** http://localhost:3000/login

The backend health response should include `"status": "ok"` and `"mongoState": 1`.

#### View Logs

```bash
docker compose logs -f backend frontend
```

Press `Ctrl + C` to stop viewing logs. The containers will continue running.

#### Stop the Application

```bash
docker compose down
```

#### Start the Application Again

```bash
docker compose up -d
```

If dependencies or Docker configuration have changed, rebuild the images:

```bash
docker compose up --build -d
```

### Ports and Google Sign-In

Both methods use the same local URLs:

- **Frontend:** `http://localhost:3000`
- **Backend:** `http://localhost:5000`
- **Google OAuth callback:** `http://localhost:3000/api/auth/callback/google`

Do not run both methods simultaneously, because they use the same ports.

If the frontend runs on another port, update `NEXTAUTH_URL`, `APP_URL`, the Google OAuth Authorized JavaScript Origin, and the Authorized Redirect URI to match.

## 11. Test Google Sign-In

1. Open http://localhost:3000/login and click the Google sign-in button.

![11. Test Google Sign-In — screenshot 11](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-11.png)

2. Select an account and follow Google's prompts.

3. Confirm that the app returns you to the Dashboard and shows that you are signed in.

  1. contractor Dashboard

![11. Test Google Sign-In — screenshot 12](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-12.png)

b. Admin Dashboard

![11. Test Google Sign-In — screenshot 13](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-13.png)

4. Open http://localhost:3000/api/auth/session and confirm that the session contains the email address you used to sign in.

![11. Test Google Sign-In — screenshot 14](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-14.png)

### Verify Public Sign-In After Deployment

1. Open your deployed application's `/login` page in a private browser window.
2. Sign in with an eligible Google account that is not listed under Test users.
3. Confirm that the callback returns to the deployed domain and that StealOR creates a session and opens the dashboard.
4. Confirm that the backend can synchronize the user's record in MongoDB.
5. If Google blocks the request, check the actual requested scopes, Audience status, client URLs, verification status, and any organization account restrictions.

Keep development and production credentials separate. Share secrets only through a secure channel; do not commit real Client Secrets, `.env`, or `.env.local` files.


## Troubleshooting

| Issue | What to check |
| --- | --- |
| Google displays redirect_uri_mismatch | Check that the redirect URI exactly matches http://localhost:3000/api/auth/callback/google. The hostname must match too. Google treats localhost and 127.0.0.1 as different hosts. |
| Google blocks the account from signing in | Check that you selected the correct Google Cloud project, then review the Audience, requested scopes, and verification settings. Test-user restrictions apply when additional scopes fall outside Google's basic sign-in exception. If you use a work or school account, also check the organization's Google Workspace restrictions. |
| Google authenticates the account, but StealOR sign-in fails | Check that the backend is running and /health returns mongoState: 1. Verify that INTERNAL_API_URL points to the backend and that TOR_PROXY_SECRET matches on both sides. Check the frontend and backend logs for user synchronization errors and confirm that the account is active. |
| The app reports a missing secret or configuration value | Check GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, AUTH_SECRET, and TOR_PROXY_SECRET in the relevant environment files. Restart the frontend and backend after making changes. |

## Team Handoff

Each team can create its own Google Cloud project and OAuth client for development. Teammates can share a development OAuth client across their computers when they all use http://localhost:3000 and the same redirect URI.

Share the Client Secret and other secrets through your team's secret manager. Keep .env and .env.local files containing real values out of Git. Use .env.example to document variable names and example values.

For public production access, complete Step 4 for the production client, Audience publishing, and branding verification, then perform the public sign-in checks in Step 11. [Google's OAuth production guidance](https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance)

---