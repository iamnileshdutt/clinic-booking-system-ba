<p align="center">
  <img src="https://img.shields.io/badge/Domain-Healthcare%20IT-0077B6?style=for-the-badge" alt="Healthcare IT"/>
  <img src="https://img.shields.io/badge/Methodology-Agile%20%2F%20Waterfall%20Hybrid-FF6B35?style=for-the-badge" alt="Agile/Waterfall"/>
  <img src="https://img.shields.io/badge/Status-Delivered-00B894?style=for-the-badge" alt="Delivered"/>
  <img src="https://img.shields.io/badge/Duration-10%20Days-6C5CE7?style=for-the-badge" alt="10 Days"/>
</p>

# 🏥 Clinic Appointment Booking System

### End-to-End Business Analysis — From Discovery to Signed-Off BRD

> A complete freelance business analysis engagement for a private healthcare clinic, transforming a paper-based appointment register into a fully specified digital booking platform. This repository contains production-ready BA deliverables that were used to brief a development team.

---

## 📑 Table of Contents

- [Case Study Overview](#-case-study-overview)
- [The Business Problem](#-the-business-problem)
- [My Approach & Methodology](#-my-approach--methodology)
- [Project Deliverables](#-project-deliverables)
- [Key Metrics & Strategic Impact](#-key-metrics--strategic-impact)
- [Tools & Frameworks](#-tools--frameworks)
- [Repository Structure](#-repository-structure)
- [About Me](#-about-me)

---

## 📋 Case Study Overview

| Attribute | Detail |
| :--- | :--- |
| **Client** | Private Multi-Speciality Clinic, Chandigarh, India |
| **Industry** | Healthcare / Medical Services |
| **Engagement Type** | Freelance — Fixed-Price Contract |
| **Duration** | 10 Working Days |
| **My Role** | Lead Business Analyst |
| **Key Skills Demonstrated** | Stakeholder Interviews, Requirements Elicitation, BPMN 2.0 Process Mapping, BRD/FRD Authoring, Agile User Story Writing, MoSCoW Prioritisation |

---

## 🔍 The Business Problem

The clinic operated on a **paper-based diary register** for all patient scheduling — a system that had remained unchanged for over 8 years. As patient volume grew, the cracks became impossible to ignore:

| Pain Point | Measured Impact |
| :--- | :--- |
| Missed appointments due to busy phone lines | ~12 per week |
| Double-bookings from manual diary errors | ~4 per week |
| Receptionist time spent on phone scheduling | ~4 hours/day |
| Monthly revenue leakage from scheduling failures | **₹18,000/month (₹2.16L/year)** |
| Patient complaints about booking difficulty | Increasing quarter-over-quarter |

**The clinic needed a clear, developer-ready specification** for a digital booking system — not just a wish list, but a structured requirements package with prioritised features, process maps, acceptance criteria, and sign-off documentation that a development vendor could estimate and build from.

---

## 🧭 My Approach & Methodology

I followed a structured BA lifecycle adapted for small-business engagements:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        BUSINESS ANALYSIS LIFECYCLE                         │
├─────────┬─────────────┬──────────────┬──────────────┬──────────────────────┤
│ Day 1   │ Days 2-3    │ Days 4-5     │ Days 6-7     │ Days 8-10            │
│         │             │              │              │                      │
│ DISCOVER│ MAP         │ SPECIFY      │ PRIORITISE   │ DOCUMENT & SIGN-OFF  │
│         │             │              │              │                      │
│ Stake-  │ As-Is BPMN  │ Functional   │ User Stories │ Compile BRD          │
│ holder  │ process map │ requirements │ with Given-  │ Internal review      │
│ inter-  │             │ (SHALL /     │ When-Then    │ Stakeholder          │
│ views & │ To-Be BPMN  │ SHOULD)      │ acceptance   │ walkthrough          │
│ problem │ with auto-  │              │ criteria     │ Sign-off             │
│ framing │ mation pts  │ Non-func.    │              │                      │
│         │             │ requirements │ MoSCoW       │ Handover to          │
│         │             │ (security,   │ matrix       │ development vendor   │
│         │             │ performance) │              │                      │
└─────────┴─────────────┴──────────────┴──────────────┴──────────────────────┘
```

**Key activities performed:**
1. **Stakeholder Interviews** — Conducted structured 1:1 sessions with the Head Doctor, Receptionist, and a sample of 3 patients to capture pain points, expectations, and constraints.
2. **Current-State Analysis** — Shadowed the receptionist for a half-day to observe the actual paper-based workflow, noting every manual step, handoff, and failure point.
3. **Process Re-engineering** — Designed the optimised To-Be flow, identifying 5 automation opportunities (OTP verification, calendar sync, SMS engine, slot locking, reporting).
4. **Requirements Authoring** — Wrote 20 functional requirements using IEEE 830 SHALL/SHOULD notation, grouped by module.
5. **User Story Mapping** — Created 15 user stories across 3 personas with Given-When-Then acceptance criteria.
6. **Prioritisation Workshop** — Facilitated a MoSCoW session with the Head Doctor and Receptionist to align Phase 1 scope with ₹1.5L budget.

---

## 📂 Project Deliverables

| # | Document | Description | View |
| :--- | :--- | :--- | :--- |
| 1 | **Business Requirements Document (BRD)** | 8-section formal BRD covering executive summary, stakeholder analysis, scope definition, 20 functional requirements (SHALL/SHOULD), non-functional requirements (HIPAA-aligned security, performance SLAs), assumptions, constraints, and sign-off sheet. | [📄 Open BRD](./documents/BRD.md) |
| 2 | **User Stories & Prioritisation** | 15 Agile user stories across 3 personas (Patient, Receptionist, Doctor) with Given-When-Then acceptance criteria. Includes a complete MoSCoW prioritisation matrix with business rationale for each item. | [📄 Open User Stories](./documents/User_Stories.md) |
| 3 | **As-Is Process Map** | BPMN 2.0 diagram of the current paper-based booking flow with swimlanes for Patient, Receptionist, and Doctor. Highlights bottlenecks and manual handoff points. | [📊 View Diagram](./assets/) |
| 4 | **To-Be Process Map** | BPMN 2.0 diagram of the redesigned digital flow showing 5 automation points (self-service booking, OTP verification, calendar sync, SMS notifications, reporting). | [📊 View Diagram](./assets/) |

---

## 📈 Key Metrics & Strategic Impact

<table>
  <tr>
    <td align="center"><strong>40%</strong><br/>Target reduction<br/>in no-shows</td>
    <td align="center"><strong>50%</strong><br/>Reduction in<br/>receptionist phone time</td>
    <td align="center"><strong>₹2.16L/yr</strong><br/>Revenue leakage<br/>to be recovered</td>
    <td align="center"><strong>3 months</strong><br/>Expected payback<br/>period</td>
  </tr>
</table>

---

## 🛠 Tools & Frameworks

| Category | Tools Used |
| :--- | :--- |
| **Process Mapping** | draw.io (diagrams.net) — BPMN 2.0 notation |
| **Requirements Documentation** | Microsoft Word, Markdown (GitHub-rendered) |
| **Prioritisation** | MoSCoW Framework |
| **User Stories** | Agile format with Given-When-Then (Gherkin-style) acceptance criteria |
| **Requirement Notation** | IEEE 830 (SHALL / SHOULD / MAY) |
| **Version Control** | Git + GitHub |
| **Design & Presentation** | Canva |

---

## 📁 Repository Structure

```
clinic-booking-system-ba/
│
├── README.md                          ← You are here
├── .gitignore
│
├── documents/
│   ├── BRD.md                         ← Business Requirements Document
│   └── User_Stories.md                ← User Stories + MoSCoW Matrix
│
└── assets/
    ├── As-Is_Process.png              ← Current manual booking flow (BPMN)
    └── To-Be_Process.png             ← Redesigned digital booking flow (BPMN)
```

---

## 👤 About Me

**Nilesh** — Freelance Business Analyst

I help small businesses and startups translate operational problems into clear, developer-ready specifications. My deliverables include BRDs, process maps, user stories, UAT plans, and ROI models.

**Looking for a BA for your next project?** Let's connect:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github)](https://github.com/iamnileshdutt)

---

<p align="center"><em>This is a portfolio case study. Client names and financial figures are representative. The methodology, document structure, and analytical rigour are fully authentic.</em></p>
