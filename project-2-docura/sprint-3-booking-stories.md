# Sprint 3 — Appointment Booking, Payments & History

**Project:** DOCURA — Doctor Appointment Booking Platform
**Sprint Goal:** Enable patients to inspect genuine clinic-by-clinic doctor availability, reserve a slot safely during checkout, manage payment cards securely, pay for instant booking confirmation, manage booking history and prescriptions, and cancel or reschedule under the 24-hour policy.
**Design:** [Figma — Healthy App](https://www.figma.com/design/KyofGEsVa9H2FrxIjQnGKV/Healthy-App?node-id=1171-4322)
**Technical & Architectural Reference:** [`requirements.md`](./requirements.md)
**Jira Import File:** [`sprint-3-booking-stories.csv`](./sprint-3-booking-stories.csv)

---

## Sprint Overview

**7 stories · 42 points**

| ID | Story | Priority | Points |
|---|---|---|---|
| BOOK-1 | Doctor Profile, Clinic Schedules & Available Time Slots | Highest | 8 |
| BOOK-2 | Temporary Slot Reservation During Checkout | Highest | 5 |
| BOOK-3 | Manage Saved Payment Cards | High | 5 |
| BOOK-4 | Checkout, Payment & Instant Booking Confirmation | Highest | 8 |
| BOOK-5 | My Bookings, Appointment Lifecycle & Prescription Download | High | 5 |
| BOOK-6 | Cancel an Appointment & 24-Hour Refund Policy | Highest | 8 |
| BOOK-7 | Reschedule an Appointment | High | 3 |

---

## BOOK-0 — Epic: Appointment Booking, Payments & History

The complete booking and post-booking journey: choosing a clinic and genuine free slot on a doctor's profile, temporarily reserving that slot while paying, managing cards without exposing sensitive card numbers, receiving immediate trustworthy confirmation, tracking upcoming/completed/cancelled visits, downloading prescriptions, and cancelling or rescheduling fairly under the 24-hour policy.

### Epic Acceptance Criteria
- Patients see real per-clinic schedules and fees, with already-taken slots clearly disabled and past slots excluded.
- Two patients cannot reserve or book the exact same time slot simultaneously.
- Sensitive card numbers and CCVs are never retained by the platform.
- Double-taps or payment failures never cause duplicate charges or phantom bookings.
- Appointments complete automatically once their scheduled time passes, reminders arrive before appointments, and cancelled/rescheduled reminders update automatically.
- Cancellation enforces the 24-hour refund rule accurately at the exact moment of confirmation, frees the slot, and initiates refunds with clear pending status.
- Rescheduling cannot be used to bypass the 24-hour no-refund rule.

---

## BOOK-1 — Doctor Profile, Clinic Schedules & Available Time Slots

**Priority:** Highest · **Points:** 8 · **Labels:** `booking,availability,doctor-profile,sprint-3`

### User Story
As a patient ready to book an appointment
I want to view a doctor's profile, clinics, fees, and genuinely free time slots
So that I can pick a clinic, day, and time that truly works for me

### Business Context & User Flow
From **Home** or **Search Result**, tapping a doctor opens **Doctor Profile**:
- **Header & Metrics:** Doctor photo, name, specialty, university, patients count (e.g., `+400 Patients`), years of experience (`4Y Experience`), star rating (`4.4 Rate`), favorite heart, and notification bell.
- **Clinic Tabs:** Horizontal clinic tabs (e.g., `Maadi Clinic`, `Nasr City Clinic`, `Maadi Armed Forces`). Switching clinics updates the available dates, time slots, and consultation fee.
- **Select Date:** `< Month >` navigation and a horizontal day strip (`Sun 10`, `Mon 11`, `Tue 12`, ...).
- **Select Time:** Period tabs (**Morning** | **Afternoon** | **Night**) and time slot chips (`09:00 am`, `09:30 am`, `10:00 am`, ...). **Already-booked slots remain visible in grey as disabled** so patients see a real working schedule rather than an empty grid.
- **Collapsible Information Sections:** `About`, `Academic and Professional Experience`, `Subspecialties`, `Doctor's Questions and Answers`, `Ratings & Reviews`.
- **Primary Action:** Sticky **Appointment Now** button at the bottom.

### Business Rules
- **Per-clinic schedule and fee:** Both working hours and consultation fees belong to the doctor at a specific clinic. Switching clinic tabs updates both the schedule and the price immediately.
- **Morning, Afternoon, Night grouping:** Slots are grouped consistently into Morning, Afternoon, and Night periods.
- **Taken slots visible but disabled:** Already-booked or currently reserved slots appear visibly disabled so patients cannot select them, proving the schedule is live and real.
- **No past slots:** Times earlier than the current moment in Cairo local time (`Africa/Cairo`) — including earlier times today — are never shown as available.
- **Booking window:** Dates beyond the allowed advance booking window (matching the `< Month >` picker limits) cannot be booked.
- **Active listings only:** Unverified doctors or inactive doctor-clinic clinics expose no bookable slots.
- **Clear empty days:** Days when the doctor does not practice at the selected clinic display cleanly as having no available slots without showing an error.

### Acceptance Criteria
- **Given** a doctor practicing at multiple clinics with different hours and fees, **When** the patient switches clinic tabs, **Then** the dates, time slots, and consultation fee update to match the selected clinic.
- **Given** a clinic working day with slots across the day, **When** the patient views Select Time, **Then** slots are grouped into Morning, Afternoon, and Night.
- **Given** a slot that is already booked or reserved, **When** availability loads, **Then** that slot appears visibly disabled and cannot be selected.
- **Given** it is 2:00 PM Cairo time today, **When** the patient views today's slots, **Then** no morning or earlier-today slot is selectable.
- **Given** a day with no working hours or a date past the booking horizon, **When** selected, **Then** no bookable slots are offered and no error occurs.
- **Given** another patient books a slot after the profile was opened, **When** availability refreshes, **Then** that slot immediately shows as unavailable.

---

## BOOK-2 — Temporary Slot Reservation During Checkout

**Priority:** Highest · **Points:** 5 · **Labels:** `booking,reservation,sprint-3`

### User Story
As a patient who tapped "Appointment Now"
I want my chosen time slot temporarily held while I enter my payment details
So that nobody else takes the slot while I am completing checkout

### Business Context & User Flow
On **Doctor Profile**, the patient selects a clinic, date, and free time slot and taps **Appointment Now**.
- If the patient is a **guest**, they are directed to Sign in / Sign up and return to this exact slot afterward (AUTH-5).
- If the patient is signed in with an **unverified email**, they are directed to complete email verification (AUTH-2).
- If the patient is **verified**, the slot is temporarily reserved for them and they move to the **Payment Method** screen.

### Business Rules
- **Verified patients only:** Only signed-in patients with a verified email can reserve a slot.
- **10-minute reservation window:** A slot is held exclusively for **10 minutes** while the patient completes payment. If the bank requires **3-D Secure** verification, the reservation extends **once by 5 additional minutes**.
- **Automatic release:** If the patient abandons checkout or the timer expires without completing payment, the reservation expires automatically and the slot becomes available to other patients again.
- **Locked consultation fee:** The consultation fee shown when the patient picked the slot is locked for the duration of the reservation, protecting the patient if the clinic changes prices mid-checkout.
- **Strictly one winner:** If two patients tap "Appointment Now" for the exact same slot at the exact same instant, only one receives the reservation; the other receives a clear message that the slot is no longer available so they can pick another time.
- **Private to the patient's checkout:** Only the patient who owns the reservation can pay for it.
- **Not an appointment yet:** A temporary reservation never appears in My Bookings and never triggers booking confirmations or reminders.

### Acceptance Criteria
- **Given** a verified patient selects a free slot and taps "Appointment Now", **When** the reservation succeeds, **Then** the slot is reserved for 10 minutes with the consultation fee locked at the displayed price.
- **Given** a slot is actively reserved by patient A, **When** patient B views that doctor's availability, **Then** the slot is not shown as available.
- **Given** two verified patients try to reserve the exact same slot at the same moment, **When** both attempts complete, **Then** exactly one succeeds and the other receives a clear "slot unavailable" message.
- **Given** a reservation is not paid within 10 minutes (or 15 minutes when extended once for 3-D Secure), **When** the time expires, **Then** the slot automatically becomes available for others to book.
- **Given** a doctor's fee increases after patient A reserved the slot, **When** patient A proceeds to checkout, **Then** the locked price from when they reserved still applies.
- **Given** a guest or unverified user taps "Appointment Now", **When** attempted, **Then** they are guided to sign in/sign up or verify their email without reserving the slot.
- **Given** an active reservation that has not been paid yet, **When** the patient opens My Bookings, **Then** no appointment appears there.

---

## BOOK-3 — Manage Saved Payment Cards

**Priority:** High · **Points:** 5 · **Labels:** `payment,cards,sprint-3`

### User Story
As a returning patient
I want to save, edit, or remove my payment cards safely
So that I can pay quickly on future bookings without re-entering my details every time

### Business Context & User Flow
From checkout, the patient opens **Payment Method**:
- Displays a radio list of saved cards (e.g., `Visa  **** **** **23`) with **Delete** and **Edit** buttons, plus **+ Add New Card**.
- Displays the price summary: **Booking Price : EGP 200.00** and **Total : EGP 200.00**, with **Confirm** and **Back** buttons.

Tapping **+ Add New Card** opens **Add New Card**:
- Live visual card preview at the top, followed by **Cardholder's Name**, **Card Number**, **CCV**, **Expiry Date (MM/YY)**, a **Save Card** checkbox, and **Add New Card** button.
- Missing or invalid fields highlight clearly (`Enter Full Name`, `Enter Card Number`, `Enter CCV`, `Enter Expiry Date`).

### Business Rules
- **Save only on consent:** A card is saved to the user's payment methods **only** when **Save Card** is ticked. If unticked, the card is used once for the current booking and not kept afterward.
- **No sensitive card storage:** DOCURA never retains or displays full card numbers or CCV codes—only the card brand, masked last four digits, cardholder name, and expiry date.
- **Private ownership:** Patients can view, edit, delete, and pay only with their own saved cards.
- **Editing restrictions:** Editing a saved card updates only the **Cardholder's Name** and **Expiry Date**—the full card number is never revealed or required again.
- **Safe deletion:** Deleting a saved card removes it from future payment options without affecting payment summaries on past bookings.
- **Default selection & expired cards:** When multiple cards exist, one valid card is pre-selected by a consistent rule. Expired cards cannot be used to pay.
- **Authoritative price summary:** Booking Price and Total in EGP always match the locked reservation fee and cannot be altered from the mobile app.

### Acceptance Criteria
- **Given** a patient enters valid card details with "Save Card" checked, **When** submitted, **Then** the card appears in Payment Method showing only brand, masked last 4 digits, cardholder name, and expiry date.
- **Given** a patient pays with "Save Card" unchecked, **When** checkout finishes, **Then** the card is not saved to Payment Method.
- **Given** a saved card, **When** the patient edits it, **Then** they can update the cardholder name and expiry date without re-entering or seeing the full card number.
- **Given** a patient deletes a saved card previously used on a past appointment, **When** they view that past appointment, **Then** its payment details remain intact while the card no longer appears in Payment Method.
- **Given** an expired saved card, **When** the patient opens Payment Method, **Then** the expired card cannot be selected for payment.
- **Given** user A has a saved card, **When** user B attempts to view, edit, delete, or pay with it, **Then** it is unavailable and not exposed.

---

## BOOK-4 — Checkout, Payment & Instant Booking Confirmation

**Priority:** Highest · **Points:** 8 · **Labels:** `booking,payment,checkout,sprint-3`

### User Story
As a patient with a reserved slot and selected payment card
I want to pay online and receive immediate confirmation
So that I know my appointment is guaranteed without calling the clinic

### Business Context & User Flow
On **Payment Method**, the patient selects a card (or adds a new one), reviews **Booking Price** and **Total**, and taps **Confirm**.
- **On success — Done screen:** Displays checkmark, `"Your appointment has been booked successfully"`, doctor name, date, and time (e.g., `"On Tuesday, July 30 at 3:00 PM with Dr. Ahmed Mohamed"`), the reminder `"We will reminder you, Please arrive 15 minutes before the appointment."`, and buttons **Go To Home** and **Bookings**. An in-app notification, confirmation email, and appointment reminder are arranged automatically.
- **On failure — Failed screen:** Displays `"Payment Failed, We couldn't process your payment. Please check your card details"`, with **Go To Home** and **Try Again**.

### Business Rules
- **Active reservation required:** Payment succeeds only against a valid, unexpired reservation owned by the patient. If the reservation expired before confirmation, no charge is made and the patient is informed so they can pick another slot.
- **Charged locked amount:** The patient is charged the exact consultation fee locked when the slot was reserved.
- **No double charges:** Tapping **Confirm** twice, experiencing a slow connection, or retrying checkout must never charge the patient twice or create duplicate appointments.
- **Clean failure handling:** If payment is declined or fails, no appointment is created and the slot is immediately freed for other patients.
- **Payment protection:** If a payment succeeds while an unexpected interruption occurs, the system detects and resolves the discrepancy so a patient is never left charged without either an appointment or a resolution.
- **Instant confirmation + notifications:** Confirmation is final the moment checkout finishes; in-app notification, email confirmation, and scheduled appointment reminders happen automatically without blocking or failing the booking if an external messaging channel is temporarily unavailable.
- **Arrival instruction:** Every confirmation advises the patient to arrive **15 minutes before** the appointment.

### Acceptance Criteria
- **Given** a patient with an active slot reservation and a valid payment card, **When** they tap Confirm and payment succeeds, **Then** they are charged the locked fee, the Done screen displays the doctor, date, time, and 15-minute arrival notice, and the appointment immediately appears in Upcoming bookings.
- **Given** a patient whose reservation expired before tapping Confirm, **When** they attempt to pay, **Then** they are not charged and are informed that the hold expired.
- **Given** a patient accidentally double-taps Confirm or retries after a temporary connection timeout, **When** processed, **Then** they are charged only once and only one appointment is created.
- **Given** a declined or failed payment, **When** checkout responds, **Then** the Payment Failed screen appears, no appointment is created, and the slot is immediately free again.
- **Given** a successful booking, **When** completed, **Then** a booking confirmation notification appears in Notifications, a confirmation email is sent, and an appointment reminder is scheduled—and even if email/push delivery is temporarily unavailable, the booking itself still succeeds.

---

## BOOK-5 — My Bookings, Appointment Lifecycle & Prescription Download

**Priority:** High · **Points:** 5 · **Labels:** `booking,history,prescriptions,sprint-3`

### User Story
As a patient with appointments
I want to view my upcoming, completed, and cancelled bookings and download my prescriptions
So that I can track all my visits and take the right action on each one

### Business Context & User Flow
From the bottom navigation bar (**Booking** tab), the patient opens **My Bookings**:
- **Filter Tabs:** `All` · `Upcoming` · `Completed` · `Cancelled`
- **Booking Cards:** Each card shows date and time, doctor photo, name, specialty, clinic & area, a status badge, and status-specific buttons:
  - **Upcoming** (amber badge): **Cancel** and **Reschedule**
  - **Completed** (green badge): **Download Prescription** (active blue when a prescription exists; disabled grey when none exists)
  - **Cancelled** (red badge): **Re-Book**
- **Download Prescription flow:** Tapping active **Download Prescription** opens the **Select type** popup (`PDF` / `Image` + **Download**), followed by the `"Downloaded Successfully!"` toast.
- **Empty State:** Shows `"you have no appointments yet! Start booking appointments"`.

### Business Rules
- **Status drives actions:** Allowed actions depend strictly on appointment status: `Upcoming` → Cancel, Reschedule; `Completed` → Download Prescription; `Cancelled` → Re-Book.
- **Automatic completion:** Because clinics do not use a separate doctor app here, an `Upcoming` appointment automatically becomes `Completed` once its scheduled appointment time has passed.
- **No-show distinction:** If a patient misses an appointment and is recorded as a **No-Show**, that state is final, carries no refund, and remains distinct from `Completed`.
- **Disabled vs. active prescription button:** If no prescription has been issued for a `Completed` appointment, the Download Prescription option indicates unavailability cleanly so the button renders disabled rather than failing.
- **Format choice & privacy:** When a prescription is available, the patient can download it as **PDF** or **Image** via a private, time-limited link accessible exclusively to that patient (sharing the link with another user never grants access).
- **Fresh Re-Book:** Tapping **Re-Book** on a cancelled appointment begins a brand-new booking flow with the same doctor and clinic pre-selected—it never revives or alters the cancelled record.
- **Private & ordered:** Patients see only their own appointments, ordered newest first across clean pages, preserving historical doctor/clinic names even if a doctor later becomes inactive.

### Acceptance Criteria
- **Given** a patient with upcoming, completed, and cancelled appointments, **When** they open All or each individual tab, **Then** the matching appointments appear with the exact actions allowed for each status.
- **Given** a patient with no appointments in a tab, **When** they open that tab, **Then** the designed empty state displays cleanly.
- **Given** an Upcoming appointment whose scheduled date and time has passed, **When** the appointment lifecycle updates, **Then** it automatically moves to `Completed`.
- **Given** a Completed appointment with no prescription issued yet, **When** viewed in My Bookings, **Then** the Download Prescription button is shown disabled rather than producing an error.
- **Given** a Completed appointment with an issued prescription, **When** the patient selects PDF or Image and taps Download, **Then** the file downloads and `"Downloaded Successfully!"` appears; forwarding that download link to another user does not grant access.
- **Given** a Cancelled appointment, **When** the patient taps Re-Book, **Then** they enter a new booking flow for the same doctor and clinic while the original cancelled appointment remains in Cancelled history.
- **Given** user A has an appointment, **When** user B attempts to view it or download its prescription, **Then** it is inaccessible.

---

## BOOK-6 — Cancel an Appointment & 24-Hour Refund Policy

**Priority:** Highest · **Points:** 8 · **Labels:** `booking,cancellation,refunds,sprint-3`

### User Story
As a patient whose plans changed
I want to cancel my appointment and see clearly whether I qualify for a refund before confirming
So that I am never surprised by cancellation terms

### Business Context & User Flow
In **My Bookings** (`Upcoming` tab), tapping **Cancel** opens a confirmation modal whose wording depends on the 24-hour window:
- **24 hours or more before appointment:**
  - Modal: `"Cancel Appointment — Are you sure you want to cancel your appointment with [Doctor] on [Date] at [Time]?"` + **`"No fees will be charged!"`**
  - Buttons: **Cancel Booking** / **Keep Appointment**
  - Toast after confirming: `"Cancelled Successfully! No fees will be charged."`
- **Less than 24 hours before appointment:**
  - Modal: `"Cancel Appointment — Are you sure you want to cancel your appointment with [Doctor] on [Date] at [Time]?"` + **`"No refund available if you cancel now!"`**
  - Buttons: **Cancel Anyway** / **Keep Appointment**
  - Toast after confirming: `"Appointment Cancelled! No refund available as cancellation was made less than 24 hours before the scheduled time."`

### Business Rules
- **24-hour refund rule (patient-friendly boundary):**
  - **24 hours or more** (including **exactly 24 hours and 0 seconds**) before the scheduled appointment time: cancelled with **full refund** and no fees.
  - **Less than 24 hours** before the scheduled appointment time: cancelled with **no refund**.
- **Clear preview & authoritative final decision:** The patient always sees the expected refund consequence before confirming. However, eligibility is always determined at the **exact moment of confirmation**—if the dialog was opened at 24h 05m and confirmed at 23h 58m, the less-than-24-hour rule applies and the final outcome clearly reflects it.
- **Refund-pending visibility:** On a free cancellation, the refund is initiated immediately and the appointment shows a **refund-pending** status informing the patient to expect **5–10 business days** until bank settlement completes.
- **Slot & reminder release:** Regardless of refund eligibility, cancelling immediately frees the time slot for other patients and cancels any scheduled reminder for that appointment.
- **Cancellable states only:** Appointments that are already cancelled, completed, no-show, or already started cannot be cancelled.
- **Safe repeated cancellation:** Confirming cancellation twice (e.g., from two devices simultaneously) cancels once and issues at most one refund.
- **Owner only:** A patient can only cancel their own appointments.

### Acceptance Criteria
- **Given** an upcoming appointment 30 hours away (or **exactly 24 hours 00 minutes 00 seconds** away), **When** the patient previews and confirms cancellation, **Then** `"No fees will be charged!"` is shown, the appointment is cancelled, a full refund is initiated in a `refund-pending` state (5–10 business days), the slot becomes available again, and `"Cancelled Successfully! No fees will be charged."` appears.
- **Given** an upcoming appointment 6 hours away, **When** the patient previews and confirms cancellation, **Then** `"No refund available if you cancel now!"` is shown, the appointment is cancelled with no refund, the slot becomes available again, and the no-refund toast appears.
- **Given** a patient opens the cancel dialog at 24h 05m remaining and taps Confirm at 23h 58m remaining, **When** processed, **Then** the less-than-24-hour no-refund rule applies and the patient sees the true outcome.
- **Given** a cancelled appointment had a scheduled reminder, **When** the original reminder time arrives, **Then** no reminder is sent.
- **Given** a patient taps Cancel from two devices at the same time, **When** both complete, **Then** the appointment is cancelled once and at most one refund is initiated.
- **Given** a completed, already-cancelled, or already-started appointment, **When** cancellation is attempted, **Then** it is refused with a clear reason.

---

## BOOK-7 — Reschedule an Appointment

**Priority:** High · **Points:** 3 · **Labels:** `booking,reschedule,sprint-3`

### User Story
As a patient who needs a different time
I want to move my upcoming appointment to another open slot with the same doctor and clinic
So that I keep my booking without cancelling and paying again

### Business Context & User Flow
In **My Bookings** (`Upcoming` tab), tapping **Reschedule** lets the patient choose a new available date and time slot for the **same doctor and clinic** and confirm the new time. The updated appointment remains in **Upcoming** with the new date and time, and any appointment reminder automatically moves to the new time.

### Business Rules
- **Same 24-hour rule:** Rescheduling is allowed **only** when the appointment is **24 hours or more** away. Inside 24 hours, rescheduling is refused so it cannot be used to move a last-minute visit into the future and then cancel for a free refund.
- **One reschedule limit:** Each appointment may be rescheduled **at most once**. A second reschedule attempt is refused.
- **Same doctor & clinic:** Rescheduling changes only the date and time slot at the same doctor and clinic. Switching doctors or clinics requires cancelling and booking a new appointment.
- **No extra payment or refund:** Because the patient already paid, rescheduling creates no additional charge and issues no refund.
- **All-or-nothing swap:** The new slot is subject to live availability competition; releasing the old slot and taking the new slot happen together. If another patient takes the chosen new slot at the last moment, the reschedule fails cleanly and the **original appointment remains completely untouched**.
- **Reminder & status rules:** Completed, cancelled, no-show, or started appointments cannot be rescheduled. Rescheduling updates the scheduled reminder to match the new appointment time and cancels the old reminder.

### Acceptance Criteria
- **Given** an upcoming appointment 24 hours or more away and a free slot with the same doctor and clinic, **When** the patient reschedules, **Then** the appointment updates to the new date and time, the old slot becomes free, the new slot becomes taken, no extra payment occurs, and the reminder moves to the new time.
- **Given** an upcoming appointment less than 24 hours away, **When** the patient attempts to reschedule, **Then** rescheduling is refused due to the 24-hour policy.
- **Given** an appointment that has already been rescheduled once, **When** the patient attempts to reschedule it a second time, **Then** it is refused.
- **Given** another patient books the target new slot at the exact moment the reschedule is confirmed, **When** the reschedule fails, **Then** the original appointment and its original slot remain intact.
- **Given** a completed or cancelled appointment, **When** rescheduling is attempted, **Then** it is refused.

---

## Out of Scope for Sprint 3
- Full Notifications Inbox screen (Sprint 4; booking, cancellation, reschedule, and reminder alerts appear there).
- Writing or submitting doctor reviews after a completed appointment.
- Doctor-facing or clinic-facing calendar management app.
- Insurance claims, home visits, or in-app clinic messaging.
