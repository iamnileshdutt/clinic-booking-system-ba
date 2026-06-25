# 📖 Business Requirements Document (BRD)

<table>
<tr><td><strong>Document ID</strong></td><td>BRD-CLINIC-2026-001</td></tr>
<tr><td><strong>Project Name</strong></td><td>Clinic Appointment Booking System</td></tr>
<tr><td><strong>Version</strong></td><td>1.2 — Final (Approved)</td></tr>
<tr><td><strong>Date</strong></td><td>June 2026</td></tr>
<tr><td><strong>Classification</strong></td><td>Client Confidential</td></tr>
<tr><td><strong>Prepared by</strong></td><td>Nilesh — Lead Business Analyst</td></tr>
<tr><td><strong>Reviewed by</strong></td><td>Dr. A. K. Sharma — Head Doctor / Project Sponsor</td></tr>
<tr><td><strong>Client</strong></td><td>Private Multi-Speciality Clinic, Chandigarh</td></tr>
</table>

---

## Document Control & Revision History

| Version | Date | Author | Change Description | Reviewed By |
| :--- | :--- | :--- | :--- | :--- |
| 0.1 | 02-Jun-2026 | Nilesh | Initial draft — Executive Summary and Stakeholder Profiles | — |
| 0.5 | 05-Jun-2026 | Nilesh | Added Functional Requirements (REQ-001 to REQ-015), Non-Functional Requirements, and Scope sections | — |
| 1.0 | 08-Jun-2026 | Nilesh | Added Assumptions, Constraints, Data Flow, Dependency Map. Internal review draft complete. | Dr. Sharma |
| 1.1 | 10-Jun-2026 | Nilesh | Incorporated Dr. Sharma's feedback: added REQ-016 to REQ-020 (Reporting module), revised NFR-003 response time target from 3s to 2s. | Ms. Pooja Gupta |
| **1.2** | **12-Jun-2026** | **Nilesh** | **Final version. All stakeholder comments resolved. Sign-off obtained.** | **All Stakeholders** |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Stakeholder Analysis](#2-stakeholder-analysis)
3. [Scope of the System](#3-scope-of-the-system)
4. [Functional Requirements](#4-functional-requirements)
5. [Non-Functional Requirements](#5-non-functional-requirements)
6. [Data Flow Overview](#6-data-flow-overview)
7. [Dependency Map](#7-dependency-map)
8. [Assumptions & Constraints](#8-assumptions--constraints)
9. [Risks & Mitigation](#9-risks--mitigation)
10. [Requirements Traceability Matrix](#10-requirements-traceability-matrix)
11. [Glossary of Terms](#11-glossary-of-terms)
12. [Sign-off & Approvals](#12-sign-off--approvals)

---

## 1. Executive Summary

### 1.1 Background
The client is a well-established private multi-speciality clinic in Chandigarh, India, serving approximately **80–100 patients per day** across 4 practising doctors. All appointment scheduling is currently managed via a **paper-based diary register** maintained by a single receptionist at the front desk.

### 1.2 Business Problem Statement
The paper-based scheduling method has introduced significant operational and financial bottlenecks that are worsening with increasing patient volume:

| Problem Area | Current State | Measured Impact |
| :--- | :--- | :--- |
| **Appointment Leakage** | Busy phone lines and human error | ~12 missed or double-booked appointments/week |
| **Financial Loss** | Average consultation fee: ₹1,500 | **₹18,000/month** (₹2,16,000/year) in lost revenue |
| **Staff Overload** | Receptionist handles all calls manually | ~4 hours/day on phone-based scheduling |
| **Patient Dissatisfaction** | No 24/7 booking; patients must call during hours | Rising complaints; patients switching to competitors |
| **No Visibility** | Doctor has no advance view of schedule | Cannot plan day effectively; frequent idle gaps |

### 1.3 Project Vision
Implement a **responsive, web-based self-service patient booking portal** with an integrated receptionist dashboard and automated notification engine that eliminates manual scheduling bottlenecks.

### 1.4 Business Objectives & Success Criteria

| Objective ID | Business Objective | Success Metric | Target | Measurement Period |
| :--- | :--- | :--- | :--- | :--- |
| OBJ-01 | Reduce patient no-shows | No-show rate (%) | ≤ 8% (from current ~15%) | First 90 days post-launch |
| OBJ-02 | Optimise receptionist time | Hours/day on phone scheduling | ≤ 2 hours (from ~4 hours) | First 60 days post-launch |
| OBJ-03 | Eliminate double-bookings | Double-booking incidents/week | 0 | Immediate upon go-live |
| OBJ-04 | Enable 24/7 booking access | Online bookings as % of total | ≥ 60% | First 90 days post-launch |
| OBJ-05 | Recover revenue leakage | Monthly revenue from recovered slots | ≥ ₹12,000/month | First 90 days post-launch |

---

## 2. Stakeholder Analysis

### 2.1 Stakeholder Register

| ID | Stakeholder | Role / Title | Interest in Project | Influence | Engagement Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| STK-01 | Dr. A. K. Sharma | Head Doctor / Project Sponsor | View daily schedules at a glance; reduce empty slots; maximise revenue per day | **High** | **Manage Closely** — Final decision-maker on scope and budget |
| STK-02 | Ms. Pooja Gupta | Front Desk Receptionist | Reduce phone burden; manage walk-ins and online bookings from one interface; avoid errors | **Medium** | **Keep Satisfied** — Primary daily user; her adoption determines success |
| STK-03 | Patients (represented) | End Users | Quick, 24/7 booking access; instant confirmations; reminders before appointments | **Low** | **Keep Informed** — Represented via patient feedback forms |
| STK-04 | IT Vendor (External) | Development Partner | Clear specifications to estimate accurately; defined acceptance criteria; minimal scope creep | **High** | **Manage Closely** — Builds the system from this BRD |
| STK-05 | Dr. Meera Kapoor | Associate Doctor | View her own patient schedule; indicate availability/leave | **Low** | **Monitor** — Secondary user; follows Head Doctor's lead |

### 2.2 Stakeholder Communication Plan

| Stakeholder | Communication Method | Frequency | Key Information Shared |
| :--- | :--- | :--- | :--- |
| Dr. Sharma (Sponsor) | In-person meeting + email summary | Weekly during project | Progress updates, scope decisions, budget tracking |
| Ms. Pooja (Receptionist) | Hands-on demo + training session | At UAT phase + Go-live | System walkthrough, standard operating procedures |
| IT Vendor | Shared BRD document + Slack channel | As-needed during development | Clarifications on requirements, change requests |
| Patients | In-clinic poster + SMS campaign | At Go-live | New online booking URL, instructions |

---

## 3. Scope of the System

### 3.1 In-Scope (Phase 1 — MVP)

| Module | Features Included |
| :--- | :--- |
| **Patient Booking Portal** | View real-time doctor availability; select slot; enter details (name, phone, age, symptom); OTP verification; booking confirmation |
| **Receptionist Dashboard** | Daily/weekly/monthly calendar views; manual booking for walk-ins; reschedule (drag-and-drop); cancel bookings; view patient contact info |
| **Notification Engine** | SMS + Email booking confirmations; 24-hour pre-appointment reminders; cancellation link in reminders; reschedule notifications |
| **Doctor View** | Read-only daily patient list (name, age, symptom, status); filtered by doctor |
| **Analytics & Reporting** | Weekly no-show reports; peak-hour analysis; monthly booking volume; CSV export |

### 3.2 Out-of-Scope (Future Phases)

| Feature | Rationale for Exclusion | Planned Phase |
| :--- | :--- | :--- |
| Insurance billing integration | Complex regulatory requirements; not needed for core booking | Phase 2 |
| Online consultation fee payment (UPI/Cards) | Adds payment gateway compliance burden; patients currently pay at clinic | Phase 2 |
| Electronic Health Records (EHR) integration | Requires separate vendor system; out of current budget | Phase 3 |
| Video consultation / telehealth | Secondary need; physical visits are primary | Phase 3 |
| Multi-branch support | Client currently operates single location | Future |

### 3.3 Boundary Diagram

```
┌────────────────────────────────────────────────────────────────────────┐
│                        SYSTEM BOUNDARY                                │
│                                                                        │
│  ┌─────────────────┐   ┌──────────────────┐   ┌───────────────────┐  │
│  │  Patient Portal  │   │  Admin Dashboard  │   │ Notification Svc  │  │
│  │  (Web - Mobile   │   │  (Receptionist +  │   │ (SMS Gateway +    │  │
│  │   Responsive)    │   │   Doctor View)    │   │  Email SMTP)      │  │
│  └────────┬─────────┘   └────────┬──────────┘   └────────┬──────────┘  │
│           │                      │                        │            │
│           └──────────┬───────────┘                        │            │
│                      │                                    │            │
│              ┌───────▼────────┐              ┌────────────▼─────────┐  │
│              │   Application  │              │   Notification       │  │
│              │   Database     │──────────────│   Queue / Scheduler  │  │
│              │   (PostgreSQL) │              │                      │  │
│              └────────────────┘              └──────────────────────┘  │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
                          │                              │
                 ┌────────▼────────┐            ┌────────▼────────┐
                 │  EXTERNAL:      │            │  EXTERNAL:      │
                 │  OTP Provider   │            │  SMS Gateway    │
                 │  (e.g., MSG91)  │            │  (e.g., Twilio) │
                 └─────────────────┘            └─────────────────┘
```

---

## 4. Functional Requirements

> **Notation:** Requirements use IEEE 830 standard.  
> **SHALL** = Mandatory (Must Have) · **SHOULD** = Highly Recommended (Should Have) · **MAY** = Optional (Could Have)

### 4.1 Patient Booking Portal

| Req ID | Requirement Statement | Priority |
| :--- | :--- | :--- |
| REQ-001 | The system **SHALL** allow patients to view available appointment slots for each doctor in real-time without requiring login or registration. | Must Have |
| REQ-002 | The system **SHALL** require patients to provide Full Name, Mobile Number (10 digits), Age, and select a Reason for Visit (from a pre-defined dropdown) to initiate a booking. | Must Have |
| REQ-003 | The system **SHALL** send a 4-digit OTP to the patient's mobile number via SMS and require successful verification before confirming the booking. | Must Have |
| REQ-004 | The system **SHALL** lock the selected time slot for a maximum of 10 minutes during the patient's booking session to prevent concurrent double-bookings. | Must Have |
| REQ-005 | The system **SHALL** display a booking confirmation screen showing a unique Booking ID, doctor name, date, time, and clinic address upon successful OTP verification. | Must Have |
| REQ-006 | The system **SHOULD** allow patients to view their upcoming and past appointments by entering their registered mobile number and verifying via OTP. | Should Have |
| REQ-007 | The system **MAY** allow patients to upload a brief medical note or previous prescription image (max 2MB, JPEG/PNG) during the booking process. | Could Have |

### 4.2 Receptionist & Admin Dashboard

| Req ID | Requirement Statement | Priority |
| :--- | :--- | :--- |
| REQ-008 | The system **SHALL** provide the receptionist with a daily calendar grid view showing all doctors' schedules side-by-side, colour-coded by booking status (Confirmed / Checked-In / Completed / Cancelled / No-Show). | Must Have |
| REQ-009 | The system **SHALL** enable the receptionist to manually book an appointment for walk-in or phone-in patients, bypassing OTP verification, and marking it as "Admin Booking". | Must Have |
| REQ-010 | The system **SHALL** enable the receptionist to reschedule an existing appointment to a different slot via drag-and-drop on the calendar grid, automatically notifying the patient via SMS. | Should Have |
| REQ-011 | The system **SHALL** enable the receptionist to cancel an existing appointment with a mandatory cancellation reason (dropdown: Patient Request / Doctor Unavailable / No-Show), automatically notifying the patient. | Must Have |
| REQ-012 | The system **SHALL** display a real-time alert banner when a doctor updates their availability (e.g., marks a half-day or emergency leave), highlighting affected bookings. | Should Have |
| REQ-013 | The system **SHALL** allow the receptionist to search for a patient by name or mobile number and view their booking history. | Must Have |

### 4.3 Doctor View

| Req ID | Requirement Statement | Priority |
| :--- | :--- | :--- |
| REQ-014 | The system **SHALL** provide each doctor with a read-only chronological list of their patients for the current day, displaying: Patient Name, Age, Reason for Visit, Booking Type (Online/Walk-in), and Status (Waiting / In-Progress / Completed). | Should Have |
| REQ-015 | The system **SHOULD** allow doctors to mark a patient's status as "In-Progress" or "Completed" from their view to update the receptionist dashboard in real-time. | Should Have |

### 4.4 Notification Engine

| Req ID | Requirement Statement | Priority |
| :--- | :--- | :--- |
| REQ-016 | The system **SHALL** send an automated booking confirmation via SMS and Email immediately upon successful appointment creation, containing: Booking ID, Doctor Name, Date, Time, Clinic Address. | Must Have |
| REQ-017 | The system **SHALL** send a reminder SMS to the patient exactly 24 hours before the scheduled appointment time. | Must Have |
| REQ-018 | The system **SHALL** include a unique one-click cancellation link in the reminder SMS. Cancellation via this link **SHALL** only be permitted if the appointment is more than 4 hours away. | Should Have |
| REQ-019 | The system **SHALL** send an automated SMS to the patient when their appointment is rescheduled by the receptionist, including the new date and time. | Must Have |

### 4.5 Analytics & Reporting

| Req ID | Requirement Statement | Priority |
| :--- | :--- | :--- |
| REQ-020 | The system **SHOULD** provide a dashboard page showing: total bookings this week/month, no-show count and percentage, peak booking hours (bar chart), and bookings by doctor. | Should Have |
| REQ-021 | The system **SHOULD** allow export of appointment data to CSV format, filterable by date range, doctor, and booking status. | Should Have |
| REQ-022 | The system **MAY** send a weekly automated email summary to the Head Doctor containing no-show rates, utilisation rates per doctor, and booking trends. | Could Have |

---

## 5. Non-Functional Requirements

### 5.1 Security & Data Privacy

| NFR ID | Requirement | Standard / Benchmark |
| :--- | :--- | :--- |
| NFR-001 | All patient PII (name, phone, age) **SHALL** be encrypted in transit using HTTPS with TLS 1.2 or higher. | OWASP Top 10 |
| NFR-002 | All patient PII stored in the database **SHALL** be encrypted at rest using AES-256. | HIPAA alignment |
| NFR-003 | Admin dashboard access **SHALL** require username + password authentication with a minimum password complexity policy (8+ characters, 1 uppercase, 1 number). | ISO 27001 |
| NFR-004 | Failed login attempts **SHALL** be limited to 5 within a 15-minute window, after which the account is temporarily locked for 30 minutes. | OWASP recommendation |
| NFR-005 | The system **SHALL** maintain an audit log of all booking create/modify/cancel actions, recording: action type, user, timestamp, and IP address. | Compliance |

### 5.2 Performance & Reliability

| NFR ID | Requirement | Target |
| :--- | :--- | :--- |
| NFR-006 | The patient booking page **SHALL** load within 2.0 seconds on a standard 4G mobile connection (10 Mbps). | Google Core Web Vitals |
| NFR-007 | The system **SHALL** maintain 99.5% uptime during clinic operating hours (8 AM – 8 PM IST), excluding pre-announced maintenance windows. | SLA |
| NFR-008 | The system **SHALL** support at least 50 concurrent users without performance degradation (response time ≤ 3 seconds). | Load benchmark |

### 5.3 Usability & Accessibility

| NFR ID | Requirement | Target |
| :--- | :--- | :--- |
| NFR-009 | The patient booking flow **SHALL** be completable in ≤ 4 steps (Select Doctor → Select Slot → Enter Details → Verify OTP). | UX benchmark |
| NFR-010 | The portal **SHALL** be fully responsive across mobile (320px+), tablet (768px+), and desktop (1024px+) viewports. | Responsive design |
| NFR-011 | All text elements **SHALL** meet WCAG 2.1 Level AA contrast requirements (minimum 4.5:1 ratio). | Accessibility |

---

## 6. Data Flow Overview

```
                    ┌──────────┐
                    │  Patient  │
                    └─────┬────┘
                          │ 1. Selects doctor + slot + enters details
                          ▼
                    ┌──────────────┐
                    │ Booking Form │
                    │  Validation  │
                    └──────┬───────┘
                           │ 2. Sends OTP request
                           ▼
                    ┌──────────────┐       ┌──────────────────┐
                    │  OTP Service │──────▶│  SMS Gateway     │
                    │  (Generate)  │       │  (Send to phone) │
                    └──────┬───────┘       └──────────────────┘
                           │ 3. Patient enters OTP
                           ▼
                    ┌──────────────┐
                    │  OTP Match?  │
                    └──┬───────┬───┘
                  Yes  │       │  No
                       ▼       ▼
              ┌────────────┐  [Error: Retry / Cancel]
              │  CREATE     │
              │  Booking    │
              │  Record     │
              └──────┬──────┘
                     │ 4. Triggers confirmation
                     ▼
              ┌────────────────┐
              │  Notification  │───▶ SMS Confirmation
              │  Scheduler     │───▶ Email Confirmation
              │                │───▶ 24-hr Reminder (queued)
              └────────────────┘
```

---

## 7. Dependency Map

| Dependency | Type | Description | Risk if Unavailable |
| :--- | :--- | :--- | :--- |
| **SMS Gateway Provider** (e.g., MSG91, Twilio) | External Service | Required for OTP delivery and appointment reminders | Patients cannot verify bookings; no reminders sent |
| **Email SMTP Service** (e.g., SendGrid) | External Service | Required for email confirmations | Email notifications fail; SMS still works as backup |
| **Clinic Internet Connection** | Infrastructure | Required for receptionist dashboard access | Receptionist cannot manage bookings in real-time |
| **Domain & SSL Certificate** | Infrastructure | Required for HTTPS-secured patient portal | Portal inaccessible or insecure |
| **Hosting Provider** (e.g., AWS, DigitalOcean) | Infrastructure | Required for application and database hosting | Entire system offline |

---

## 8. Assumptions & Constraints

### 8.1 Assumptions

| # | Assumption | Impact if False |
| :--- | :--- | :--- |
| A1 | At least 60% of patients have smartphones with mobile internet access. | Online booking adoption will be lower; receptionist phone load remains high. |
| A2 | The clinic will maintain a stable broadband connection (minimum 10 Mbps) at the front desk. | Receptionist dashboard may be unusable during outages. |
| A3 | Doctors' schedules are configured at least 1 week in advance. | Real-time availability shown to patients may be inaccurate. |
| A4 | The clinic accepts a single standard consultation duration of 15 minutes per slot. | Slot configuration logic would need to support variable durations. |
| A5 | SMS delivery rates in India are ≥ 95% within 30 seconds for transactional messages. | OTP delivery delays could block patient bookings. |

### 8.2 Constraints

| # | Constraint | Boundary |
| :--- | :--- | :--- |
| C1 | **Budget** | Phase 1 development must not exceed **₹1,50,000** (all-inclusive). |
| C2 | **Timeline** | System must be deployed and UAT-complete within **60 calendar days** from project kickoff. |
| C3 | **Technology** | Must be a web-based solution (no native mobile app in Phase 1) to minimise cost. |
| C4 | **Staff Capacity** | Only 1 receptionist available for UAT testing and training; schedule around clinic hours. |

---

## 9. Risks & Mitigation

| Risk ID | Risk Description | Probability | Impact | Mitigation Strategy |
| :--- | :--- | :--- | :--- | :--- |
| R1 | Low patient adoption of online booking in initial weeks | Medium | High | Run an in-clinic awareness campaign (posters, SMS blast to existing patients); receptionist to guide patients through first booking. |
| R2 | SMS gateway downtime disrupts OTP delivery | Low | High | Integrate a secondary SMS provider as failover; implement email-based OTP as backup. |
| R3 | Receptionist resistance to new digital system | Medium | Medium | Involve receptionist early in requirements; provide hands-on training; ensure the dashboard reduces her workload, not adds to it. |
| R4 | Scope creep from additional feature requests during development | Medium | Medium | Enforce change control process; any new requirement post sign-off requires formal change request with impact assessment. |
| R5 | Internet outage at clinic impacts real-time dashboard | Low | Medium | Display a local cached view of today's appointments; sync when connection restores. |

---

## 10. Requirements Traceability Matrix

This matrix maps each business objective to the functional requirements that fulfil it, ensuring complete coverage:

| Business Objective | Objective ID | Supporting Requirements |
| :--- | :--- | :--- |
| Reduce patient no-shows | OBJ-01 | REQ-017 (24-hr reminder), REQ-018 (cancellation link), REQ-020 (no-show reporting) |
| Optimise receptionist time | OBJ-02 | REQ-001 (self-service portal), REQ-003 (OTP — no manual verification), REQ-009 (quick admin booking), REQ-010 (drag-drop reschedule) |
| Eliminate double-bookings | OBJ-03 | REQ-004 (slot locking), REQ-008 (colour-coded calendar) |
| Enable 24/7 booking access | OBJ-04 | REQ-001 (no-login required), REQ-005 (instant confirmation) |
| Recover revenue leakage | OBJ-05 | OBJ-01 + OBJ-03 combined effect |

---

## 11. Glossary of Terms

| Term | Definition |
| :--- | :--- |
| **BRD** | Business Requirements Document — captures the business need, stakeholders, and high-level requirements. |
| **FRD** | Functional Requirements Document — details what the system shall do (features and behaviours). |
| **BPMN** | Business Process Model and Notation — a standardised graphical notation for modelling business processes. |
| **MoSCoW** | A prioritisation framework: Must Have, Should Have, Could Have, Won't Have. |
| **OTP** | One-Time Password — a temporary verification code sent via SMS or email. |
| **PII** | Personally Identifiable Information — data that can identify an individual (name, phone, etc.). |
| **HIPAA** | Health Insurance Portability and Accountability Act — US healthcare data privacy standard (used as alignment benchmark). |
| **SLA** | Service Level Agreement — a commitment to service availability/performance standards. |
| **UAT** | User Acceptance Testing — the final testing phase performed by business users before go-live. |
| **IEEE 830** | IEEE standard for software requirements specification notation (SHALL/SHOULD/MAY). |

---

## 12. Sign-off & Approvals

By signing below, the stakeholder confirms that this BRD accurately reflects the agreed-upon business requirements for the Clinic Appointment Booking System (Phase 1).

| Role | Name | Signature | Date |
| :--- | :--- | :--- | :--- |
| **Project Sponsor / Head Doctor** | Dr. A. K. Sharma | _________________ | __________ |
| **Primary User / Receptionist** | Ms. Pooja Gupta | _________________ | __________ |
| **Lead Business Analyst** | Nilesh | _________________ | __________ |

---

<p align="center"><em>— End of Document —</em></p>
