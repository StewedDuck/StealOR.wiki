
# TOR Platform — Project Wiki & Documentation

Welcome to the central documentation for the TOR Platform. This wiki contains full details on system roles, technical pipelines, coding standards, and security policies.

---

# Table of Contents

**Setup guide:** [Google Sign-In Setup Guide for Teams Cloning StealOR](Google-Sign-In-Setup-Guide)

**Requirements:** [Software Requirements Specification](Software-Requirements-Specification)


1. [System Roles & Main Features](#system-roles--main-features)
2. [Data Pipeline & AI Integration](#data-pipeline--ai-integration)
   - [Vertex AI Setup](Vertex-AI-Setup)
3. [Developer Guide & Standards](#developer-guide--standards)
   - [MongoDB Atlas Setup](MongoDB-Atlas-Setup)
4. [Security & Testing Guidelines](#security--testing-guidelines)
5. [Project Development Process](#project-development-process)
   - [1. Planning](#1-planning)
   - [2. Analysis](#2-analysis)
   - [3. Design (Ongoing Improvements)](#3-design-ongoing-improvements)
   - [4. Implementation](#4-implementation)
   - [5. Testing & Integration](#testing-integration)
   - [6. Maintenance](#maintenance)
6. [Use Case Modeling](#use-case-modeling)
7. [System Architecture](#system-architecture)
8. [Sequence Diagram](#sequence-diagram)
9. [Entity Relationship Diagram](#entity-relationship-diagram)
10. [Scrum Workflow](#scrum-workflow)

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
Qualification Matching Engine
```

## Vertex AI Integration

[Vertex AI Setup](Vertex-AI-Setup) covers Google Cloud configuration, backend credentials, and how to test the connection.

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

[MongoDB Atlas Setup](MongoDB-Atlas-Setup) walks through creating or joining a cluster and connecting the StealOR backend.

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

---

# Project Development Process

## 1. Planning

Focus on HOW and WHEN we plan to develop the project.

- Use the SRS as a guide for project planning.
- Assign tasks and responsibilities to team members.
- Plan features for each Sprint.
- Review progress after each iteration.
- Set deadlines and milestones.

## 2. Analysis

Focus on WHAT the system needs to do.

- Identify and refine user requirements.
- Define functional and non-functional requirements.
- Identify user roles: Contractor, Project Owner, and Admin.
- Document user interactions in a Use Case Diagram.
- Define system constraints and business rules.
- Document and update requirements in the SRS.

## 3. Design (Ongoing Improvements)

Focus on HOW the system is structured and how users interact with it.

- Implemented the UI/UX for core features.
- Established the Frontend, Backend, MongoDB, and AI service architecture.
- Continue improving interface consistency and usability.
- Complete and refine the Use case modeling and Sequence Diagram.
- Keep system design aligned with implementation changes.

## 4. Implementation

Focus on building system features based on the requirements and design.

- Implemented TOR creation, management, and publishing.
- Implemented draft TOR reviews and approval controls.
- Developed TOR matching and saved items.
- Implemented dashboards and notifications.
- Added role-based access control.
- Continue refining features and resolving implementation issues.

<a id="testing-integration"></a>
## 5. Testing & Integration (การทดสอบและการรวมระบบ)

Focus on verifying system behavior and integration through available tests.

- Added automated tests for core features and access controls.
- Tested matching calculations and cache behavior.
- Added tests for external data integration using mock data.
- Configured GitHub Actions for automated checks.
- Included selected performance and security checks.
- Plan complete browser-based workflow testing for each user role.
- Plan usability testing with real users.

<a id="maintenance"></a>
## 6. Maintenance (แผนการบำรุงรักษาระบบ)

Focus on keeping the system reliable, secure, and up to date after deployment.

- Plan ongoing monitoring using existing logs and health checks.
- Address reported bugs and issues.
- Plan improvements based on user feedback.
- Schedule dependency and integration updates.
- Verify database backup settings and establish recovery procedures.
- Retest affected features after updates.
- Maintain system documentation as the system changes.

See the [Software Maintenance](Software-Maintenance) page for the proposed maintenance scope, service targets, review schedule, reporting, and fee.

---

# Use Case Modeling

The diagram shows the Contractor, Project Owner, and Admin interactions with StealOR and its external systems.

![StealOR Use Case Diagram](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/use_case_diagram_final.png)

---

# System Architecture

![StealOR system architecture diagram](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/system-architecture.png)

---

# Sequence Diagram

StealOR — High-Level Architecture (Automated RSS to AI). The sequence below reproduces the flow in the supplied diagram.

```mermaid
sequenceDiagram
    actor Cron as Cron Scheduler
    participant RSS as RSS Watcher (autoSync)
    participant EGP as e-GP System (Gov Server)
    participant DB as MongoDB
    participant Pipeline as Data Pipeline (runSafePipeline)
    participant AI as Gemini AI
    Cron->>RSS: Trigger ตามรอบเวลา
    Note over RSS,DB: Phase 1: ค้นหาโครงการใหม่ (Monitor & Filter)
    RSS->>EGP: ดึงประกาศจัดซื้อจัดจ้างล่าสุด (RSS Feed)
    EGP-->>RSS: รายการโครงการใหม่
    loop เฉพาะโครงการที่เพิ่มมาใหม่หรือมีการเปลี่ยนแปลง
        RSS->>DB: บันทึกข้อมูลเบื้องต้น (Upsert ชื่อ, หน่วยงาน, งบ)
        RSS->>Pipeline: ส่ง Project ID ให้ประมวลผลต่อ
        Note over EGP,Pipeline: Phase 2: โหลดเอกสาร (Document Extraction)
        Pipeline->>EGP: ค้นหาและดาวน์โหลดไฟล์ TOR / ประกาศ (ZIP)
        EGP-->>Pipeline: ไฟล์เอกสาร PDF
        Note over Pipeline,AI: Phase 3: วิเคราะห์ด้วย AI (AI Analysis)
        Pipeline->>Pipeline: แปลง PDF เป็นข้อความ (Text/OCR)
        Pipeline->>AI: ส่งข้อความให้วิเคราะห์หา ราคากลาง, ขอบเขตงาน, วันปิดรับ
        AI-->>Pipeline: ส่งกลับผลวิเคราะห์ในรูปแบบ JSON
        Note over DB,Pipeline: Phase 4: อัปเดตฐานข้อมูล (DB Import)
        Pipeline->>DB: บันทึกผลการวิเคราะห์เชิงลึกลงฐานข้อมูล
        Pipeline-->>RSS: ประมวลผลเสร็จสิ้น
    end
```

---

# Entity Relationship Diagram

![StealOR Entity Relationship Diagram](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/ER_diagram_final.png)

---

# Scrum Workflow

![Scrum Workflow](https://raw.githubusercontent.com/wiki/StewedDuck/StealOR/assets/Scrum_workflow.png)
