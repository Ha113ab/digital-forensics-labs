# Operational Implementation Plan: Dark Web Monitoring & Threat Intelligence

**Focus:** Program implementation — 90-day rollout, SIEM/SOAR integration, tiered response, legal coordination
**Deliverables in this project:** 90-day phased implementation plan · General Counsel briefing deck outline

## What I did

I wrote the operational plan for launching an enterprise dark web monitoring and threat intelligence program in 90 days — watching underground forums and marketplaces for exposed company credentials, leaked data, and planned attacks before they reach the perimeter. The plan embeds the program into existing SOC workflows rather than running it as a side project, and pairs the technical rollout with a briefing built for the General Counsel, because the legal exposure is half the point.

## The 90-day plan

| Phase | Timeline | Focus |
|-------|----------|-------|
| 1 — Foundation | Weeks 1–2 | Vendor selection and contracting, monitoring scope (domains, email domains, executive names, brands), data-handling protocols with Legal |
| 2 — Technical Integration | Weeks 3–5 | Tool deployment, SIEM/SOAR API integration, alert thresholds and severity levels, secure evidence chain of custody |
| 3 — Process Development | Weeks 6–8 | Dark web incident response playbooks, SOC analyst training, notification templates, tabletop exercise |
| 4 — Operational Handoff | Weeks 9–12 | Transition to business-as-usual, monthly threat briefings, quarterly review cadence — target mean time to respond under 24 hours |

## How response is tiered

- **Tier 1 (Critical):** Active threat against executives or core infrastructure → immediate executive briefing and IR activation
- **Tier 2 (High):** Privileged-user credential exposure → forced password reset and account review
- **Tier 3 (Medium):** Brand mentions and forum chatter → monitored, folded into weekly briefings
- **Tier 4 (Low):** Already-public or non-actionable data → logged for trend analysis

## The legal angle

The General Counsel briefing makes the case in legal terms: the program demonstrates duty of care, enables timely breach notification (GDPR, CCPA, SEC), preserves evidence under chain of custody for prosecution, and does it with safeguards — monitoring limited to company assets, Legal review before any external action, and defined law-enforcement coordination procedures.

📄 Full plan and briefing: [document.md](document.md)


**Full document as PDF:** [document.pdf](document.pdf)
