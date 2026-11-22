This proposal describes how the maintenance team would support StealOR after deployment and client handover. StealOR helps users discover software procurement TORs, compare contractor qualifications with TOR requirements, review draft TORs, and track project status. Its planned services include Google sign-in, role-specific workflows, external TOR collection, and notifications.

**Proposed term:** 12 months after production handover.

## Scope of maintenance

| Covered maintenance | Exclusions |
| --- | --- |
| Routine monitoring, database health checks, and maintenance reports | Manual correction of inaccurate data entered by users |
| Security fixes and supported dependency updates | Major platform migrations or architecture redesigns without approval |
| Fixes for notification delivery bugs | New SMS or LINE notification features |

## Service level agreement (SLA)

**Proposed service hours:** Monday through Thursday, 13:00–18:00 Thailand time, excluding public holidays. After-hours acknowledgment for P1 incidents depends on an agreed and funded on-call roster. The table lists proposed response and resolution targets.

| Priority | Example | First response target | Resolution target |
| --- | --- | --- | --- |
| P1 Critical | Platform outage | Within 1 hour | 8 hours |
| P2 High | Google sign-in fails for many users or matching is unavailable | 3–4 hours | 2 business days |
| P3 Medium | Notification failure or a noncritical TOR filter bug | 1 business day | 5 business days |
| P4 Low | Minor visual or layout issue | 3 business days | Next scheduled release |

## Preventive maintenance

The proposal calls for four formal preventive reviews per year, with monthly operational checks and an annual architecture risk review.

| Frequency | Activities |
| --- | --- |
| Monthly | Review uptime, errors, and backend logs. |
| Quarterly | Test Google sign-in, role restrictions, the TOR import and sync fallback, search and matching, draft TOR comments, and notifications. |
| Annually | Review architecture risks. |

## Security patching

1. Identify vulnerabilities through dependency scans and security advisories.
2. Assess severity and potential impact on StealOR.
3. Apply temporary measures when needed to reduce immediate risk.
4. Apply and test available security fixes.
5. Deploy the fixes and monitor the application for problems.

## Reporting and communication

The proposed monthly maintenance report would cover:

- System availability and major incidents.
- Reported, resolved, and pending issues.
- Security patches and dependency updates.
- Preventive maintenance activities.
- Recommendations for system improvements.

## Proposed fee

The proposed fee is **THB 2,000 per month (THB 24,000 per year)**. It covers agreed bug fixes, routine monitoring, security patching, preventive maintenance, and reporting.

Read the full [Software Maintenance Agreement Proposal in Google Docs](https://docs.google.com/document/d/1nVj9VziHQ94QlCcTNO__mRNnUYrEItJY9UwNtblKCyg/edit?usp=sharing).
