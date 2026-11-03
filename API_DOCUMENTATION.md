# API quick guide

This guide explains how the frontend calls the backend. `:id` means replace it with the actual record ID. All example values are placeholders.

## 1. Which URL should I use?

| Request type | Where to send it | Example |
| --- | --- | --- |
| Signed-in features | Next.js, normally `http://localhost:3000` | `fetch('/api/profile')` |
| Public market, bookmarks, comments, verification, government documents | Express, normally `http://localhost:5000` | `fetch(`${API_URL}/api/tors/market`)` |

For signed-in features, **sign in with Google first**. Next.js reads your session and forwards the request to Express. Browser code does not need an API key or internal secret.

Configuration:

- Frontend `INTERNAL_API_URL`: Express URL used by the Next.js server.
- Frontend `NEXT_PUBLIC_API_URL`: Express URL used by browser requests.
- Set the same `TOR_PROXY_SECRET` in frontend `.env.local` and backend `.env`. Keep it server-side.
- See [README](https://github.com/StewedDuck/StealOR/blob/main/README.md) for Google sign-in and other environment setup. External service credentials stay on the backend.

## 2. Signed-in endpoints

Call these paths on **Next.js** using relative URLs. Admin endpoints also require an allowed admin email.

| Method | Path | What to send / what it does |
| --- | --- | --- |
| GET | `/api/profile` | Read your profile |
| PATCH | `/api/profile` | Profile fields to update, e.g. `{name, skills, experienceYears}` |
| GET | `/api/owner-tors` | List your TORs; optional `?status=draft` |
| POST | `/api/owner-tors` | Create a draft; requires `{projectName, agencyName}` |
| GET | `/api/owner-tors/:id` | Read your TOR |
| PATCH | `/api/owner-tors/:id` | TOR fields to update |
| DELETE | `/api/owner-tors/:id` | Delete your TOR |
| PATCH | `/api/owner-tors/:id/submit-review` | Submit draft for review; no body |
| PATCH | `/api/owner-tors/:id/publish` | `{applicationDeadline: "<future ISO date>"}` |
| GET | `/api/matching` | Matching results; e.g. `?page=1&limit=20&source=internal` |
| GET | `/api/matching/:torSource/:torId` | Matching detail; source is `internal` or `government`; ID is the record's MongoDB `_id` |
| GET | `/api/contractor-dashboard` | Contractor dashboard |
| GET | `/api/notifications` | Your notifications, total, and unread count |
| PATCH | `/api/notifications/:id/read` | Mark notification read; no body |
| GET | `/api/admin/dashboard` | Summary counts |
| GET | `/api/admin/dashboard?section=activity` | Recent activity |
| GET | `/api/admin/dashboard?charts=true` | Chart data |
| GET | `/api/admin/users` | List users |
| GET | `/api/admin/users/:id` | Read user |
| PATCH | `/api/admin/users/:id/status` | `{isActive: true}` or `{isActive: false}` |
| GET | `/api/admin/tors` | List TORs across owners |
| PATCH | `/api/admin/tors/:id/review` | `{decision, comment, version}` |

### TOR rules

Optional create/update fields: `description`, `objectives` (string array), `scopeOfWork` (string array), `budget`, `referencePriceEstimate`, `submissionDeadline`, `contactName`, `contactEmail`, and `requirements`.

A requirement looks like:

```json
{"category":"technicalRequirements","description":"Web development experience","weight":40,"mandatory":false}
```

Categories: `generalLegal`, `projectSpecific`, `technicalRequirements`, `deliverables`. Weight must be 0–100. Budgets/prices must be nonnegative numbers or null.

**Publish workflow:** create draft → submit review → admin approves → publish. Publishing requires a verified project owner, approval of the current version, and a future application deadline. A TOR cannot be edited while review is pending.

For admin review, `decision` is `approved` or `changes_requested`; `version` must match the submitted version. A comment is required when requesting changes (maximum 5,000 characters).

Matching may return pending or cached results while analysis continues. Optional list queries: `search`, `source=all|internal|government`, `eligibility`, `sort=asc|desc`, `page`, `limit` (1–100), `refresh=false`, `retry=true`, `snapshot=true`. Without `limit`, the list is unpaginated.

## 3. Direct backend endpoints

Call these on **Express**, using `NEXT_PUBLIC_API_URL` as the base URL. They currently have no session/shared-secret middleware. Some controllers check supplied user/admin IDs; those IDs are not session authentication.

| Method | Path | Required input / result |
| --- | --- | --- |
| GET | `/api/tors/market` | Public market list |
| GET | `/api/tors/market/:projectId` | Internal TOR `_id` or government `project_id`; returns detail |
| GET | `/api/tors/drafts` | Shared draft list |
| POST | `/api/bookmarks` | `{userId, source, projectId}` for government; `{userId, source, torId}` for internal |
| GET | `/api/bookmarks?userId=:userId` | Saved TORs |
| DELETE | `/api/bookmarks/:userId/:projectId` | Delete government bookmark |
| DELETE | `/api/bookmarks/internal/:userId/:torId` | Delete internal bookmark |
| GET | `/api/comments/:projectId` | Comments |
| POST | `/api/comments` | `{userId, userName, projectId, content}` |
| DELETE | `/api/comments/:commentId` | JSON body `{userId}` |
| POST | `/api/verifications` | Multipart upload described below |
| GET | `/api/verifications/me/:userId` | Verification status; user MongoDB `_id` |
| GET | `/api/verifications/admin?adminId=:adminId` | Verification list; optional `status` query |
| GET | `/api/verifications/admin/:id?adminId=:adminId` | Verification detail |
| GET | `/api/verifications/admin/:id/document?adminId=:adminId` | Uploaded document |
| PATCH | `/api/verifications/admin/:id/approve` | `{adminId}` |
| PATCH | `/api/verifications/admin/:id/reject` | `{adminId, reason}`; reason required |
| GET | `/api/gov-projects/:projectId/documents/local` | Local document list |
| GET | `/api/gov-projects/:projectId/documents/local/:category/:fileName` | PDF; use values from document list |
| GET | `/api/gov-projects/:projectId/document/download` | Price estimate ZIP |
| GET | `/api/gov-projects/:projectId/documents/invitation/download` | Invitation ZIP |
| GET | `/api/gov-projects/:projectId/documents/draft-ebidding/download` | Draft e-bidding ZIP |
| GET | `/health` | Server status, uptime, and MongoDB connection state |

Bookmark `source` is `government` or `internal`. Optional `savedFrom` is `market` or `matching`; optional `match` contains matching metadata. The referenced TOR must exist.

Verification requires `FormData` fields: `userId`, `citizenId` (13 digits), `laserCode`, `email`, `phone`, and `document` (JPG, PNG, or PDF; maximum 10 MiB). Do not manually set `Content-Type` when sending `FormData`.

**IDs:** use the identifier returned for that feature. Matching uses MongoDB `_id` for both sources; government documents use government `project_id`. Verification uses user/admin MongoDB IDs. These are not interchangeable.

## 4. Copy-and-use examples

Signed-in request from a frontend page:

```js
async function api(path, method = 'GET', body) {
  const response = await fetch(path, {
    method,
    ...(body !== undefined ? {
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body),
    } : {}),
  });
  const result = await response.json();
  if (!response.ok || result.success === false) {
    throw new Error(result.error || result.message || 'Request failed');
  }
  return result;
}

const profile = await api('/api/profile');
const draft = await api('/api/owner-tors', 'POST', {
  projectName: 'Website development',
  agencyName: 'Example agency',
});
```

Direct public request:

```js
const API_URL = process.env.NEXT_PUBLIC_API_URL ?? 'http://localhost:5000';
const response = await fetch(`${API_URL}/api/tors/market`);
const result = await response.json(); // { success, total, data }
```

Most JSON responses contain `{success: true, data: ...}`. Lists may add `total`; notifications add `unread`. Errors use `error` or `message`. File endpoints return binary data, so use `response.blob()` for successful downloads instead of `response.json()`.

| Status | What to do |
| --- | --- |
| 200 / 201 | Request succeeded |
| 400 | Check body, query, or ID |
| 401 | Sign in; for server calls, check authentication headers |
| 403 | Account/role does not have permission |
| 404 | Record or file not found |
| 409 | Reload the record; its version or workflow state changed |
| 500 | Check server configuration/logs |
| 502 / 504 | Backend unavailable or request timed out |

## 5. Backend developer notes

Next.js automatically adds these headers when forwarding protected requests. Only server code should send them:

| Feature | Express target | Headers |
| --- | --- | --- |
| Profile | `/api/users/profile/:sessionEmail` | `x-profile-email`, `x-profile-proxy-secret` |
| Matching / notifications | Same path; contractor dashboard → `/api/matching/dashboard` | `x-profile-email`, `x-profile-proxy-secret` |
| Owner TORs | `/api/owner-tors/...` → `/api/tors/...` | `x-owner-email`, `x-tor-proxy-secret` |
| Admin | Same paths; dashboard query selects `/activity` or `/charts` | `x-admin-email`, `x-internal-secret` |

All secret headers use `TOR_PROXY_SECRET`. Next.js checks the admin email allowlist; Express admin middleware checks the shared secret and presence of email. Google sign-in also calls `POST /api/users/sync` with `{name,email,image}` and profile headers.

Maintenance routes on Express: `POST /api/gov-projects/import-enriched` (optional `{limit}`), `POST /api/gov-projects/:projectId/enrich`, `GET /api/govspending/departments`, `GET /api/govspending/sync/count` (writes a local file), and `POST /api/govspending/sync` (updates the database). No session/shared-secret middleware is registered on these routes. RSS runs through backend scripts; there is no dedicated RSS HTTP endpoint. `/api/test/deadline-reminders` is currently broken and should not be used.

For complete field validation and response details, see [controllers](https://github.com/StewedDuck/StealOR/tree/main/backend/src/controllers), [models](https://github.com/StewedDuck/StealOR/tree/main/backend/src/models), and [Next.js API routes](https://github.com/StewedDuck/StealOR/tree/main/frontend/app/api). This guide describes the current implementation; it does not add authentication to existing routes.
