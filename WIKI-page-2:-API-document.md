# StealOR Backend API Documentation

## 1. General Conventions

* **Base URL:** `http://localhost:5000` (override via the `PORT` environment variable).
* **Content Type:** Send `Content-Type: application/json` for requests with a JSON body.
* **Standard Success Format:** `{ "success": true, "data": {} }` (some endpoints also include `message` or pagination/status metadata).
* **Standard Error Format:** `{ "success": false, "error": "Error description" }` (messages may be in Thai).
* **Identifier Formats:**
  * `id`, `torId`, `commentId`: MongoDB ObjectIds.
  * `projectId` (Marketplace & Gov Documents): External government `project_id`.
  * `torId` (Matching detail route): MongoDB ObjectId for both `government` and `internal` sources.
  * `userId`: Varies by legacy endpoint; Identity Verification requires a MongoDB user ID.

---

## 2. Authentication & Access Control

Trusted servers authenticate requests using `TOR_PROXY_SECRET` alongside user email headers.

| Auth Scheme | Required Headers | Scope |
| :--- | :--- | :--- |
| **Profile Proxy** | `x-profile-proxy-secret`, `x-profile-email` | Users, profiles, matching, contractor dashboard, notifications |
| **TOR Owner Proxy** | `x-tor-proxy-secret`, `x-owner-email` | Private TOR management (`ownerId` derived from `x-owner-email`) |
| **Admin Proxy** | `x-internal-secret`, `x-admin-email` | Admin dashboard, user management, TOR review |
| **Legacy / Public** | None (uses `userId` or `adminId` in payload/query) | Bookmarks, comments, identity verification, marketplace, gov docs |

> **Security & Middleware Notes:**
> * **Admin Middleware:** Checks shared secret and account suspension status, but currently lacks an independent admin role check.
> * **Legacy Suspension Checks:** Bookmarks, comments, and verification routes check `userId` suspension without authenticating the caller. Verification admin routes check the `admin` role of `adminId`.
> * **Suspended Accounts:** Receive an error response with `code: "ACCOUNT_SUSPENDED"`.

---

## 3. Health

### `GET /health`
* **Summary:** Returns process uptime and MongoDB connection state.
* **Authentication:** Public (None required).
* **Parameters / Body:** None.
* **Response:**
  ```json
  { "status": "ok", "uptime": 120.5, "mongoState": 1 }