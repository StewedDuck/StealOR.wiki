# StealOR Backend API Documentation
* [StealOR Frontend API Documentation](#stealor-frontend-api-documentation)
## Table of Contents
* [1. General Conventions](#1-general-conventions)
* [2. Authentication & Access Control](#2-authentication--access-control)
* [3. Health](#3-health)
* [4. Users & Profiles](#4-users--profiles)
* [5. Public TOR Marketplace](#5-public-tor-marketplace)
* [6. Owner TOR Management](#6-owner-tor-management) *(7 endpoints)*
* [7. Matching & Contractor Dashboard](#7-matching--contractor-dashboard)
* [8. Bookmarks](#8-bookmarks)
* [9. Comments](#9-comments)
* [10. Notifications](#10-notifications)
* [11. Identity Verification](#11-identity-verification) *(7 endpoints)*
* [12. Government Project Documents](#12-government-project-documents) *(7 endpoints)*
* [13. GovSpending Integration](#13-govspending-integration)
* [14. Admin Dashboard & Management](#14-admin-dashboard--management) *(14 endpoints)*
* [15. Development / Broken Endpoints](#15-development--broken-endpoints)
* [16. Global HTTP Error Reference](#16-global-http-error-reference)

---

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
| **Admin Proxy** | `x-internal-secret`, `x-admin-email` | Admin dashboard, user management, TOR review, RSS department management |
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
  ```
  * `mongoState` values: `0` (Disconnected), `1` (Connected), `2` (Connecting), `3` (Disconnecting).
* **Errors:** Standard HTTP error codes.

---

## 4. Users & Profiles

All endpoints in this section require **Profile Proxy** authentication (`x-profile-proxy-secret`, `x-profile-email`).

### `POST /api/users/sync`
* **Summary:** Creates or synchronizes a user account.
* **Authentication:** Profile Proxy.
* **Request Body:**
  * `name` (string, required)
  * `email` (string, required — must match `x-profile-email`)
  * `image` (string, optional — updates existing account image if provided)
* **Behavior & Rules:**
  * New accounts default to the `contractor` role; configured admin emails receive the `admin` role.
* **Response:** Returns `id`, `name`, `email`, `image`, `accountRole`, and `verificationStatus`.
* **Errors:** `400` (missing fields), `401` (invalid proxy auth), `403` (email mismatch / suspended).

### `GET /api/users/status`
* **Summary:** Verifies profile authentication and current account suspension status.
* **Authentication:** Profile Proxy.
* **Parameters / Body:** None.
* **Response:** `{ "success": true }` with header `Cache-Control: no-store`.
* **Errors:** `401` (invalid proxy auth), `403` (`ACCOUNT_SUSPENDED`), `503` (status verification unavailable).

### `GET /api/users/profile/:email`
* **Summary:** Retrieves the authenticated user's profile.
* **Authentication:** Profile Proxy.
* **Path Parameters:**
  * `email` (string, required — must match `x-profile-email`).
* **Response:** Full user profile object under `data`.
* **Errors:** `401`, `403` (email mismatch / suspended), `404` (profile not found).

### `PATCH /api/users/profile/:email`
* **Summary:** Updates supplied profile fields for the authenticated user.
* **Authentication:** Profile Proxy.
* **Path Parameters:**
  * `email` (string, required — must match `x-profile-email`).
* **Request Body (All fields optional):**
  * **Basic details:** `name`, `phone`, `company`, `profileSummary`
  * **Experience:** `experienceYears`, `experienceSummary`, `skills`
  * **Contractor details:** `contractorType`, `occupation`, `teamSize`
  * **Preferences:** `projectTypes`, `serviceAreas`, `workModes`, `certifications`
  * **Availability:** `availableFrom`, `preferredProjectDuration`, `additionalInfo`
  * **Financial details:** `minProjectBudget`, `maxProjectBudget`, `registeredCapital`, `maxPastProjectValue`
  * **Evidence:** `hasGovernmentExperience`, `pastProjects`, `certificationDetails`, `legalEligibility`, `teamQualifications`
* **Validation Rules:**
  * `minProjectBudget` must be $\le$ `maxProjectBudget`.
  * `hasGovernmentExperience` must be a Boolean.
  * Structured evidence arrays/objects must pass schema field validation.
* **Response:** Updated profile object under `data`.
* **Errors:** `400` (validation failure), `401`, `403`, `404`.

---

## 5. Public TOR Marketplace

All endpoints in this section are **Public** (no authentication required).

### `GET /api/tors/drafts`
* **Summary:** Lists shared draft TORs ordered by most recent update.
* **Authentication:** Public.
* **Parameters / Body:** None.
* **Response:** List of shared drafts containing selected project and contact fields.
* **Errors:** `500`.

### `GET /api/tors/market`
* **Summary:** Lists active government procurement projects and published internal TORs with future application deadlines.
* **Authentication:** Public.
* **Parameters / Body:** None.
* **Behavior & Rules:**
  * Excludes government records matching configured cancellation and termination contract statuses.
* **Response:** Returns `success`, `total`, and `data` array. Records may include `id`, `source`, `projectId`, `projectName`, `agencyName`, `budget`, `referencePriceEstimate`, `description`, status, dates, timestamps, document summaries, and winner info (government only).
* **Errors:** `500`.

### `GET /api/tors/market/:projectId`
* **Summary:** Retrieves a single marketplace TOR record.
* **Authentication:** Public.
* **Path Parameters:**
  * `projectId` (string, required — external government `project_id` OR internal TOR MongoDB ObjectId).
* **Response:** Single marketplace record under `data`.
* **Errors:** `404` (record not found).

---

## 6. Owner TOR Management

All endpoints in this section require **TOR Owner Proxy** authentication (`x-tor-proxy-secret`, `x-owner-email`) and scope records to the authenticated owner.

| Quick Jump | Action |
| :--- | :--- |
| [`POST /api/tors`](#post-apitors) | Create draft TOR |
| [`GET /api/tors`](#get-apitors) | List owner's TORs |
| [`GET /api/tors/:id`](#get-apitorsid) | Get single owned TOR |
| [`PATCH /api/tors/:id`](#patch-apitorsid) | Update draft TOR |
| [`DELETE /api/tors/:id`](#delete-apitorsid) | Delete draft TOR |
| [`PATCH /api/tors/:id/submit-review`](#patch-apitorsidsubmit-review) | Submit draft for admin review |
| [`PATCH /api/tors/:id/publish`](#patch-apitorsidpublish) | Publish approved TOR |

### `POST /api/tors`
* **Summary:** Creates a new draft TOR.
* **Authentication:** TOR Owner Proxy.
* **Request Body:**
  * **Required:** `projectName` (string), `agencyName` (string)
  * **Optional:** `description`, `objectives`, `scopeOfWork`, `budget` (nonnegative number), `referencePriceEstimate` (nonnegative number), `submissionDeadline`, `contactName`, `contactEmail`, `requirements` (array)
  * **Requirement Item Schema:** `{ category, description, weight, mandatory }`
    * `category`: `generalLegal` | `projectSpecific` | `technicalRequirements` | `deliverables`
    * `weight`: Number (`0`–`100`)
    * `mandatory`: Boolean
* **Response:** `201 Created` with created draft object under `data`.
* **Errors:** `400` (validation failure), `401`, `403`.

### `GET /api/tors`
* **Summary:** Lists TORs belonging to the authenticated owner.
* **Authentication:** TOR Owner Proxy.
* **Query Parameters:**
  * `status` (string, optional — e.g., `?status=draft`).
* **Response:** Array of owner's TORs under `data`.
* **Errors:** `401`, `403`.

### `GET /api/tors/:id`
* **Summary:** Retrieves a specific TOR owned by the authenticated user.
* **Authentication:** TOR Owner Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Response:** TOR object under `data`.
* **Errors:** `400` (invalid ID), `401`, `403`, `404`.

### `PATCH /api/tors/:id`
* **Summary:** Updates an owned draft TOR using editable creation fields.
* **Authentication:** TOR Owner Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:** Any editable field from `POST /api/tors`.
* **Behavior & Rules:**
  * Drafts currently under review are locked for editing.
  * Content modifications increment the content version and require re-review.
* **Response:** `200 OK` with updated TOR under `data`.
* **Errors:** `400`, `401`, `403`, `404`, `409` (locked under review / concurrent edit).

### `DELETE /api/tors/:id`
* **Summary:** Deletes an owned draft TOR.
* **Authentication:** TOR Owner Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Response:** `200 OK`.
* **Errors:** `400`, `401`, `403`, `404`, `409`.

### `PATCH /api/tors/:id/submit-review`
* **Summary:** Submits the current draft version for admin review.
* **Authentication:** TOR Owner Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:** Optional.
* **Behavior & Rules:**
  * If status was `changes_requested`, the owner must edit and save the draft before resubmitting.
* **Response:** `200 OK` with updated review state.
* **Errors:** `401`, `403`, `404`, `409` (duplicate submission / unedited `changes_requested` / concurrent change).

### `PATCH /api/tors/:id/publish`
* **Summary:** Publishes an approved TOR to the public marketplace.
* **Authentication:** TOR Owner Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:**
  * `applicationDeadline` (ISO date string, required — must be in the future).
* **Behavior & Rules:**
  * Owner must hold the `project_owner` role and have `approved` identity verification.
  * Current TOR content version must match the admin-approved version.
* **Response:** `200 OK` with published TOR.
* **Errors:** `400` (past/missing deadline), `401`, `403` (role/verification check failed), `404`, `409` (unapproved or stale version).

---

## 7. Matching & Contractor Dashboard

All endpoints in this section require **Profile Proxy** authentication (`x-profile-proxy-secret`, `x-profile-email`) and active `contractor` or `project_owner` status.

### `GET /api/matching`
* **Summary:** Returns TOR matching results meeting display criteria for the authenticated user.
* **Authentication:** Profile Proxy.
* **Query Parameters:**
  * `search` (string, optional): Filters by project or agency name.
  * `source` (string, optional): `government` | `internal` | `all`.
  * `eligibility` (string, optional): Specific eligibility value or `all`.
  * `sort` (string, optional): `asc` for ascending score; defaults to descending.
  * `page` (number, optional): Defaults to `1`.
  * `limit` (number, optional): Max `100`. Omit to return full filtered list.
  * `refresh` (boolean, optional): Set `refresh=false` to suppress normal background refresh.
  * `retry` (boolean, optional): Set `retry=true` to force a matching reload/retry.
  * `snapshot` (boolean, optional): Set `snapshot=true` to return stored snapshot (may vary metadata).
* **Response:** Returns `success`, `pending`, `failed`, `retrying`, `waitingForData`, `withoutCriteria`, `total`, `page`, `limit`, and `data`.
* **Errors:** `400`, `401`, `403`.

### `GET /api/matching/:torSource/:torId`
* **Summary:** Returns detailed requirement-by-requirement matching analysis for a single TOR.
* **Authentication:** Profile Proxy.
* **Path Parameters:**
  * `torSource` (string, required): `government` | `internal`.
  * `torId` (MongoDB ObjectId, required): Record's MongoDB ObjectId for **either** source (internal TORs must be published).
* **Response:** Includes `torId`, `torSource`, `contractorId`, `eligibility`, `mandatorySummary`, `mandatoryResults`, `matchingPercentage`, `matchingPercentageUpperBound`, `scoringStatus`, `weightingMethod`, `meetsDisplayThreshold`, `relevanceResults`, and `scoredResults`.
* **Errors:** `400` (invalid source/ObjectId), `401`, `403`, `404`.

### `GET /api/matching/dashboard`
* **Summary:** Returns contractor dashboard summaries and score trends from stored matching data.
* **Authentication:** Profile Proxy.
* **Query Parameters:**
  * `snapshot` (boolean, optional): Set `snapshot=true` to fetch cached snapshot.
* **Response:** Dashboard summary plus metadata: `historyAvailable`, `isCachedSnapshot`, `pending`, `failed`, and `waitingForData`.
* **Errors:** `401`, `403`.

---

## 8. Bookmarks

All endpoints in this section use **Legacy** request-supplied `userId` suspension checks without caller authentication.

### `POST /api/bookmarks`
* **Summary:** Creates a new bookmark or updates saved matching info on an existing bookmark.
* **Authentication:** Legacy (`userId` in body).
* **Request Body:**
  * `userId` (string, required)
  * `source` (string, optional — defaults to `government`)
  * `savedFrom` (string, optional — defaults to `market`)
  * `projectId` (string — required if `source` is `government`)
  * `torId` (MongoDB ObjectId — required if `source` is `internal`)
  * `match` (object, optional — saved matching snapshot data)
* **Response:** `201 Created` for new bookmarks; `200 OK` when updating an existing bookmark.
* **Errors:** `400` (missing required IDs), `403` (suspended user).

### `GET /api/bookmarks`
* **Summary:** Lists a user's bookmarks enriched with associated TOR details.
* **Authentication:** Legacy (`userId` in query).
* **Query Parameters:**
  * `userId` (string, required): `?userId=:userId`
* **Response:** Array of bookmarks under `data`.
* **Errors:** `400`, `403`.

### `DELETE /api/bookmarks/:userId/:projectId`
* **Summary:** Removes a government project bookmark.
* **Authentication:** Legacy (`userId` in path).
* **Path Parameters:**
  * `userId` (string, required)
  * `projectId` (string, required — external government project ID)
* **Response:** `200 OK`.
* **Errors:** `403`, `404`.

### `DELETE /api/bookmarks/internal/:userId/:torId`
* **Summary:** Removes an internal TOR bookmark.
* **Authentication:** Legacy (`userId` in path).
* **Path Parameters:**
  * `userId` (string, required)
  * `torId` (MongoDB ObjectId, required)
* **Response:** `200 OK`.
* **Errors:** `403`, `404`.

---

## 9. Comments

All endpoints in this section apply **Legacy** account suspension checks when `userId` is provided.

### `GET /api/comments/:projectId`
* **Summary:** Lists comments for a project ordered newest first.
* **Authentication:** Public.
* **Path Parameters:**
  * `projectId` (string, required).
* **Response:** Array of comment objects under `data`.
* **Errors:** `400`, `404`.

### `POST /api/comments`
* **Summary:** Creates a new project comment.
* **Authentication:** Legacy (`userId` in body).
* **Request Body:**
  * `userId` (string, required)
  * `userName` (string, required)
  * `projectId` (string, required)
  * `content` (string, required)
* **Response:** `201 Created` with created comment under `data`.
* **Errors:** `400` (missing fields), `403` (suspended user).

### `DELETE /api/comments/:commentId`
* **Summary:** Deletes a comment matching both `:commentId` and body `userId`.
* **Authentication:** Legacy (`userId` in body).
* **Path Parameters:**
  * `commentId` (MongoDB ObjectId, required).
* **Request Body:**
  * `userId` (string, required).
* **Response:** `200 OK`.
* **Errors:** `400`, `403`, `404`.

---

## 10. Notifications

All endpoints in this section require **Profile Proxy** authentication (`x-profile-proxy-secret`, `x-profile-email`).

### `GET /api/notifications`
* **Summary:** Lists the authenticated user's notifications ordered newest first.
* **Authentication:** Profile Proxy.
* **Parameters / Body:** None.
* **Response:** Returns `success`, `total`, `unread`, and `data` (each item enriched with `torName` and `torIdentifier`).
* **Errors:** `401`, `403`.

### `PATCH /api/notifications/:id/read`
* **Summary:** Marks a single notification belonging to the authenticated user as read.
* **Authentication:** Profile Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:** Optional.
* **Response:** `200 OK` with updated notification.
* **Errors:** `400` (invalid ObjectId), `401`, `403`, `404` (missing or belongs to another user).

---

## 11. Identity Verification

| Quick Jump | Action |
| :--- | :--- |
| [`POST /api/verifications`](#post-apiverifications) | Submit KYC verification (`multipart/form-data`) |
| [`GET /api/verifications/me/:userId`](#get-apiverificationsmeuserid) | Get user's verification status |
| [`GET /api/verifications/admin`](#get-apiverificationsadmin) | List verification requests (Admin) |
| [`GET /api/verifications/admin/:id`](#get-apiverificationsadminid) | Get verification request details (Admin) |
| [`GET /api/verifications/admin/:id/document`](#get-apiverificationsadminiddocument) | View uploaded ID document (Admin) |
| [`PATCH /api/verifications/admin/:id/approve`](#patch-apiverificationsadminidapprove) | Approve verification request (Admin) |
| [`PATCH /api/verifications/admin/:id/reject`](#patch-apiverificationsadminidreject) | Reject verification request (Admin) |

### `POST /api/verifications`
* **Summary:** Submits an identity verification (KYC) application.
* **Authentication:** Legacy (`userId` in form data).
* **Request Body (`multipart/form-data`):**
  * `userId` (MongoDB ObjectId, required)
  * `citizenId` (string, required — exactly 13 digits)
  * `laserCode` (string, required — Thai ID card laser code)
  * `email` (string, required)
  * `phone` (string, required — 9 or 10 digits)
  * `document` (file, required — 1 JPEG, PNG, or PDF file up to `10 MiB`)
* **Response:** `201 Created`.
* **Errors:** `400` (invalid format/file), `403` (suspended), `409` (pending or already approved verification exists).

### `GET /api/verifications/me/:userId`
* **Summary:** Retrieves verification status and details for a user.
* **Authentication:** Legacy (`userId` in path).
* **Path Parameters:**
  * `userId` (MongoDB ObjectId, required).
* **Response:** Verification record under `data`.
* **Errors:** `400`, `403`, `404`.

### `GET /api/verifications/admin`
* **Summary:** Lists identity verification submissions for admin review.
* **Authentication:** Legacy Admin Check (`adminId` query param must reference an `admin` user).
* **Query Parameters:**
  * `adminId` (MongoDB ObjectId, required)
  * `status` (string, optional — filter by verification status)
* **Response:** Array of verification requests under `data`.
* **Errors:** `400`, `403` (not an admin).

### `GET /api/verifications/admin/:id`
* **Summary:** Retrieves details for a single verification submission.
* **Authentication:** Legacy Admin Check (`adminId` in query).
* **Path & Query Parameters:**
  * `id` (MongoDB ObjectId, required)
  * `adminId` (MongoDB ObjectId, required query parameter)
* **Response:** Verification request details under `data`.
* **Errors:** `400`, `403`, `404`.

### `GET /api/verifications/admin/:id/document`
* **Summary:** Serves the uploaded identity document file for a verification request.
* **Authentication:** Legacy Admin Check (`adminId` in query).
* **Path & Query Parameters:**
  * `id` (MongoDB ObjectId, required)
  * `adminId` (MongoDB ObjectId, required query parameter)
* **Response:** Binary file stream (JPEG, PNG, or PDF).
* **Errors:** `400`, `403`, `404`.

### `PATCH /api/verifications/admin/:id/approve`
* **Summary:** Approves a pending verification request and updates the user's account status.
* **Authentication:** Legacy Admin Check (`adminId` in body).
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required)
* **Request Body:**
  * `adminId` (MongoDB ObjectId, required)
* **Response:** `200 OK`.
* **Errors:** `400`, `403`, `404`, `409` (request is no longer pending).

### `PATCH /api/verifications/admin/:id/reject`
* **Summary:** Rejects a pending verification request with a mandatory reason.
* **Authentication:** Legacy Admin Check (`adminId` in body).
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required)
* **Request Body:**
  * `adminId` (MongoDB ObjectId, required)
  * `reason` (string, required — must be non-empty)
* **Response:** `200 OK`.
* **Errors:** `400` (missing reason), `403`, `404`, `409` (request is no longer pending).

---

## 12. Government Project Documents

All endpoints in this section are registered **without authentication middleware**. `projectId` refers to the external government project ID.

| Quick Jump | Action |
| :--- | :--- |
| [`POST /api/gov-projects/import-enriched`](#post-apigov-projectsimport-enriched) | Batch import & enrich from local source |
| [`POST /api/gov-projects/:projectId/enrich`](#post-apigov-projectsprojectidenrich) | Extract text from price-estimate document |
| [`GET /api/gov-projects/:projectId/document/download`](#get-apigov-projectsprojectiddocumentdownload) | Download price-estimate ZIP |
| [`GET /api/gov-projects/:projectId/documents/invitation/download`](#get-apigov-projectsprojectiddocumentsinvitationdownload) | Download invitation ZIP |
| [`GET /api/gov-projects/:projectId/documents/draft-ebidding/download`](#get-apigov-projectsprojectiddocumentsdraft-ebiddingdownload) | Download draft e-bidding ZIP |
| [`GET /api/gov-projects/:projectId/documents/local`](#get-apigov-projectsprojectiddocumentslocal) | List extracted local PDFs |
| [`GET /api/gov-projects/:projectId/documents/local/:category/:fileName`](#get-apigov-projectsprojectiddocumentslocalcategoryfilename) | Serve single local PDF inline |

### `POST /api/gov-projects/import-enriched`
* **Summary:** Imports and enriches projects from the backend's filtered local source.
* **Authentication:** None.
* **Request Body:**
  * `limit` (number, optional — caps number of imported records).
* **Response:** Import summary under `data`.
* **Errors:** `500`.

### `POST /api/gov-projects/:projectId/enrich`
* **Summary:** Downloads the price-estimate document, extracts text, and stores extraction metadata.
* **Authentication:** None.
* **Path Parameters:**
  * `projectId` (string, required — external government project ID).
* **Request Body:** Optional.
* **Response:** Fields including `projectId`, `status`, `sourceDocumentType`, `sourceDocument`, `pdfFileNames`, and `textLength`.
* **Errors:** `404`, `500`.

### `GET /api/gov-projects/:projectId/document/download`
* **Summary:** Downloads the price-estimate ZIP archive.
* **Authentication:** None.
* **Path Parameters:**
  * `projectId` (string, required).
* **Response:** Binary stream with `Content-Type: application/zip` and `Cache-Control: private, no-store`.
* **Errors:** `404`.

### `GET /api/gov-projects/:projectId/documents/invitation/download`
* **Summary:** Downloads the invitation ZIP archive.
* **Authentication:** None.
* **Path Parameters:**
  * `projectId` (string, required).
* **Response:** Binary stream with `Content-Type: application/zip` and `Cache-Control: private, no-store`.
* **Errors:** `404`.

### `GET /api/gov-projects/:projectId/documents/draft-ebidding/download`
* **Summary:** Downloads the draft e-bidding ZIP archive.
* **Authentication:** None.
* **Path Parameters:**
  * `projectId` (string, required).
* **Response:** Binary stream with `Content-Type: application/zip` and `Cache-Control: private, no-store`.
* **Errors:** `404`.

### `GET /api/gov-projects/:projectId/documents/local`
* **Summary:** Lists locally extracted PDFs grouped by category.
* **Authentication:** None.
* **Path Parameters:**
  * `projectId` (string, required).
* **Response:** Object keyed by category (`priceEstimate`, `invitation`, `draftEbidding`), each containing `available` (boolean) and `files` (`[{ fileName, url }]`).
* **Errors:** `404`.

### `GET /api/gov-projects/:projectId/documents/local/:category/:fileName`
* **Summary:** Serves a single locally extracted PDF inline.
* **Authentication:** None.
* **Path Parameters:**
  * `projectId` (string, required)
  * `category` (string, required): `priceEstimate` | `invitation` | `draftEbidding`
  * `fileName` (string, required)
* **Response:** Inline PDF stream (`application/pdf`).
* **Errors:** `400` (invalid category), `404`.

---

## 13. GovSpending Integration

All endpoints in this section are registered **without authentication middleware**.

### `GET /api/govspending/departments`
* **Summary:** Fetches contracts for department `3100001` in Buddhist year `2568` and extracts unique subdepartment names.
* **Authentication:** None.
* **Parameters / Body:** None.
* **Response:** Returns `totalContractsAnalyzed`, `totalUniqueSubDepartments`, and `subDepartments`.
* **Errors:** `500`.

### `GET /api/govspending/sync/count`
* **Summary:** Fetches records for Buddhist years `2565–2569`, filters technology-related projects, and writes results to `matched_projects.json`.
* **Authentication:** None.
* **Parameters / Body:** None.
* **Side Effects:** **Writes directly to the local filesystem (`matched_projects.json`) via a `GET` request.**
* **Response:** Count and sync summary.
* **Errors:** `500`.

### `POST /api/govspending/sync`
* **Summary:** Fetches and filters technology-related records for Buddhist years `2565–2569` and upserts them into MongoDB.
* **Authentication:** None.
* **Parameters / Body:** None.
* **Response:** Returns `upsertedCount`, `dataCount`, and `message`.
* **Errors:** `500`.

---

## 14. Admin Dashboard & Management

All endpoints in this section require **Admin Proxy** authentication (`x-internal-secret`, `x-admin-email`).

| Quick Jump | Action |
| :--- | :--- |
| [`GET /api/admin/dashboard`](#get-apiadmindashboard) | Platform summary counts |
| [`GET /api/admin/dashboard/activity`](#get-apiadmindashboardactivity) | Recent platform events |
| [`GET /api/admin/dashboard/charts`](#get-apiadmindashboardcharts) | Monthly TOR & user charts |
| [`GET /api/admin/dashboard/logs`](#get-apiadmindashboardlogs) | Paginated system logs |
| [`GET /api/admin/users`](#get-apiadminusers) | List all users |
| [`GET /api/admin/users/:id`](#get-apiadminusersid) | Get single user |
| [`PATCH /api/admin/users/:id/status`](#patch-apiadminusersidstatus) | Activate / suspend user |
| [`GET /api/admin/tors`](#get-apiadmintors) | List all TORs across owners |
| [`PATCH /api/admin/tors/:id/review`](#patch-apiadmintorsidreview) | Approve or request changes on TOR |
| [`GET /api/admin/rss-departments`](#get-apiadminrss-departments) | List monitored RSS departments & sync status |
| [`POST /api/admin/rss-departments`](#post-apiadminrss-departments) | Add RSS department |
| [`PATCH /api/admin/rss-departments/:id`](#patch-apiadminrss-departmentsid) | Update RSS department name / active status |
| [`DELETE /api/admin/rss-departments/:id`](#delete-apiadminrss-departmentsid) | Remove RSS department |
| [`POST /api/admin/rss-departments/sync-now`](#post-apiadminrss-departmentssync-now) | Trigger immediate background RSS sync |

### `GET /api/admin/dashboard`
* **Summary:** Retrieves high-level platform counts for the admin dashboard.
* **Authentication:** Admin Proxy.
* **Parameters / Body:** None.
* **Response:** Counts for `users`, `tors`, `pendingVerifications`, and `pendingTorReviews`.
* **Errors:** `401`, `403`.

### `GET /api/admin/dashboard/activity`
* **Summary:** Retrieves recent platform activity events.
* **Authentication:** Admin Proxy.
* **Parameters / Body:** None.
* **Response:** Events list under `data.events`.
* **Errors:** `401`, `403`.

### `GET /api/admin/dashboard/charts`
* **Summary:** Retrieves chart datasets for monthly TORs and user role distribution.
* **Authentication:** Admin Proxy.
* **Parameters / Body:** None.
* **Behavior & Rules:** Monthly grouping is calculated using Bangkok time (`UTC+7`).
* **Response:** Returns `torMonths` and `userDistribution`.
* **Errors:** `401`, `403`.

### `GET /api/admin/dashboard/logs`
* **Summary:** Retrieves paginated system activity logs.
* **Authentication:** Admin Proxy.
* **Query Parameters:**
  * `category` (string, optional)
  * `search` (string, optional)
  * `page` (number, optional — defaults to `1`)
  * `limit` (number, optional — defaults to `50`)
* **Response:** Returns `total`, `page`, `totalPages`, and `data`.
* **Errors:** `401`, `403`.

### `GET /api/admin/users`
* **Summary:** Lists all platform users ordered newest first.
* **Authentication:** Admin Proxy.
* **Parameters / Body:** None.
* **Response:** Array of user objects under `data`.
* **Errors:** `401`, `403`.

### `GET /api/admin/users/:id`
* **Summary:** Retrieves a single user record by ID.
* **Authentication:** Admin Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Response:** User object under `data`.
* **Errors:** `400`, `401`, `403`, `404`.

### `PATCH /api/admin/users/:id/status`
* **Summary:** Activates or suspends a user account.
* **Authentication:** Admin Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:**
  * `isActive` (boolean, required).
* **Behavior & Rules:**
  * Rejects attempts to modify the acting admin's own account or any other admin account.
* **Response:** `200 OK` with updated user status.
* **Errors:** `400`, `401`, `403` (self/admin modification rejected), `404`.

### `GET /api/admin/tors`
* **Summary:** Lists all TORs across all owners ordered by most recent update.
* **Authentication:** Admin Proxy.
* **Parameters / Body:** None.
* **Response:** Array of TOR objects under `data`.
* **Errors:** `401`, `403`.

### `PATCH /api/admin/tors/:id/review`
* **Summary:** Records an admin review decision on a submitted TOR draft version.
* **Authentication:** Admin Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:**
  * `decision` (string, required): `approved` | `changes_requested`
  * `version` (positive integer, required — must match both submitted and current content versions)
  * `comment` (string, conditional — required when `decision` is `changes_requested`; max `5,000` characters)
* **Response:** `200 OK` with updated TOR review state.
* **Errors:** `400` (missing comment / >5,000 chars), `401`, `403`, `404`, `409` (stale version or request no longer pending).

### `GET /api/admin/rss-departments`
* **Summary:** Lists all configured e-GP RSS departments ordered newest first along with the current sync status.
* **Authentication:** Admin Proxy.
* **Parameters / Body:** None.
* **Response:** Returns `departments` array and `syncStatus` (`{ isRunning, lastRunAt }`) under `data`.
* **Errors:** `401`, `403`, `500`.

### `POST /api/admin/rss-departments`
* **Summary:** Adds a government department to the automated e-GP RSS sync list.
* **Authentication:** Admin Proxy.
* **Request Body:**
  * `deptId` (string, required — 4-digit department code, e.g., `"0706"`)
  * `name` (string, required — department name)
* **Behavior & Rules:**
  * New entries default to `isActive: true` with `addedBy` set from `x-admin-email`, and record an activity log entry.
* **Response:** `201 Created` with the created department object under `data`.
* **Errors:** `400` (invalid 4-digit `deptId` or missing `name`), `401`, `403`, `409` (duplicate `deptId`), `500`.

### `PATCH /api/admin/rss-departments/:id`
* **Summary:** Updates a monitored department's active status or name.
* **Authentication:** Admin Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body (At least one optional field):**
  * `isActive` (boolean, optional)
  * `name` (string, optional)
* **Behavior & Rules:** Records an activity log entry on update.
* **Response:** `200 OK` with updated department object under `data`.
* **Errors:** `400` (invalid ObjectId), `401`, `403`, `404`, `500`.

### `DELETE /api/admin/rss-departments/:id`
* **Summary:** Removes a department from the RSS monitoring list.
* **Authentication:** Admin Proxy.
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Behavior & Rules:** Records an activity log entry on deletion.
* **Response:** `200 OK` with `{ "id": "..." }` under `data`.
* **Errors:** `400` (invalid ObjectId), `401`, `403`, `404`, `500`.

### `POST /api/admin/rss-departments/sync-now`
* **Summary:** Triggers an immediate background e-GP RSS sync across all active departments.
* **Authentication:** Admin Proxy.
* **Parameters / Body:** None.
* **Behavior & Rules:**
  * Runs asynchronously in the background and rejects overlapping requests while a sync is already running.
* **Response:** `202 Accepted` with `{ "success": true, "message": "..." }`.
* **Errors:** `401`, `403`, `409` (sync already in progress).

---

## 15. Development / Broken Endpoints

### `POST /api/test/deadline-reminders`
* **Summary:** Intended to trigger a deadline reminder check.
* **Status:** **Broken (`500 Internal Server Error`).**
* **Details:** The handler references `checkDeadlineReminders`, which is currently missing from imports and definitions in `server.js`.

---

## 16. Global HTTP Error Reference

| HTTP Status | Meaning |
| :--- | :--- |
| `200 OK` | Successful read or update |
| `201 Created` | Resource successfully created |
| `202 Accepted` | Background task accepted and started asynchronously |
| `400 Bad Request` | Invalid or missing input / malformed ObjectId |
| `401 Unauthorized` | Missing or invalid proxy authentication |
| `403 Forbidden` | Access denied, identity mismatch, or `ACCOUNT_SUSPENDED` |
| `404 Not Found` | Requested resource not found |
| `409 Conflict` | Duplicate submission, stale version, or invalid workflow state |
| `500 Internal Server Error` | Unhandled server error |
| `503 Service Unavailable` | Account status verification unavailable |

# StealOR Frontend API Documentation

This document details the Next.js server-side proxy routes (`/api/*`), direct browser backend calls, and TypeScript client helpers (`frontend/lib/torApi.ts`, `frontend/lib/adminApi.ts`).

## Table of Contents
* [1. Architecture & Environment](#1-architecture--environment)
* [2. Response & Client Helper Conventions](#2-response--client-helper-conventions)
* [3. Authentication (NextAuth)](#3-authentication-nextauth)
* [4. Profile API (Next.js Proxy)](#4-profile-api-nextjs-proxy)
* [5. Owner TOR API (Next.js Proxy)](#5-owner-tor-api-nextjs-proxy) *(7 endpoints)*
* [6. Matching & Contractor Dashboard (Next.js Proxy)](#6-matching--contractor-dashboard-nextjs-proxy)
* [7. Notifications (Next.js Proxy)](#7-notifications-nextjs-proxy)
* [8. Admin API (Next.js Proxy)](#8-admin-api-nextjs-proxy) *(12 endpoints)*
* [9. Direct Browser-to-Backend APIs (`NEXT_PUBLIC_API_URL`)](#9-direct-browser-to-backend-apis-next_public_api_url) *(5 sub-groups)*
* [10. Client Caching & Error Reference](#10-client-caching--error-reference)

---

## 1. Architecture & Environment

The frontend communicates with the backend through two channels:
1. **Next.js API Routes (`http://localhost:3000/api/*`):** Same-origin routes that validate the user's NextAuth session cookie and attach server-side proxy headers (`TOR_PROXY_SECRET`) before forwarding requests to the backend.
2. **Direct Backend Requests (`NEXT_PUBLIC_API_URL`):** Browser-initiated requests sent directly to `http://localhost:5000` for public marketplace records, bookmarks, comments, identity verification, and government documents.

| Environment Variable | Purpose | Default |
| :--- | :--- | :--- |
| `INTERNAL_API_URL` | Backend URL used by Next.js server routes | `http://localhost:5000` |
| `NEXT_PUBLIC_API_URL` | Backend URL used by browser API clients | `http://localhost:5000` |
| `TOR_PROXY_SECRET` | Server-side shared secret for authenticated backend proxy headers | — |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID for NextAuth | — |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret for NextAuth | — |

---

## 2. Response & Client Helper Conventions

* **Backend Envelope:** Most responses follow `{ "success": true, "data": {} }`. Errors return `{ "success": false, "error": "..." }` (with `message` as a fallback; user-facing messages may be in Thai).
* **Client Helpers (`torApi.ts` / `adminApi.ts`):** Automatically unwrap and return the inner `data` field on success. On failure or non-JSON responses, they throw an `Error` enriched with `status` and `endpoint` properties.
* **Direct `fetch()`:** Use `fetch()` directly when you need top-level metadata such as `total` or `unread`.

---

## 3. Authentication (NextAuth)

### `GET | POST /api/auth/[...nextauth]`
* **Summary:** Handles Google OAuth sign-in, session management, and backend user synchronization.
* **Proxy Target:** `POST /api/users/sync` & `GET /api/users/status`
* **Client Integration:** NextAuth built-in hooks/helpers (`signIn`, `signOut`, `useSession`).
* **Parameters / Body:** Managed automatically by NextAuth.
* **Behavior & Rules:**
  * Session validation checks current backend account suspension status.
  * If suspended, the session sets `accountSuspended: true`, clears the user email, and redirects sign-in attempts to `/account-suspended`.
  * General authentication failures redirect to `/auth/error`.
* **Timeout & Errors:** Redirects to `/auth/error` or `/account-suspended`.

---

## 4. Profile API (Next.js Proxy)

All routes in this section require an active **NextAuth session**. The proxy extracts the session email and forwards requests to `/api/users/profile/:sessionEmail`.

### `GET /api/profile`
* **Summary:** Retrieves the signed-in user's profile.
* **Proxy Target:** `GET /api/users/profile/:sessionEmail`
* **Client Helper:** `getUserProfile(email)` (uses `email` strictly as a client-side cache key; the server enforces the session email).
* **Parameters / Body:** None.
* **Response:** Unwrapped user profile object (via helper) or `{ success, data }` (via `fetch`).
* **Timeout & Errors:** `30s` backend timeout → `504 Gateway Timeout` on timeout; `502 Bad Gateway` on connection failure.

### `PATCH /api/profile`
* **Summary:** Updates supplied profile fields for the signed-in user.
* **Proxy Target:** `PATCH /api/users/profile/:sessionEmail`
* **Client Helper:** `updateUserProfile(email, data)`
* **Request Body:** Partial profile object supporting contact info, contractor details, experience, project preferences, availability, financials, and qualification evidence:
  ```json
  {
    "name": "Alex Smith",
    "company": "Example Technology",
    "profileSummary": "Web application development team",
    "skills": ["React", "Node.js"],
    "experienceYears": 5,
    "minProjectBudget": 100000,
    "maxProjectBudget": 2000000
  }
  ```
* **Response:** Updated profile object.
* **Timeout & Errors:** `30s` backend timeout → `504 Gateway Timeout`; `502 Bad Gateway` on connection failure; `400` on validation errors.

---

## 5. Owner TOR API (Next.js Proxy)

All routes require an active **NextAuth session**. The catch-all proxy `/api/owner-tors/[[...path]]` forwards paths, query parameters, and bodies directly to backend `/api/tors/*`.

| Quick Jump | Client Helper | Action |
| :--- | :--- | :--- |
| [`POST /api/owner-tors`](#post-apiowner-tors) | `createTor(data)` | Create draft TOR |
| [`GET /api/owner-tors`](#get-apiowner-tors) | `getMyTors()`, `getDraftTors()` | List owner's TORs |
| [`GET /api/owner-tors/:id`](#get-apiowner-torsid) | `getTorById(id)` | Get single owned TOR |
| [`PATCH /api/owner-tors/:id`](#patch-apiowner-torsid) | `updateTor(id, data)` | Update draft TOR |
| [`DELETE /api/owner-tors/:id`](#delete-apiowner-torsid) | `deleteTor(id)` | Delete draft TOR |
| [`PATCH /api/owner-tors/:id/submit-review`](#patch-apiowner-torsidsubmit-review) | `submitTorReview(id)` | Submit draft for review |
| [`PATCH /api/owner-tors/:id/publish`](#patch-apiowner-torsidpublish) | `publishTor(id, applicationDeadline)` | Publish approved TOR |

### `POST /api/owner-tors`
* **Summary:** Creates a new draft TOR.
* **Proxy Target:** `POST /api/tors`
* **Client Helper:** `createTor(data)`
* **Request Body:** Requires `projectName` and `agencyName`:
  ```json
  {
    "projectName": "Procurement Management Platform",
    "agencyName": "Example Agency",
    "description": "Develop a procurement platform.",
    "objectives": ["Improve procurement tracking"],
    "scopeOfWork": ["Design and develop the platform"],
    "budget": 1000000,
    "referencePriceEstimate": 950000,
    "requirements": [
      {
        "category": "technicalRequirements",
        "description": "Web application development experience",
        "weight": 30,
        "mandatory": true
      }
    ]
  }
  ```
* **Response:** Created draft TOR object (`201 Created`).
* **Timeout & Errors:** `400` (validation error), `401` (no session).

### `GET /api/owner-tors`
* **Summary:** Lists TORs owned by the current user.
* **Proxy Target:** `GET /api/tors`
* **Client Helpers:** `getMyTors()`, `getDraftTors()` (passes `?status=draft`).
* **Query Parameters:**
  * `status` (string, optional — e.g., `?status=draft`).
* **Response:** Array of owned TOR objects.
* **Timeout & Errors:** `401`.

### `GET /api/owner-tors/:id`
* **Summary:** Retrieves a single TOR belonging to the current owner.
* **Proxy Target:** `GET /api/tors/:id`
* **Client Helper:** `getTorById(id)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Response:** Single TOR object.
* **Timeout & Errors:** `401`, `403`, `404`.

### `PATCH /api/owner-tors/:id`
* **Summary:** Updates fields on an owned draft TOR.
* **Proxy Target:** `PATCH /api/tors/:id`
* **Client Helper:** `updateTor(id, data)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:** Partial TOR fields. (Drafts under review are locked; content edits require re-review).
* **Response:** Updated TOR object.
* **Timeout & Errors:** `400`, `401`, `404`, `409` (locked under review).

### `DELETE /api/owner-tors/:id`
* **Summary:** Deletes an owned draft TOR.
* **Proxy Target:** `DELETE /api/tors/:id`
* **Client Helper:** `deleteTor(id)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Response:** Deletion confirmation.
* **Timeout & Errors:** `401`, `404`, `409`.

### `PATCH /api/owner-tors/:id/submit-review`
* **Summary:** Submits the current draft version for admin review.
* **Proxy Target:** `PATCH /api/tors/:id/submit-review`
* **Client Helper:** `submitTorReview(id)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:** None required.
* **Response:** Updated TOR status.
* **Timeout & Errors:** `401`, `404`, `409`.

### `PATCH /api/owner-tors/:id/publish`
* **Summary:** Publishes an approved TOR to the public marketplace.
* **Proxy Target:** `PATCH /api/tors/:id/publish`
* **Client Helper:** `publishTor(id, applicationDeadline)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:**
  * `applicationDeadline` (ISO date string, required — must be in the future, e.g., `"2026-12-31T17:00:00+07:00"`).
* **Behavior & Rules:** Requires approved owner verification and admin approval of the current TOR content version.
* **Response:** Published TOR object.
* **Timeout & Errors:** `400`, `401`, `403` (unverified), `409` (unapproved / stale version).

---

## 6. Matching & Contractor Dashboard (Next.js Proxy)

All routes require an active **NextAuth session** (`contractor` or `project_owner` role).

### `GET /api/matching`
* **Summary:** Fetches personalized TOR matching results for the signed-in user.
* **Proxy Target:** `GET /api/matching`
* **Query Parameters:**
  * `search` (string, optional): Searches project or agency names.
  * `source` (string, optional): `government` | `internal` | `all`.
  * `eligibility` (string, optional): Eligibility filter or `all`.
  * `sort` (string, optional): `asc` for ascending; defaults to descending.
  * `page` (number, optional): Defaults to `1`.
  * `limit` (number, optional): Max `100` (omit for full filtered list).
  * `refresh` (boolean, optional): `refresh=false` suppresses background refresh.
  * `retry` (boolean, optional): `retry=true` forces reload/retry.
  * `snapshot` (boolean, optional): `snapshot=true` returns stored snapshot (may alter metadata).
* **Response:**
  ```json
  {
    "success": true,
    "pending": 0,
    "failed": 0,
    "retrying": 0,
    "waitingForData": 0,
    "withoutCriteria": 0,
    "total": 0,
    "page": 1,
    "limit": 20,
    "data": []
  }
  ```
* **Timeout & Errors:** `55s` backend timeout → `504` on timeout; `502` on connection failure.

### `GET /api/matching/:torSource/:torId`
* **Summary:** Retrieves detailed requirement-by-requirement matching breakdown for a single TOR.
* **Proxy Target:** `GET /api/matching/:torSource/:torId`
* **Path Parameters:**
  * `torSource` (string, required): `government` | `internal`.
  * `torId` (24-char hex MongoDB ObjectId, required — use the MongoDB ObjectId even for `government` records, unlike the marketplace detail route which uses external `projectId`).
* **Response:** Includes `torId`, `torSource`, `contractorId`, `eligibility`, `mandatorySummary`, `mandatoryResults`, `matchingPercentage`, `matchingPercentageUpperBound`, `scoringStatus`, `weightingMethod`, `meetsDisplayThreshold`, `relevanceResults`, and `scoredResults`.
* **Timeout & Errors:** `400` (invalid source/ObjectId), `401`, `404`.

### `GET /api/contractor-dashboard`
* **Summary:** Retrieves dashboard summaries and score trends for the signed-in user.
* **Proxy Target:** `GET /api/matching/dashboard`
* **Query Parameters:**
  * `snapshot` (boolean, optional — only `snapshot=true` is forwarded).
* **Response:** Dashboard summary plus `historyAvailable`, `isCachedSnapshot`, `pending`, `failed`, and `waitingForData`.
* **Timeout & Errors:** `55s` backend timeout → `502 Bad Gateway` on any fetch failure or timeout.

> **Frontend Matching UI States & Display Rules:**
> * `matchingStatus`: `ready` | `stale` | `pending` | `unavailable`
> * `refreshState`: `ready` | `running` | `queued` | `retry_wait` | `failed` | `idle`
> * `analysisPipelineStatus`: `waiting_data` | `pending` | `processing` | `ready` | `retry_wait` | `failed` | `not_available`
> * `eligibility`: `eligible` | `ineligible` | `unknown` | `no_mandatory_requirements`
> * **Card Display Helper:** Renders a matching card only when score is finite, `> 39`, and `analysisPipelineStatus` has progressed past `waiting_data`. Saved bookmark scores appear with `scoringStatus: "saved_snapshot"`.

---

## 7. Notifications (Next.js Proxy)

All routes require an active **NextAuth session**. The proxy derives the user from the session and strips any client-supplied `userId` query parameter.

### `GET /api/notifications`
* **Summary:** Retrieves notifications for the signed-in user.
* **Proxy Target:** `GET /api/notifications`
* **Client Helper:** `getContractorNotifications(userId)` (returns `data` array; use `fetch()` directly to read top-level `total` and `unread`).
* **Parameters / Body:** None.
* **Response:** `{ success, total, unread, data }`.
* **Timeout & Errors:** `30s` backend timeout → `504` on timeout.

### `PATCH /api/notifications/:id/read`
* **Summary:** Marks one of the signed-in user's notifications as read.
* **Proxy Target:** `PATCH /api/notifications/:id/read`
* **Client Helper:** `markContractorNotificationAsRead(notificationId)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:** None required.
* **Response:** Updated notification object.
* **Timeout & Errors:** `15s` backend timeout → `502` on fetch failure; `400`, `404`.

---

## 8. Admin API (Next.js Proxy)

Dashboard, user management, and TOR review routes require a signed-in email on the **frontend admin allowlist**. The logs and RSS department routes currently validate the signed-in session only.

| Quick Jump | Client Helper | Action |
| :--- | :--- | :--- |
| [`GET /api/admin/dashboard`](#get-apiadmindashboard) | — | Overview counts, activity, or charts |
| [`GET /api/admin/logs`](#get-apiadminlogs) | — | Paginated activity logs |
| [`GET /api/admin/users`](#get-apiadminusers) | `getAdminUsers()` | List all users |
| [`GET /api/admin/users/:id`](#get-apiadminusersid) | `getAdminUserById(id)` | Get single user |
| [`PATCH /api/admin/users/:id/status`](#patch-apiadminusersidstatus) | `updateAdminUserStatus(id, isActive)` | Activate / suspend user |
| [`GET /api/admin/tors`](#get-apiadmintors) | `getAdminTors()` | List all TORs across owners |
| [`PATCH /api/admin/tors/:id/review`](#patch-apiadmintorsidreview) | `reviewAdminTor(id, decision, comment, version)` | Approve or request changes on TOR |
| [`GET /api/admin/rss-departments`](#get-apiadminrss-departments-1) | — | List RSS departments & sync status |
| [`POST /api/admin/rss-departments`](#post-apiadminrss-departments-1) | — | Add RSS department |
| [`PATCH /api/admin/rss-departments/:id`](#patch-apiadminrss-departmentsid-1) | — | Toggle active status / rename department |
| [`DELETE /api/admin/rss-departments/:id`](#delete-apiadminrss-departmentsid-1) | — | Remove RSS department |
| [`POST /api/admin/rss-departments/sync-now`](#post-apiadminrss-departmentssync-now-1) | — | Trigger background RSS sync |

### `GET /api/admin/dashboard`
* **Summary:** Retrieves admin overview counts, recent activity, or chart statistics depending on query flags.
* **Proxy Target:** `GET /api/admin/dashboard` (or `/activity`, `/charts`)
* **Query Parameters:**
  * `section=activity` (optional — returns recent activity; takes precedence if combined with `charts=true`).
  * `charts=true` (optional — returns monthly TOR stats and user distribution).
  * *(No params)* — returns counts for `users`, `tors`, `pendingVerifications`, and `pendingTorReviews`.
* **Response:** Requested dashboard dataset.
* **Timeout & Errors:** `15s` backend timeout → `502` on fetch failure or non-JSON backend response.

### `GET /api/admin/logs`
* **Summary:** Retrieves paginated system activity logs.
* **Proxy Target:** `GET /api/admin/dashboard/logs`
* **Query Parameters:**
  * `category` (string, optional)
  * `search` (string, optional)
  * `page` (number, optional — defaults to `1`)
  * `limit` (number, optional — defaults to `50`)
* **Response:** Returns `total`, `page`, `totalPages`, and `data`.
* **Timeout & Errors:** `401`, `502`.

### `GET /api/admin/users`
* **Summary:** Lists all platform users.
* **Proxy Target:** `GET /api/admin/users`
* **Client Helper:** `getAdminUsers()` (returns unwrapped `data` array).
* **Parameters / Body:** None.
* **Response:** Array of user objects.
* **Timeout & Errors:** `401`, `403`.

### `GET /api/admin/users/:id`
* **Summary:** Retrieves details for a single user.
* **Proxy Target:** `GET /api/admin/users/:id`
* **Client Helper:** `getAdminUserById(id)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Response:** User object.
* **Timeout & Errors:** `401`, `403`, `404`.

### `PATCH /api/admin/users/:id/status`
* **Summary:** Updates a user account's activation (`isActive`) status.
* **Proxy Target:** `PATCH /api/admin/users/:id/status`
* **Client Helper:** `updateAdminUserStatus(id, isActive)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:**
  * `isActive` (boolean, required).
* **Response:** Updated user object.
* **Timeout & Errors:** `400`, `401`, `403`, `404`.

### `GET /api/admin/tors`
* **Summary:** Lists all TORs across all project owners.
* **Proxy Target:** `GET /api/admin/tors`
* **Client Helper:** `getAdminTors()`
* **Parameters / Body:** None.
* **Response:** Array of TOR objects.
* **Timeout & Errors:** `401`, `403`.

### `PATCH /api/admin/tors/:id/review`
* **Summary:** Submits an admin review decision for a draft TOR version.
* **Proxy Target:** `PATCH /api/admin/tors/:id/review`
* **Client Helper:** `reviewAdminTor(id, decision, comment, version)`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:**
  ```json
  {
    "decision": "changes_requested",
    "comment": "Please clarify the delivery milestones.",
    "version": 1
  }
  ```
  * `decision`: `"approved"` | `"changes_requested"`
  * `comment`: Required if `changes_requested` (max `5,000` characters).
  * `version`: Content version number reviewed.
* **Response:** Updated TOR review record.
* **Timeout & Errors:** `400`, `401`, `403`, `409` (stale version).

### `GET /api/admin/rss-departments`
* **Summary:** Lists monitored e-GP RSS departments and current background sync status.
* **Proxy Target:** `GET /api/admin/rss-departments`
* **Parameters / Body:** None.
* **Response:** `{ success, data: { departments, syncStatus } }`.
* **Timeout & Errors:** `401`, `403`, `500`.

### `POST /api/admin/rss-departments`
* **Summary:** Adds a new 4-digit department code to the RSS sync list.
* **Proxy Target:** `POST /api/admin/rss-departments`
* **Request Body:** `{ "deptId": "0706", "name": "กรมทางหลวง" }`.
* **Response:** `201 Created` with created department under `data`.
* **Timeout & Errors:** `400`, `401`, `403`, `409` (duplicate `deptId`).

### `PATCH /api/admin/rss-departments/:id`
* **Summary:** Updates a monitored RSS department's `isActive` status or `name`.
* **Proxy Target:** `PATCH /api/admin/rss-departments/:id`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Request Body:** `{ "isActive": false }` and/or `{ "name": "..." }`.
* **Response:** `200 OK` with updated department under `data`.
* **Timeout & Errors:** `400`, `401`, `403`, `404`.

### `DELETE /api/admin/rss-departments/:id`
* **Summary:** Removes a department from the RSS sync list.
* **Proxy Target:** `DELETE /api/admin/rss-departments/:id`
* **Path Parameters:**
  * `id` (MongoDB ObjectId, required).
* **Response:** `200 OK` with `{ id }` under `data`.
* **Timeout & Errors:** `400`, `401`, `403`, `404`.

### `POST /api/admin/rss-departments/sync-now`
* **Summary:** Starts an immediate background RSS sync across active departments.
* **Proxy Target:** `POST /api/admin/rss-departments/sync-now`
* **Parameters / Body:** None.
* **Response:** `202 Accepted` with `{ success, message }`.
* **Timeout & Errors:** `401`, `403`, `409` (sync already running).

---

## 9. Direct Browser-to-Backend APIs (`NEXT_PUBLIC_API_URL`)

These calls bypass Next.js API routes and go directly from the browser to `NEXT_PUBLIC_API_URL`.

* **Sub-sections:** [Marketplace](#marketplace) · [Bookmarks](#bookmarks) · [Comments](#comments) · [Identity Verification (KYC)](#identity-verification-kyc) · [Government Project Documents](#government-project-documents-url--fetch-helpers)

### Marketplace
* **`GET /api/tors/market`** — Helper: `getMarketTors(signal?)` — Lists public marketplace TORs (supports `AbortSignal`).
* **`GET /api/tors/market/:projectId`** — Helper: `getMarketTorById(projectId)` — Fetches single marketplace record by external `projectId` or internal MongoDB ObjectId.
* **`GET /api/tors/drafts`** — Helper: `getSharedDraftTors()` — Lists public shared draft TORs.

### Bookmarks
* **`POST /api/bookmarks`** — Helpers: `createBookmark(...)`, `createInternalBookmark(...)` — Creates/updates a government (`projectId`) or internal (`torId`) bookmark.
* **`GET /api/bookmarks?userId=:userId`** — Helper: `getBookmarks(userId)` — Lists user bookmarks.
* **`DELETE /api/bookmarks/:userId/:projectId`** — Helper: `deleteBookmark(userId, projectId)` — Deletes a government bookmark using external `projectId`.
* **`DELETE /api/bookmarks/internal/:userId/:torId`** — Helper: `deleteInternalBookmark(userId, torId)` — Deletes an internal bookmark using MongoDB ObjectId.

### Comments
* **`GET /api/comments/:projectId`** — Lists comments for a project.
* **`POST /api/comments`** — Creates a comment (`{ userId, userName, projectId, content }`).
* **`DELETE /api/comments/:commentId`** — Deletes a comment (`{ userId }` in JSON body).

### Identity Verification (KYC)
* **`GET /api/verifications/me/:userId`** — Fetches user's verification status/details.
* **`POST /api/verifications`** — Helper: `submitIdentityVerification({ userId, citizenId, laserCode, email, phone, document })` — Submits `FormData` (JPEG, PNG, or PDF up to `10 MiB`; do **not** manually set `Content-Type` so the browser sets the multipart boundary).
* **`GET /api/verifications/admin?adminId=:adminId`** — Lists verification requests.
* **`GET /api/verifications/admin/:id?adminId=:adminId`** — Fetches single verification request.
* **`PATCH /api/verifications/admin/:id/approve`** — Approves verification request (`{ adminId }`).
* **`PATCH /api/verifications/admin/:id/reject`** — Rejects verification request (`{ adminId, reason }`).
* **`GET /api/verifications/admin/:id/document?adminId=:adminId`** — Fetches uploaded verification document.

### Government Project Documents (URL & Fetch Helpers)
* **`getLocalProjectDocuments(projectId, signal?)`** — Calls `GET /api/gov-projects/:projectId/documents/local` to list extracted PDFs.
* **`getLocalDocumentUrl(relativeUrl)`** — Builds full URL to view a local PDF inline.
* **`getGovProjectDocumentDownloadUrl(projectId)`** — Builds download URL for the price-estimate ZIP archive.
* **`getGovProjectInvitationDownloadUrl(projectId)`** — Builds download URL for the invitation ZIP archive.
* **`getGovProjectDraftEbiddingDownloadUrl(projectId)`** — Builds download URL for the draft e-bidding ZIP archive.

---

## 10. Client Caching & Error Reference

### Client-Side Snapshot Cache
The frontend caches marketplace records, shared drafts, bookmarks, profiles, and notifications:
* **Cache Readers:** `readMarketSnapshot()`, `readSharedDraftSnapshot()`, `readBookmarkSnapshot(email)`, `readNotificationSnapshot(email)`.
* **Cache Invalidation:** TOR mutations automatically invalidate marketplace and shared-draft caches; bookmark mutations invalidate bookmark caches.

### HTTP Error Codes

| HTTP Status | Meaning |
| :--- | :--- |
| `400 Bad Request` | Invalid input or validation error |
| `401 Unauthorized` | Missing or expired NextAuth session |
| `403 Forbidden` | Access denied, role/allowlist failure, or `ACCOUNT_SUSPENDED` |
| `404 Not Found` | Requested record not found |
| `409 Conflict` | Workflow state or content version conflict |
| `500 Internal Server Error` | Configuration or unhandled backend error |
| `502 Bad Gateway` | Backend connection failure or non-JSON response |
| `504 Gateway Timeout` | Backend request exceeded route timeout (`15s`–`55s`) |