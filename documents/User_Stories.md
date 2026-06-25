# 🎯 User Stories & MoSCoW Prioritisation Matrix

<table>
<tr><td><strong>Document ID</strong></td><td>US-CLINIC-2026-001</td></tr>
<tr><td><strong>Project</strong></td><td>Clinic Appointment Booking System</td></tr>
<tr><td><strong>Version</strong></td><td>1.0 — Final</td></tr>
<tr><td><strong>Date</strong></td><td>June 2026</td></tr>
<tr><td><strong>Author</strong></td><td>Nilesh — Lead Business Analyst</td></tr>
<tr><td><strong>Story Format</strong></td><td>Agile (Connextra) with Gherkin-style Acceptance Criteria</td></tr>
<tr><td><strong>Estimation Method</strong></td><td>Fibonacci Story Points (1, 2, 3, 5, 8, 13)</td></tr>
</table>

---

## 👥 Persona Definitions

| Persona | Name | Description | Key Goal |
| :--- | :--- | :--- | :--- |
| 🧑‍⚕️ **Patient** | Aman Verma | A 32-year-old IT professional who wants to book clinic visits around his work schedule without calling. | Book appointments quickly, 24/7, from his phone. |
| 👩‍💼 **Receptionist** | Pooja Gupta | The clinic's sole front-desk manager who handles 50+ calls/day and maintains the paper register. | Reduce phone calls; manage all bookings from one digital screen. |
| 👨‍⚕️ **Head Doctor** | Dr. A. K. Sharma | Clinic owner with 20+ years of practice; wants visibility into daily schedules and clinic performance. | See who's coming today; track no-show trends; optimise slot utilisation. |
| 👩‍⚕️ **Associate Doctor** | Dr. Meera Kapoor | Junior doctor handling afternoon OPD; needs to view her own schedule independently. | View her patient list; update availability when on leave. |

---

## 📝 User Stories & Acceptance Criteria

### Epic 1: Patient Self-Service Booking

---

#### US-01 · View Available Slots · `3 pts` · Must Have
**As** Aman (Patient),  
**I want to** see a list of available appointment slots for each doctor on a calendar,  
**so that** I can choose a convenient time without calling the clinic.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I open the booking portal on my mobile browser | The page loads | I see a list of doctors with their next 7 days of available slots, each showing date, day, and time |
| AC-2 | A slot has been booked by another patient | I view the calendar | That slot appears greyed out and is not selectable |
| AC-3 | A doctor has marked a day as "Leave" | I view that doctor's calendar | That entire day shows "Unavailable" with no bookable slots |

---

#### US-02 · Book an Appointment · `5 pts` · Must Have
**As** Aman (Patient),  
**I want to** select a doctor, pick a time slot, and enter my details to book an appointment,  
**so that** I can secure my consultation without staff involvement.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I am on the booking page and select Dr. Sharma, "10:30 AM, June 28" | I fill in my name ("Aman Verma"), phone ("9876543210"), age ("32"), and select "General Checkup" as reason, and click "Book Now" | The system sends a 4-digit OTP to 9876543210 and displays the OTP entry screen |
| AC-2 | Another patient is in the process of booking the same "10:30 AM" slot | I attempt to select "10:30 AM" | The system displays "This slot is temporarily held by another patient. Please select a different time." |
| AC-3 | I do not complete OTP verification within 10 minutes | The timer expires | The slot is released back to the available pool and I see "Session expired. Please try again." |

---

#### US-03 · Verify Identity via OTP · `3 pts` · Must Have
**As** Aman (Patient),  
**I want to** verify my phone number by entering an OTP sent via SMS,  
**so that** the clinic knows my contact is genuine and spam bookings are prevented.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I have received a 4-digit OTP on my phone | I enter the correct OTP and click "Verify" | The system confirms my booking, displays a success screen with Booking ID (e.g., "BK-20260628-047"), and sends a confirmation SMS + Email |
| AC-2 | I enter an incorrect OTP | I click "Verify" | The system shows "Incorrect OTP. You have 2 attempts remaining." |
| AC-3 | I exhaust all 3 OTP attempts | I fail the third attempt | The system cancels the booking session, releases the slot, and displays "Verification failed. Please try again." |
| AC-4 | I did not receive the OTP | I click "Resend OTP" (available after 30 seconds) | A new OTP is generated and sent; the previous OTP is invalidated |

---

#### US-04 · Receive Booking Confirmation · `2 pts` · Must Have
**As** Aman (Patient),  
**I want to** receive an SMS and email confirmation immediately after booking,  
**so that** I have a record of my appointment details.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | My booking is successfully confirmed | Within 30 seconds | I receive an SMS containing: Booking ID, Doctor Name, Date, Time, and Clinic Address |
| AC-2 | I provided an email address during booking | Within 2 minutes | I receive an email with the same details plus a calendar invite (.ics attachment) |

---

#### US-05 · Receive 24-Hour Reminder · `2 pts` · Should Have
**As** Aman (Patient),  
**I want to** receive a reminder SMS 24 hours before my appointment,  
**so that** I don't forget and can cancel in advance if needed.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | My appointment is scheduled for June 29 at 10:30 AM | At June 28, 10:30 AM | I receive an SMS: "Reminder: Your appointment with Dr. Sharma is tomorrow at 10:30 AM. Reply CANCEL to cancel." |
| AC-2 | The SMS contains a cancellation link | I click the link more than 4 hours before the appointment | The system cancels my booking, releases the slot, and sends a cancellation confirmation |
| AC-3 | I click the cancellation link less than 4 hours before the appointment | I am shown a message | "Cancellation is not allowed within 4 hours of the appointment. Please call the clinic." |

---

#### US-06 · Cancel My Appointment · `3 pts` · Should Have
**As** Aman (Patient),  
**I want to** cancel my appointment via a link in my confirmation/reminder SMS,  
**so that** the slot is freed for another patient and I don't incur a no-show.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I click the cancellation link (>4 hrs before appointment) and confirm "Yes, cancel" | The system processes the request | Booking status changes to "Cancelled by Patient"; slot is released; I receive a cancellation confirmation SMS |
| AC-2 | The slot I cancelled was the only remaining slot for that hour | Another patient views the calendar | The slot now appears as available and bookable |

---

#### US-07 · View My Booking History · `2 pts` · Should Have
**As** Aman (Patient),  
**I want to** look up my past and upcoming appointments by entering my phone number,  
**so that** I can check my appointment details without calling the clinic.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I enter my registered phone number and verify via OTP | The system authenticates me | I see a list of my bookings: upcoming (highlighted) and past (greyed out), showing Date, Time, Doctor, and Status |

---

### Epic 2: Receptionist Dashboard

---

#### US-08 · View Daily Calendar · `5 pts` · Must Have
**As** Pooja (Receptionist),  
**I want to** see today's full appointment schedule for all doctors on a single screen,  
**so that** I can manage walk-ins, check-ins, and call-ins efficiently.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I log in to the admin dashboard | The home screen loads | I see a daily calendar grid with columns for each doctor and rows for each 15-minute slot, colour-coded: 🟢 Confirmed, 🟡 Checked-In, 🔵 Completed, 🔴 Cancelled, ⚫ No-Show |
| AC-2 | I switch to weekly view | I click the "Week" tab | I see a 7-day overview with slot counts per day per doctor |

---

#### US-09 · Book for Walk-In Patient · `3 pts` · Must Have
**As** Pooja (Receptionist),  
**I want to** quickly book an appointment for a walk-in patient from my dashboard,  
**so that** walk-ins are captured in the same system (not on paper).

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I click on an available slot in the calendar grid | A quick-booking form opens | I enter the patient's name and phone number (OTP step is skipped for admin bookings) |
| AC-2 | I submit the form | The booking is saved | The slot turns 🟢 Confirmed, labelled "Walk-In", and an optional SMS is sent to the patient |

---

#### US-10 · Reschedule via Drag-and-Drop · `5 pts` · Should Have
**As** Pooja (Receptionist),  
**I want to** reschedule a patient's appointment by dragging it to a different slot,  
**so that** I can handle changes instantly without re-entering details.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I drag Aman's booking from 11:00 AM to 12:30 PM | The target slot is available | The system moves the booking, saves the change, and sends an automated reschedule SMS to Aman with the new time |
| AC-2 | I drag a booking to an already-occupied slot | The target slot is taken | The system shows "Slot occupied. Please choose another time." and reverts the drag |

---

#### US-11 · Cancel a Booking · `2 pts` · Must Have
**As** Pooja (Receptionist),  
**I want to** cancel a patient's appointment with a reason,  
**so that** the slot is freed and the patient is notified.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I click on a booked slot and select "Cancel" | A modal appears asking for cancellation reason (dropdown: Patient Request / Doctor Unavailable / No-Show) | I select a reason and confirm; the slot is released; patient receives a cancellation SMS |

---

#### US-12 · Search for a Patient · `2 pts` · Must Have
**As** Pooja (Receptionist),  
**I want to** search for a patient by name or phone number,  
**so that** I can quickly find their booking when they call or arrive.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I type "Aman" in the search bar | Results appear in real-time | I see all bookings associated with patients named "Aman", showing their phone, upcoming appointment, and status |
| AC-2 | I type "9876543210" | Results appear | I see all bookings for that phone number, most recent first |

---

### Epic 3: Doctor View

---

#### US-13 · View My Patient List for Today · `3 pts` · Should Have
**As** Dr. Sharma (Head Doctor),  
**I want to** view my patient list for today on my tablet,  
**so that** I know who's coming, what their concern is, and how my day is structured.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I log in with my doctor credentials | The dashboard loads | I see a chronological list of my patients for today: Time, Patient Name, Age, Reason for Visit, Status (Waiting / In-Progress / Completed) |
| AC-2 | A new booking is made for today | I refresh or the page auto-updates | The new patient appears in the list at the correct time position |

---

#### US-14 · Update Patient Status · `2 pts` · Should Have
**As** Dr. Sharma (Head Doctor),  
**I want to** tap a button to mark a patient as "In-Progress" or "Completed",  
**so that** the receptionist can see real-time consultation progress.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I tap "Start" next to patient Aman's name | The status updates | Aman's status changes to "In-Progress" (🟡) on both my view and the receptionist's dashboard |
| AC-2 | I tap "Done" after the consultation | The status updates | Aman's status changes to "Completed" (🔵) |

---

### Epic 4: Reporting & Analytics

---

#### US-15 · View Weekly Performance Dashboard · `3 pts` · Should Have
**As** Dr. Sharma (Head Doctor / Clinic Owner),  
**I want to** see a weekly dashboard showing no-show rates, peak hours, and booking trends,  
**so that** I can identify operational patterns and make data-driven staffing decisions.

**Acceptance Criteria:**
| # | Given | When | Then |
| :--- | :--- | :--- | :--- |
| AC-1 | I navigate to the "Reports" section | The dashboard loads | I see: (a) Total bookings this week, (b) No-show count and % rate, (c) Bar chart of bookings by hour-of-day, (d) Breakdown by doctor |
| AC-2 | I click "Export to CSV" | A file downloads | The CSV contains all appointment records for the selected date range with columns: Date, Time, Patient, Doctor, Status |

---

## 📊 MoSCoW Prioritisation Matrix

| Feature / Requirement | Story IDs | Priority | Story Points | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| Real-time slot viewing & self-service booking | US-01, US-02 | **Must Have** | 8 | Core business value — directly eliminates the paper diary bottleneck and enables 24/7 access. |
| Mobile OTP verification | US-03 | **Must Have** | 3 | Prevents spam/fake bookings; verifies patient identity for notifications. |
| Booking confirmation (SMS + Email) | US-04 | **Must Have** | 2 | Provides proof of booking; critical for patient trust and no-show reduction. |
| Receptionist daily calendar dashboard | US-08 | **Must Have** | 5 | Primary internal interface — receptionist must have a single digital view replacing the paper diary. |
| Admin walk-in booking (OTP bypass) | US-09 | **Must Have** | 3 | Walk-in patients are ~40% of volume; they must be tracked in the same system. |
| Admin cancel booking with reason | US-11 | **Must Have** | 2 | Operational necessity — bookings must be cancellable by staff. |
| Patient search by name/phone | US-12 | **Must Have** | 2 | Core receptionist workflow when patients call to check appointments. |
| 24-hour SMS reminders | US-05 | **Should Have** | 2 | Key driver of the 40% no-show reduction target. |
| Patient cancellation via SMS link | US-06 | **Should Have** | 3 | Reduces no-shows by enabling self-service cancellation; frees slots for others. |
| Drag-and-drop rescheduling | US-10 | **Should Have** | 5 | Significantly speeds up receptionist workflow vs. cancel-and-rebook approach. |
| Doctor daily patient list | US-13 | **Should Have** | 3 | Gives doctors advance visibility; improves clinic flow. |
| Doctor status update (In-Progress / Done) | US-14 | **Should Have** | 2 | Real-time progress tracking between doctor and receptionist. |
| Patient booking history lookup | US-07 | **Should Have** | 2 | Reduces calls to clinic for appointment queries. |
| Weekly performance dashboard + CSV export | US-15 | **Should Have** | 3 | Enables data-driven decisions for the clinic owner. |
| Patient medical note upload | (REQ-007) | **Could Have** | 3 | Nice-to-have; useful for follow-up visits but not essential for booking. |
| Video consultation link | — | **Won't Have** | — | Out of scope for Phase 1; clinic focuses on in-person visits. |
| Insurance billing integration | — | **Won't Have** | — | Regulatory complexity; deferred to future phase. |
| Online payment gateway (UPI/Cards) | — | **Won't Have** | — | Patients pay at the clinic; adds unnecessary compliance in Phase 1. |

### Phase 1 Summary

| Priority | Story Count | Total Story Points |
| :--- | :--- | :--- |
| **Must Have** | 7 stories | **25 pts** |
| **Should Have** | 8 stories | **20 pts** |
| **Could Have** | 1 story | 3 pts |
| **Won't Have** | 3 items | — |
| **Total Phase 1 Backlog** | **15 stories** | **48 pts** |

> **Velocity Estimate:** Assuming a 2-week sprint with a team velocity of ~25 points/sprint, Phase 1 "Must Have + Should Have" scope (45 pts) can be delivered in **2 sprints (4 weeks)**, leaving 1 sprint buffer for UAT and go-live within the 60-day project constraint.

---

<p align="center"><em>— End of Document —</em></p>
