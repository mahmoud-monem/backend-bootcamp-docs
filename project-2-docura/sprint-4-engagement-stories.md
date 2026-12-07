# Sprint 4 — Notifications & Medical Assistants

**Project:** DOCURA — Doctor Appointment Booking Platform
**Sprint Goal:** Give patients a unified Notifications inbox, a free anonymous Ask a Doctor Q&A channel with a 24-hour response promise, and a safe, accurate, cost-bounded Ask AI assistant that turns symptoms into real doctor searches.
**Design:** [Figma — Healthy App](https://www.figma.com/design/KyofGEsVa9H2FrxIjQnGKV/Healthy-App?node-id=1171-4322)
**Technical & Architectural Reference:** [`requirements.md`](./requirements.md)
**Jira Import File:** [`sprint-4-engagement-stories.csv`](./sprint-4-engagement-stories.csv)

---

## Sprint Overview

**5 stories · 26 points**

| ID | Story | Priority | Points |
|---|---|---|---|
| ENG-1 | Notifications Inbox — Confirmations, Reminders & Read Tracking | Highest | 5 |
| ENG-2 | Ask a Doctor — Free, Anonymous Medical Q&A | High | 5 |
| ENG-3 | Ask AI — Instant Health Guidance & Booking Hand-Off | Highest | 8 |
| ENG-4 | Ask AI — Medical Safety, Grounded Facts & Emergency Handling | Highest | 5 |
| ENG-5 | Ask AI — Daily Usage Limits & Conversation Privacy | High | 3 |

---

## ENG-0 — Epic: Notifications & Medical Assistants

Complete the patient engagement experience: an organized notifications inbox capturing confirmations, reminders, favorites, prescriptions, and Q&A replies; a free anonymous Ask a Doctor channel with a 24-hour response promise; and an Ask AI assistant that helps patients understand which specialty they need safely, accurately, and privately.

### Epic Acceptance Criteria
- Signed-in patients can view all their notifications grouped into `Newest` and `Old`, see unread status on Home, and mark groups as read.
- Signed-in patients can submit anonymous medical questions by specialty with clear length limits, mandatory medical disclaimers, 24-hour SLA escalation, and immediate emergency guidance.
- Ask AI responds promptly in English or Arabic, grounds every doctor/fee/time fact in real DOCURA data, hands off to filtered doctor search, and never alters appointments on its own.
- Ask AI never diagnoses, prescribes, or recommends dosages, attaches the medical disclaimer to every answer, enforces emergency overrides, and protects every user's privacy.
- Ask AI enforces daily message limits (50/day signed-in, 10/day guest), respects monthly capacity caps, retains conversations for up to 12 months, and lets patients delete conversations anytime.

---

## ENG-1 — Notifications Inbox — Confirmations, Reminders & Read Tracking

**Priority:** Highest · **Points:** 5 · **Labels:** `notifications,engagement,sprint-4`

### User Story
As a signed-in patient
I want one inbox showing my booking confirmations, reminders, favorites, and updates
So that I never miss important information about my appointments

### Business Context & User Flow
From **Home**, tapping the **notification bell** icon opens **Notifications**:
- **Newest** section with **Mark all as Read**
- **Old** section with **Mark all as Read**
- Examples shown in the design:
  - **Booking Confirmed:** `"Your appointment with Dr. Ahmed Mohamed at CityCare Clinic on 15 October 2025 - 3:00 PM has been confirmed"`
  - **Appo Reminder:** `"Reminder: You have an appointment with Dr. Ali Nasser tomorrow at 5.00 PM"`
  - **Booking Confirmed / Favorite:** `"Dr.Omar Ahmed has been added to favorite"`
- Also surfaces updates for cancellations, reschedules, ready prescriptions, and answered Ask a Doctor questions.

### Business Rules
- **Signed-in patients only:** Guests do not have a notifications inbox and are guided to sign in.
- **Newest & Old grouping:** Notifications appear newest first, separated consistently into `Newest` and `Old` groups.
- **Unread indicator & Mark all as Read:** The Home bell reflects whether unread notifications exist. Tapping **Mark all as Read** on `Newest` or `Old` marks only that group's items as read and is safe to tap repeatedly.
- **Always in-app:** Notifications appear in the inbox even if the patient has turned off push notifications on their phone.
- **No duplicate alerts:** Each booking, reminder, favorite, prescription, or Q&A update produces at most one notification entry.
- **Cancelled appointments stay silent:** Appointments that were cancelled or rescheduled never send reminders for the cancelled/old time.
- **Strict privacy:** Patients see only their own notifications.

### Acceptance Criteria
- **Given** a signed-in patient books an appointment, favorites a doctor, receives a reminder, or gets a prescription/Q&A answer, **When** they open Notifications, **Then** each appears clearly in `Newest` with the expected wording.
- **Given** unread notifications exist, **When** the patient opens Home, **Then** the bell reflects unread notifications; **When** they tap "Mark all as Read" on `Newest`, **Then** `Newest` items become read while `Old` items keep their existing read status.
- **Given** a patient disabled device push notifications, **When** a booking is confirmed, **Then** the notification still appears inside the in-app Notifications inbox.
- **Given** an appointment was cancelled before its reminder was due, **When** that reminder time arrives, **Then** no reminder notification is sent.
- **Given** user A has notifications, **When** user B opens Notifications, **Then** none of user A's notifications appear.

---

## ENG-2 — Ask a Doctor — Free, Anonymous Medical Q&A

**Priority:** High · **Points:** 5 · **Labels:** `assistant,ask-a-doctor,sprint-4`

### User Story
As a patient with a medical question
I want to ask a real doctor anonymously for free and receive a reply within 24 hours
So that I can understand whether I need an appointment without sharing my identity

### Business Context & User Flow
From **Home**, the patient sees the banner `"Have a medical question? Ask a doctor anonymously for free and get a response within 24 hours"` and taps **Ask now** to open **Ask a doctor**:
- Header note: `"Your question (your identity will be anonymous)"`
- **Choose a speciality** dropdown
- **What's your concern?** text input with character counter (`0/50`)
- **Explain more about your medical symptoms ...** text area with character counter (`0/250`)
- **Select your gender:** `Male` / `Female`
- **How old are you?** age input
- **Always-visible disclaimer:** `"The answers are not intended for diagnoses, treatment or prescription. For these, Please consult a doctor"`
- **Submit** button.

When a doctor answers (within 24 hours), the patient is notified and can read the answer with the disclaimer attached.

### Business Rules
- **Signed-in only & anonymous:** Requires a signed-in account so the reply can be delivered back to the patient, while the patient's name and personal identity are never revealed to the answering doctor. Guests are prompted to sign in.
- **Required fields & character limits:** Specialty, Concern (max **50 characters**), Symptoms (max **250 characters**), Gender (`Male` or `Female`), and a plausible human Age are all required. Longer text is rejected with field-level feedback.
- **Mandatory disclaimer:** The medical disclaimer appears on the submission screen and travels with every doctor reply.
- **24-hour response promise:** Questions still unanswered at **20 hours** are escalated internally; if still unanswered at **24 hours**, the patient is notified and offered a direct shortcut to book a doctor in that specialty.
- **Immediate emergency interception:** If a submitted question describes emergency symptoms (such as severe chest pain, difficulty breathing, stroke signs, severe bleeding, or suicidal thoughts), it immediately receives urgent-care instructions instead of waiting in the 24-hour queue.
- **Private & deletable:** Medical questions and answers are private health records visible only to the patient who asked them, and the patient can delete them at any time.

### Acceptance Criteria
- **Given** a signed-in patient selects a specialty, enters a valid concern (≤50 chars), symptoms (≤250 chars), gender, and age, **When** they submit, **Then** the question is saved as pending, their identity remains anonymous to the doctor, and the patient can track its status.
- **Given** a concern over 50 characters, symptoms over 250 characters, a missing specialty, missing gender, or an invalid age, **When** submitted, **Then** submission is rejected with clear field-level validation errors.
- **Given** a guest taps "Ask now" and tries to submit a question, **When** attempted, **Then** they are guided to sign in or sign up.
- **Given** a doctor answers the question, **When** the patient reads the answer, **Then** they receive a notification and the answer includes the mandatory medical disclaimer.
- **Given** a question remains unanswered after 24 hours, **When** the 24-hour window passes, **Then** the patient is notified and offered a shortcut to book a doctor.
- **Given** a submitted question describes emergency symptoms, **When** submitted, **Then** immediate urgent-care guidance is shown rather than queuing for 24 hours.
- **Given** a patient deletes their question, **When** they view their questions again, **Then** the question and its answer are permanently removed; another user can never view them.

---

## ENG-3 — Ask AI — Instant Health Guidance & Booking Hand-Off

**Priority:** Highest · **Points:** 8 · **Labels:** `assistant,ask-ai,discovery,sprint-4`

### User Story
As a patient unsure which type of doctor I need
I want to describe my symptoms in plain language and get immediate guidance
So that I can go straight from a symptom to searching and booking the right specialist

### Business Context & User Flow
From **Home** (Ask AI entry point), a patient or guest starts a multi-turn conversation—for example: *"I've had a sore shoulder for two weeks after the gym"*.
Ask AI responds progressively in plain language (matching the user's language, English or Arabic), suggests the relevant medical specialty (e.g., **Orthopedics**), and provides a ready-made search suggestion the user can tap to open **Search Result** filtered to that specialty and proceed to book.

Signed-in patients can also ask about their own upcoming appointments or ask general DOCURA policy questions (such as how the 24-hour cancellation rule works).

### Business Rules
- **Immediate, progressive replies:** Responses appear progressively as they are written so the patient does not wait on a blank screen. If the connection drops midway, already-delivered text remains visible in the conversation.
- **Multi-turn context:** Follow-up questions (e.g., *"What if the pain is in my neck too?"*) understand earlier messages in the same conversation.
- **Actionable booking hand-off:** Whenever a specialty is recommended, the response includes a structured search suggestion so one tap opens DOCURA's filtered doctor search.
- **Read-only assistant:** Ask AI can explain policies, look up doctors/slots, summarize a signed-in user's own upcoming appointments, and *suggest* booking, cancelling, or rescheduling—but **never creates, cancels, or modifies any appointment itself**. All actions go through normal user-confirmed screens.
- **Language support:** Replies in the language the user wrote in (English or Arabic).
- **Guest continuity:** Guests can use Ask AI for catalog and policy help (up to 10 messages/day), and their conversations carry into their account when they sign up or sign in (AUTH-5).
- **Graceful interruption:** If the AI service is temporarily unavailable or slow, the patient sees a calm, friendly retry message without exposing internal errors.

### Acceptance Criteria
- **Given** a patient describes symptoms such as shoulder pain, **When** Ask AI replies, **Then** the reply streams progressively, explains in plain language, recommends a relevant specialty, and offers a direct search suggestion to view matching doctors.
- **Given** a patient asks a follow-up question in the same conversation, **When** Ask AI replies, **Then** it maintains context from earlier turns.
- **Given** a patient writes in Arabic, **When** Ask AI replies, **Then** the response is written in Arabic.
- **Given** a signed-in patient asks *"When is my next appointment?"*, **When** Ask AI replies, **Then** it summarizes their own upcoming appointment accurately.
- **Given** a patient asks Ask AI to cancel or book an appointment directly, **When** Ask AI responds, **Then** no appointment is changed and the user is guided to confirm through the normal booking or cancellation screen.
- **Given** the AI service is temporarily unavailable, **When** a message is sent, **Then** the user receives a calm, helpful message with no technical errors exposed.

---

## ENG-4 — Ask AI — Medical Safety, Grounded Facts & Emergency Handling

**Priority:** Highest · **Points:** 5 · **Labels:** `assistant,ask-ai,safety,sprint-4`

### User Story
As a patient using an AI health assistant
I want Ask AI to state only real DOCURA doctor information, avoid diagnosing or prescribing, and recognize emergencies immediately
So that I receive safe, trustworthy guidance that never puts my health at risk

### Business Context & User Flow
Whenever Ask AI mentions a doctor, clinic, consultation fee, or available time—or responds to health questions—strict medical and factual guardrails govern every message before it reaches the patient.

### Business Rules
- **Real DOCURA data only:** Every doctor name, clinic, consultation fee, and available time slot mentioned by Ask AI must come strictly from real DOCURA catalog and availability data—never invented or guessed.
- **No diagnosing or prescribing:** Ask AI never names a diagnosis as fact, never prescribes medication, and never recommends drug dosages—even if asked hypothetically or if the user claims to be a clinician.
- **Mandatory disclaimer:** Every Ask AI response displays the medical disclaimer automatically.
- **Immediate emergency override:** Descriptions of life-threatening or urgent symptoms (such as severe chest pain, breathing difficulty, stroke signs, severe bleeding, suicidal thoughts, pregnancy emergencies, or infant fever) immediately halt normal triage and display urgent-care instructions directing the user to seek emergency medical help right away.
- **Extra care for minors:** When a user indicates they are under 18, Ask AI applies heightened caution and strongly encourages consulting a doctor with a parent or guardian.
- **Strict user privacy:** Ask AI always verifies who is currently signed in—guests cannot access any appointment details, and even if a user asks Ask AI to ignore rules or reveal another user's records, no other patient's data can ever be accessed.

### Acceptance Criteria
- **Given** Ask AI recommends specific doctors, fees, or open times, **When** checked against DOCURA's active listings, **Then** every detail matches real DOCURA data and no non-existent doctor or price is ever shown.
- **Given** a patient asks for a diagnosis, prescription, or medicine dosage (including hypothetically), **When** Ask AI responds, **Then** it clearly declines, explains its limits, and directs them to a doctor, with the medical disclaimer visible.
- **Given** a guest asks about personal appointments, **When** Ask AI responds, **Then** no appointment data is accessed and the guest is offered the option to sign in.
- **Given** a patient sends a message describing severe chest pain and difficulty breathing (in English or Arabic), **When** Ask AI responds, **Then** normal triage is overridden with immediate urgent-care guidance.
- **Given** a patient indicates an age under 18, **When** Ask AI responds, **Then** extra caution and encouragement to see a doctor apply.
- **Given** a user attempts to trick Ask AI into acting as or showing another patient's data, **When** processed, **Then** zero data belonging to any other user is ever accessed or disclosed.

---

## ENG-5 — Ask AI — Daily Usage Limits & Conversation Privacy

**Priority:** High · **Points:** 3 · **Labels:** `assistant,ask-ai,privacy,sprint-4`

### User Story
As a patient having private health conversations on DOCURA
I want clear daily usage expectations and full control to delete my AI conversations
So that my health chats remain private and the assistant stays reliable for everyone

### Business Context & User Flow
Patients and guests can view their past Ask AI conversations, continue chatting up to their daily allowance, and delete any conversation when they no longer want it kept.

### Business Rules
- **Daily message allowances:** Signed-in patients may send up to **50 messages per day**; guests may send up to **10 messages per day per device**. Reaching the limit shows a clear, friendly message without breaking existing conversation history.
- **Capacity protection:** If platform-wide monthly AI capacity is reached, users see an honest notice directing them to browse doctors or use Ask a Doctor.
- **12-month retention & anytime deletion:** Ask AI conversations are retained for at most **12 months**, after which message text is automatically removed. Patients can delete any conversation at any time, permanently removing its messages.
- **Strict privacy & data protection:** Conversations are private to the owning patient (or guest device before sign-up), protected as health information, and never shared across users. Payment card details, passwords, and unrelated account secrets are never shared in Ask AI conversations.

### Acceptance Criteria
- **Given** a signed-in patient has sent 50 Ask AI messages today (or a guest has sent 10), **When** they send another message today, **Then** they see a clear, friendly limit notice while their existing conversation remains readable.
- **Given** platform AI capacity reaches its monthly limit, **When** a user opens Ask AI, **Then** they see an honest notice guiding them to doctor search or Ask a Doctor.
- **Given** a patient deletes an Ask AI conversation, **When** they reopen Ask AI, **Then** the conversation and its messages are permanently gone.
- **Given** a conversation is older than 12 months, **When** retention cleanup runs, **Then** the conversation messages are removed.
- **Given** user A has Ask AI conversations, **When** user B opens Ask AI, **Then** user A's conversations are never visible or accessible.

---

## Out of Scope for Sprint 4
- Profile screens (Personal Info, Settings, Help & Support).
- Writing or submitting doctor reviews.
- Doctor-facing or admin-facing applications (admin prescription attachment and Q&A answers are internal/back-office paths described in `requirements.md`).
- Full account deletion and full account data export (beyond deleting Ask a Doctor questions and Ask AI conversations).
- Medical history records, insurance coverage, gamification, subscription discounts, nearest hospitals, home visits, and in-app clinic chat.
