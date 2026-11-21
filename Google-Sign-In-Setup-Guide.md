# Google Sign-In Setup Guide for Teams Cloning StealOR

StealOR already supports Google Sign-In through NextAuth. Follow the steps below to create your own Google OAuth client, configure the frontend and backend, and test sign-in locally.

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


![2. Configure the Google OAuth Consent Screen — screenshot 05](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-05.png)

2. Select OAuth consent screen in the left sidebar.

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

6. Save the Client ID and Client Secret in your team's secret manager. You will use them to configure the frontend in Step 7.

After sign-in, Google redirects the user to NextAuth on frontend port 3000. The redirect URI must match the app's actual URL, including the protocol, hostname, port, and path. [Google's OAuth guide for web applications](https://developers.google.com/identity/protocols/oauth2/web-server)

## 4. Add Test Accounts

If the app is in Testing mode, add the Google accounts your team will use for testing.

1. Open Google Auth Platform → Audience.

![4. Add Test Accounts — screenshot 09](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-09.png)

2. Under Test users, click Add users.

![4. Add Test Accounts — screenshot 10](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-10.png)

3. Enter your teammates' Google email addresses, then save.

[Google's audience settings guide](https://support.google.com/cloud/answer/15549945?hl=en)

## 5. Clone the Project and Install Dependencies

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

## 6. Generate Application Secrets

Run this command twice to generate two separate secrets.

```bash
openssl rand -base64 32
```

| Variable | Value to use | Purpose |
| --- | --- | --- |
| AUTH_SECRET | Output from the first run | Protects the NextAuth session |
| TOR_PROXY_SECRET | Output from the second run | Authenticates requests from the frontend server to the backend |

**Use the same TOR_PROXY_SECRET value in the frontend and backend.**

## 7. Configure the Frontend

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

3. Replace the placeholders with the **Client ID** and **Client Secret** from Step 3 and the two secrets from Step 6. Use the variable names shown above because **frontend/lib/auth.ts** reads **GOOGLE_CLIENT_ID** and **GOOGLE_CLIENT_SECRET** directly.

4. Keep **GOOGLE_CLIENT_SECRET**, **AUTH_SECRET**, and **TOR_PROXY_SECRET** as server-side variables with the names shown above.

## 8. Configure the Backend and MongoDB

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

## 9. Start the Backend and Frontend

**Terminal 1: Backend**

Start from the project root.

```bash
cd backend
npm run dev
```

Open http://localhost:5000/health and check that the response includes "status": "ok" and "mongoState": 1. A mongoState of 1 means the backend is connected to MongoDB.

**Terminal 2: Frontend**

Start from the project root in a separate terminal.

```bash
cd frontend
npm run dev
```

Check that Next.js is running on port 3000, then open http://localhost:3000/login. If you use another port, update NEXTAUTH_URL, APP_URL, the Authorized JavaScript Origin, and the Authorized Redirect URI to match.

## 10. Test Google Sign-In

1. Open http://localhost:3000/login and click the Google sign-in button.

![10. Test Google Sign-In — screenshot 11](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-11.png)

2. Select an account and follow Google's prompts.

3. Confirm that the app returns you to the Dashboard and shows that you are signed in.

  1. contractor Dashboard

![10. Test Google Sign-In — screenshot 12](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-12.png)

b. Admin Dashboard

![10. Test Google Sign-In — screenshot 13](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-13.png)

4. Open http://localhost:3000/api/auth/session and confirm that the session contains the email address you used to sign in.

![10. Test Google Sign-In — screenshot 14](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/google-sign-in-setup/google-sign-in-14.png)

## Troubleshooting

| Issue | What to check |
| --- | --- |
| Google displays redirect_uri_mismatch | Check that the redirect URI exactly matches http://localhost:3000/api/auth/callback/google. The hostname must match too. Google treats localhost and 127.0.0.1 as different hosts. |
| Google blocks the account from signing in | Check that you selected the correct Google Cloud project, then review the Audience and Test users settings. If you use a work or school account, also check the organization's Google Workspace restrictions. |
| Google authenticates the account, but StealOR sign-in fails | Check that the backend is running and /health returns mongoState: 1. Verify that INTERNAL_API_URL points to the backend and that TOR_PROXY_SECRET matches on both sides. Check the frontend and backend logs for user synchronization errors and confirm that the account is active. |
| The app reports a missing secret or configuration value | Check GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, AUTH_SECRET, and TOR_PROXY_SECRET in the relevant environment files. Restart the frontend and backend after making changes. |

## Team Handoff and Production Setup

Each team can create its own Google Cloud project and OAuth client for development. Teammates can share a development OAuth client across their computers when they all use http://localhost:3000 and the same redirect URI.

Share the Client Secret and other secrets through your team's secret manager. Keep .env and .env.local files containing real values out of Git. Use .env.example to document variable names and example values.

For production, create a separate OAuth client and register an HTTPS redirect URI for your deployed domain, such as https://your-domain.com/api/auth/callback/google. Update the deployed environment variables to match the production domain and OAuth client. [Google's OAuth production guidance](https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance)

---

Source: [Google Sign-In Setup Guide for Teams Cloning StealOR](https://docs.google.com/document/d/1P57UxFpZrrcP4d7mIY8WTjdx_U9ruygo_7UFHDXY00I/edit).
