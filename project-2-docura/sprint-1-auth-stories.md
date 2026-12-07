# Sprint 1 — Authentication & Account Access

**Project:** DOCURA — Doctor Appointment Booking Platform
**Sprint Goal:** Enable visitors to explore DOCURA freely as guests, create and verify an account with email and password, sign in and out securely, recover forgotten passwords via email, and carry their browsing context smoothly into a registered account.
**Design:** [Figma — Healthy App](https://www.figma.com/design/KyofGEsVa9H2FrxIjQnGKV/Healthy-App?node-id=1171-4322)
**Technical & Architectural Reference:** [`requirements.md`](./requirements.md)
**Jira Import File:** [`sprint-1-auth-stories.csv`](./sprint-1-auth-stories.csv)

---

## Sprint Overview

**5 stories · 24 points**

| ID | Story | Priority | Points |
|---|---|---|---|
| AUTH-1 | Guest Browsing — Explore the App Without an Account | Highest | 3 |
| AUTH-2 | Account Registration & Email Verification | Highest | 8 |
| AUTH-3 | Sign In & Sign Out with Email and Password | Highest | 5 |
| AUTH-4 | Forgot Password — Recover Account via Email | Highest | 5 |
| AUTH-5 | Seamless Guest-to-Patient Transition | High | 3 |

---

## AUTH-0 — Epic: Authentication & Account Access

Provide a frictionless entry experience for DOCURA patients using email-and-password authentication and guest browsing. Visitors can explore doctors and clinics before committing to an account, while verified accounts unlock booking, payments, favorites, personal history, and human medical Q&A.

### Epic Acceptance Criteria
- A visitor can explore the app as a guest and is prompted to sign in or sign up only when an account is required.
- A new patient can register with email and password, verify their email with a 4-digit code, and unlock booking.
- A returning patient can sign in with email and password, remain signed in across app restarts, and sign out from one device or all devices.
- A patient who forgets their password can recover their account via email and is signed out everywhere once the password is changed.
- A guest who decides to sign up or sign in keeps their recent searches, AI conversations, and chosen appointment slot.

---

## AUTH-1 — Guest Browsing — Explore the App Without an Account

**Priority:** Highest · **Points:** 3 · **Labels:** `auth,guest,sprint-1`

### User Story
As a first-time visitor
I want to explore DOCURA without creating an account
So that I can see available doctors and judge the value of the app before signing up

### Business Context & User Flow
From the **Splash** and **Landing** screens, the visitor sees options to **Sign up**, **Sign in**, or **Continue as guest?**. Tapping **Continue as guest?** opens the **Home** screen immediately.

From Home, a guest can browse specialty categories, view Top Doctors, search and filter doctors, open doctor profiles and view available clinic schedules, read medical articles, and chat with Ask AI. Whenever the guest tries to book an appointment, favorite a doctor, open My Bookings, view notifications, or submit a question to Ask a Doctor, the app guides them to sign in or create an account.

### Business Rules
- **Allowed for guests:** Home (public sections), specialty categories, doctor search and suggestions, filters and sorting, doctor profiles and clinic availability, medical articles, and Ask AI (up to 10 messages per day per device).
- **Restricted to signed-in patients:** Holding or booking an appointment, managing payment cards, favoriting doctors, viewing My Bookings, viewing notifications, Ask a Doctor, and any personal account history.
- **Safe by default:** Any capability not explicitly available to guests is blocked and prompts the visitor to sign in or sign up, without exposing any private or personal information.
- **Continuity:** A guest's recent searches and Ask AI conversations are remembered for their device so they can carry into a registered account later (AUTH-5).
- **Resilience:** If a guest reinstalls the app or starts on a new device, they begin cleanly as a fresh guest without errors.

### Acceptance Criteria
- **Given** a first-time visitor on the Landing screen, **When** they tap "Continue as guest?", **Then** they enter Home and can browse doctors, categories, and articles without an account.
- **Given** a guest browsing the app, **When** they search, filter, sort, and view a doctor's profile and available time slots, **Then** all discovery information displays just as it does for a signed-in patient.
- **Given** a guest, **When** they use Ask AI, **Then** they can send up to 10 messages per day and cannot view any personal appointment information.
- **Given** a guest, **When** they try to book an appointment, favorite a doctor, open My Bookings, open Notifications, or Ask a Doctor, **Then** the action is blocked and they are guided to sign in or sign up.
- **Given** any feature reserved for signed-in patients, **When** a guest attempts to access it, **Then** access is denied without revealing any other user's records.

---

## AUTH-2 — Account Registration & Email Verification

**Priority:** Highest · **Points:** 8 · **Labels:** `auth,registration,verification,sprint-1`

### User Story
As a new patient
I want to create an account with my details and verify my email address
So that I can book appointments and receive booking confirmations and reminders

### Business Context & User Flow
From the **Landing** screen (or the **Sign up** tab), the patient fills in:
- **Name**
- **Email**
- **Phone** (Egyptian mobile contact number)
- **Gender** (`Male` or `Female`)
- **Password** (with show/hide toggle)
- **Confirm Password** (with show/hide toggle)

After tapping **Sign Up**, the patient moves to the **Verification** screen showing `"Please Enter The 4 Digit Code Sent To [masked email]"`, a 4-digit code input, a countdown `"Code Expires In: 03:00"`, **Verify**, and **Resend Code / Try Again**. Entering the valid 4-digit code verifies the email and signs the patient into Home.

### Business Rules
- **Required fields:** Name, Email, Phone, Gender (`Male` or `Female`), Password, and Confirm Password are all mandatory.
- **Unique email:** Email must be in a valid format and unique across all accounts, regardless of uppercase or lowercase letters (for example, `M@Example.com` and `m@example.com` belong to the same account).
- **Contact phone:** Phone must be a valid Egyptian mobile number.
- **Password strength:** Password must be at least 8 characters and include a mix of letters, numbers, and symbols. Invalid passwords display: *"Password is too weak. Please use at least 8 characters, including a mix of letters, numbers, and symbols."*
- **Password confirmation:** Confirm Password must match Password exactly.
- **Clear error feedback:** Validation errors appear clearly on the relevant fields (including *"This email is already registered"* when the email is already in use).
- **Email verification code:** A 4-digit code is sent to the user's email address, remains valid for **3 minutes**, can only be used **once**, and is valid strictly for email verification (a password-reset code cannot verify an account).
- **Attempt & resend limits:** After **5 wrong attempts**, the current code becomes invalid and the user must request a new one. Requesting a new code is allowed once every **60 seconds**, up to **3 resends per code** and **5 times per hour** per email, and immediately invalidates any earlier code.
- **Masked destination:** Only a masked version of the email is shown on the verification screen; the code itself is never displayed on screen.
- **Unverified account restriction:** An account created without completing email verification cannot hold a slot or book an appointment until email verification is completed.
- **Abandoned unverified registration:** If someone starts registering, never verifies their email, and returns later to register with the same email, they can receive a fresh verification code without creating a duplicate account.
- **Delivery resilience:** Temporary delays in sending the verification email do not break account creation; delivery is retried automatically.

### Acceptance Criteria
- **Given** a new patient enters valid registration details, **When** they submit the Sign Up form, **Then** the account is created as unverified, a 4-digit verification code is sent to their email, and the verification screen shows the masked email and 3-minute countdown.
- **Given** an email already registered on DOCURA (including differing only by letter case), **When** a user tries to sign up with it, **Then** registration is rejected with *"This email is already registered"*.
- **Given** a weak password (fewer than 8 characters, missing letters, missing numbers, or missing symbols) or mismatched Confirm Password, **When** submitted, **Then** registration is rejected with the corresponding field error.
- **Given** a valid 4-digit code entered within 3 minutes, **When** the user submits it, **Then** their email is verified, their account becomes fully active, and they are signed in.
- **Given** an expired, already-used, or password-reset code, **When** submitted on the verification screen, **Then** it is rejected and the user is prompted to request a new code.
- **Given** 5 consecutive wrong verification code attempts, **When** the user tries again (even with the old digits), **Then** that code no longer works and a new code must be requested.
- **Given** a user requests a new verification code, **When** it is issued, **Then** any previous code stops working immediately; requesting another resend within 60 seconds or beyond the hourly limit is refused with a clear wait message.
- **Given** a user whose email is not yet verified, **When** they attempt to hold or book an appointment slot, **Then** they are prevented from booking and directed to complete email verification.

---

## AUTH-3 — Sign In & Sign Out with Email and Password

**Priority:** Highest · **Points:** 5 · **Labels:** `auth,login,session,sprint-1`

### User Story
As a returning patient
I want to sign in with my email and password and stay signed in until I choose to sign out
So that I can access my bookings and book appointments without entering my password every time

### Business Context & User Flow
From the **Landing** screen (or **Sign in** tab), the patient enters their **Email** and **Password** (with show/hide toggle) and taps **Login**. A **Forget Password?** link leads to password recovery (AUTH-4). Successful sign-in opens the **Home** screen with the patient's personalized greeting.

Once signed in, the patient stays signed in across app restarts. They can sign out from their current device or choose to sign out from all devices.

### Business Rules
- **Email & password only:** Patients sign in exclusively with their registered email address (case-insensitive) and password.
- **Format validation:** An improperly formatted email displays *"Invalid email address"* before attempting sign-in.
- **No account enumeration:** An unregistered email and a valid email with an incorrect password must return the exact same generic authentication failure message so nobody can probe which emails are registered.
- **Account lockout protection:** **10 consecutive failed sign-in attempts** lock the account for **15 minutes** and inform the user clearly. A successful sign-in resets the failure counter.
- **Unverified account handling:** If a user with valid credentials has not verified their email yet, they are guided to the email verification screen and remain blocked from booking until verified.
- **Persistent login:** A signed-in patient remains signed in when closing and reopening the app across multiple devices independently.
- **Sign out scope:** Signing out ends access on the current device only without affecting other signed-in devices; **Sign out everywhere** ends active sessions across all devices.
- **Privacy:** A signed-in patient can only view and manage their own bookings, saved cards, favorites, notifications, questions, and AI conversations; another user's records are never accessible or acknowledged.

### Acceptance Criteria
- **Given** a verified patient with a registered email (in any letter case) and correct password, **When** they sign in, **Then** they enter Home with their personalized greeting and remain signed in after closing and reopening the app.
- **Given** an improperly formatted email, **When** the user submits Sign In, **Then** the form shows *"Invalid email address"*.
- **Given** an unregistered email or an incorrect password, **When** the user submits Sign In, **Then** both fail with the same generic error without revealing whether the email exists.
- **Given** 10 consecutive failed sign-in attempts on an account, **When** another attempt is made, **Then** the account is locked for 15 minutes with a clear message; after 15 minutes pass, the user can sign in again.
- **Given** a user whose email is unverified submits valid credentials, **When** they sign in, **Then** they are routed to email verification and remain unable to book until verified.
- **Given** a patient signed in on two devices, **When** they sign out on one device, **Then** that device requires signing in again while the second device stays signed in; **When** they choose "Sign out everywhere", **Then** both devices are signed out.

---

## AUTH-4 — Forgot Password — Recover Account via Email

**Priority:** Highest · **Points:** 5 · **Labels:** `auth,password-reset,sprint-1`

### User Story
As a patient who forgot my password
I want to reset my password using my registered email address
So that I can regain access to my account securely without contacting support

### Business Context & User Flow
From **Sign in**, the patient taps **Forget Password?**:
1. Enters their **Email** address to receive a recovery code.
2. Enters the 4-digit code on the **Enter Received OTP** screen (`"We Have Sent Code To [email]"`, `"Didn't You Receive Any Code? Resend Code"`, `"Code Expires in: 03:00"`).
3. Sets a new password and confirmation on the **Reset Password** screen (`"Set a strong password To Keep your account Secure"`).
4. Sees the **Confirmation** screen (`"Password Changed! Your Password Has Been Changed Successfully"`) and returns to Sign in.

### Business Rules
- **Email recovery only:** Recovery codes are sent exclusively to the user's email address.
- **No account enumeration:** Submitting an unregistered email shows the exact same confirmation feedback as a registered email (while sending nothing to unregistered addresses).
- **Code rules:** 4-digit code, valid for **3 minutes**, single-use, and valid only for password reset.
- **Attempt & resend limits:** Same limits as registration (5 wrong attempts invalidate the code; resend every 60 seconds, max 3 per code and 5 per hour per email; new code invalidates older ones).
- **Password rules:** The new password must satisfy the same strength requirements as registration, match Confirm Password, and **differ from the user's current password**.
- **Retry on invalid password:** If the new password fails strength, confirmation, or reuse validation, the user receives field-level feedback and can fix it without re-entering the verification code.
- **Single-use reset step:** Once a password is changed (or if the user abandons the flow for too long), the reset verification cannot be reused.
- **Security sign-out & alert:** Changing the password immediately signs out all active sessions on every device and sends a confirmation email notifying the account owner that their password was changed.

### Acceptance Criteria
- **Given** a registered email, **When** the patient requests a password reset, **Then** a 4-digit reset code is emailed to them and the verification screen opens with a 3-minute countdown.
- **Given** an unregistered email, **When** someone requests a password reset, **Then** the screen behaves identically to a registered email without sending any email or revealing account status.
- **Given** a valid reset code entered within 3 minutes, **When** submitted, **Then** the user proceeds to set a new password.
- **Given** an expired, already-used, or email-verification code, **When** submitted on the password-reset screen, **Then** it is rejected.
- **Given** a weak, mismatched, or previously used password, **When** submitted on Reset Password, **Then** it is rejected with a clear field message and the user can try a different password without restarting the code step.
- **Given** a valid new password is confirmed, **When** the reset completes, **Then** the "Password Changed!" confirmation appears, the user can sign in with the new password (and not the old one), all other signed-in devices are signed out, and a security alert email is sent.
- **Given** more than 5 reset requests in an hour for the same email, **When** another is requested, **Then** it is refused with a clear wait message.

---

## AUTH-5 — Seamless Guest-to-Patient Transition

**Priority:** High · **Points:** 3 · **Labels:** `auth,guest,sprint-1`

### User Story
As a guest who has searched for doctors and picked an appointment slot
I want my recent searches, AI conversations, and chosen slot to carry over when I sign up or sign in
So that authenticating does not waste the time I already spent

### Business Context & User Flow
A guest searches for specialties or doctors, chats with Ask AI, opens a doctor's profile, picks a clinic, date, and time slot, and taps **Appointment Now** (or taps a favorite heart). Because an account is required, the app prompts them to **Sign up** or **Sign in**. Once authenticated (and verified for new sign-ups), their searches and AI chats are available in their account and they land directly back on the exact slot they were trying to book.

### Business Rules
- **Context preservation:** A guest's recent search history and Ask AI conversations are transferred into their newly created account upon registration.
- **Safe merging:** When an existing patient signs in on a device where they previously browsed as a guest, their existing account history is preserved and merged with the guest activity, removing duplicate search terms without overwriting older records.
- **Booking intent continuity:** The chosen doctor, clinic, date, and time slot are preserved across sign-up/verification/sign-in so the user resumes directly at checkout—or is clearly notified if another patient booked that slot while they were signing up.
- **Safe repetition:** Repeating or retrying the transition never duplicates search items or AI conversations.
- **Isolation on shared devices:** Activity from a guest session already transferred to another account cannot be claimed or viewed by a different user signing in later.
- **Non-blocking:** Even if transferring older guest history encounters a problem, the user's sign-up or sign-in still succeeds smoothly.

### Acceptance Criteria
- **Given** a guest with recent searches and an Ask AI conversation, **When** they register and verify their email, **Then** those searches and AI conversation appear in their new account.
- **Given** a returning patient who already has search history, **When** they browse as a guest on a device and then sign in, **Then** their account keeps its original history merged with the new guest searches without duplicates.
- **Given** a guest who tapped to book a specific doctor, clinic, date, and time, **When** they finish signing up/verifying or signing in, **Then** they return directly to that exact slot (or are clearly informed if the slot was taken in the meantime).
- **Given** two different people use the same device sequentially, **When** the second person signs in as a new user, **Then** none of the first user's personal history is exposed to the second user.

---

## Out of Scope for Sprint 1
- Phone-number sign-in, SMS verification codes, Google Sign-In, and Apple Sign-In.
- Profile management screens (Personal Info, Settings, Help & Support).
- Account deletion and full account data export.
- Doctor-facing or admin-facing login experiences.
- Arabic UI translations (English copy only for now).
