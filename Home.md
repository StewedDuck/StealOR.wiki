
# TOR Platform — Project Wiki & Documentation

Welcome to the central documentation for the TOR Platform. This wiki contains full details on system roles, technical pipelines, coding standards, and security policies.

---

# Table of Contents
1. [System Roles & Main Features](#system-roles--main-features)
2. [Data Pipeline & AI Integration](#data-pipeline--ai-integration)
3. [Developer Guide & Standards](#developer-guide--standards)
4. [Security & Testing Guidelines](#security--testing-guidelines)

---

# System Roles & Main Features

The platform provides dedicated features across three primary user roles:

## System Roles

### 1. Contractor
Contractors use the platform to discover TOR projects matching their qualifications.
* **Key Functions:**
  * Browse, search, and filter TOR projects.
  * Create and maintain company qualification profiles.
  * View automatic qualification matching scores and breakdown (matched vs. unmatched).
  * Adjust matching thresholds and receive partial-match recommendations.
  * Bookmark TORs and receive deadline notifications.
  * Review draft TORs and provide feedback/comments to Project Owners.

### 2. Project Owner
Project Owners represent government agencies or organizations publishing TOR projects.
* **Key Functions:**
  * Create, edit, and upload TOR documents.
  * Save draft TORs and configure requirements (assign weights, mark mandatory criteria).
  * Review feedback from contractors and reply to comments.
  * Submit TORs for administrative verification and publish verified TORs.
  * Track project lifecycle status and view top matched contractors.

### 3. Admin
Admins govern and monitor overall platform health.
* **Key Functions:**
  * Manage user accounts (activation, suspension).
  * Review pending TOR verification requests before public release.
  * Monitor external TOR data scraping/ingestion pipelines.
  * Audit platform logs, system activities, and user reports.

---

## Complete Features Matrix

* [ ] Google Authentication & Role-based Access Control
* [ ] Contractor / Project Owner / Admin Dashboards
* [ ] TOR Collection from external public sector sources & PDF export
* [ ] Vertex AI TOR Information Extraction
* [ ] Automated Requirement Matching Engine & Match % Calculation
* [ ] Draft TOR Creation, Review, Feedback & Verification Workflow
* [ ] Deadline Notifications (Email)
* [ ] Thai Language Support

---

# Data Pipeline & AI Integration

## Collection Pipeline

```text
External TOR Sources (APIs / Government Sites)
        ↓
Data Collection Engine
        ↓
TOR Document / Data Processing
        ↓
Vertex AI Information Extraction
        ↓
MongoDB Atlas
        ↓
TOR Marketplace
        ↓
Qualification Matching Engine
```

## Vertex AI Integration

Google Vertex AI is utilized for document parsing and intelligent semantic matching.

### Primary Tasks:
1. Parsing raw text/PDF documents into structured JSON entities.
2. Isolating required qualifications, budget, and deadlines.
3. Comparing contractor qualification trees against project requirements.

### Extracted Data Structure Sample
```json
{
  "projectName": "Government Software Development Project",
  "budget": 5000000,
  "closingDate": "2026-10-30",
  "requirements": [
    "Minimum 3 years software development experience",
    "ISO 27001 certification",
    "Experience with government systems"
  ]
}
```

### Matching Result Payload Sample
```json
{
  "matchPercentage": 80,
  "matched": [
    "Software development experience",
    "Government project experience"
  ],
  "unmatched": [
    "ISO 27001 certification"
  ]
}
```

---

# Developer Guide & Standards

## Team Workflow & Branching Rules

### Main Branch Protection
* **Direct pushes to `main` are strictly prohibited.**
* All changes must be submitted via Feature Branch → Pull Request → Code Review → Approval → Merge.

### Branch Naming
Format: `<category>/<sub-issue>`

* **Allowed Categories:** `frontend`, `backend`, `database`, `security`, `test`, `ai`, `docs`, `devops`, `refactor`, `fix`, `feature`
* **Examples:**
  * `frontend/tor_market`
  * `backend/matching_api`
  * `ai/tor_extraction`

---

## Commit Message Standards

Format: `<type>: <short description>`

* **Allowed Types:** `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `style`, `perf`, `build`
* **Examples:**
  * `feat: add tor marketplace`
  * `fix: resolve tor filtering bug`
  * `refactor: simplify matching service`

---

## Pull Request Guidelines & Template

Every PR requires review and approval by at least one team member.

### PR Template

```markdown
## Description
Short description of the pull request.

## Relates to issue
#issue_number

## Changes
### Subproblem 1
- Description

### Subproblem 2
- Description

## Screenshots

## Checklist
- [ ] Code runs successfully
- [ ] No merge conflicts
- [ ] Reviewed locally
- [ ] Documentation updated
- [ ] Naming conventions followed
- [ ] No sensitive data exposed
```

---

## Code Quality & Style Standard

### General Rules
* Keep functions small, clean, and focused on a single responsibility.
* Avoid hardcoding values; always utilize environment variables.
* Separate business logic from presentation UI components.

### Naming Conventions
* **Variables & Functions:** `camelCase` (e.g., `fetchTorData()`, `contractorProfile`)
* **Classes & React Components:** `PascalCase` (e.g., `MatchingEngine`, `TorCard.tsx`)
* **Constants:** `UPPER_SNAKE_CASE` (e.g., `MAX_UPLOAD_SIZE`, `DEFAULT_MATCH_THRESHOLD`)

### API Response Format

#### Success
```json
{
  "success": true,
  "data": {},
  "message": "Request successful"
}
```

#### Error
```json
{
  "success": false,
  "error": "Invalid input details"
}
```

---

# Security & Testing Guidelines

## Security Rules
* Never commit `.env` or credential files to source control.
* Restrict role access server-side (validate authentication tokens on API handlers).
* Ensure upload validation for user-submitted TOR documents.
* Adhere to PDPA regulations regarding contractor profile data.

## Testing Guidelines
* Write unit tests for core services (Matching Engine, AI response parsers).
* Manually test access control across Contractor, Project Owner, and Admin workflows locally.