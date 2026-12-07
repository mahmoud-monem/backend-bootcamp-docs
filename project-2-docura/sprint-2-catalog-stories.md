# Sprint 2 — Doctor Discovery: Home, Search & Filters

**Project:** DOCURA — Doctor Appointment Booking Platform
**Sprint Goal:** Empower patients and guests to discover verified doctors effortlessly from the Home screen, search by specialty or doctor name with remembered history, sort results, narrow choices across nine filter dimensions, and save favorite doctors.
**Design:** [Figma — Healthy App](https://www.figma.com/design/KyofGEsVa9H2FrxIjQnGKV/Healthy-App?node-id=1171-4322)
**Technical & Architectural Reference:** [`requirements.md`](./requirements.md)
**Jira Import File:** [`sprint-2-catalog-stories.csv`](./sprint-2-catalog-stories.csv)

---

## Sprint Overview

**5 stories · 24 points**

| ID | Story | Priority | Points |
|---|---|---|---|
| CAT-1 | Home Screen — Personalized Overview, Categories, Top Doctors & Articles | Highest | 5 |
| CAT-2 | Search Suggestions & Search History | Highest | 5 |
| CAT-3 | Search Results, Sorting & Empty State | Highest | 5 |
| CAT-4 | Filter Doctors Across Nine Criteria | Highest | 8 |
| CAT-5 | Favorite & Unfavorite a Doctor | Medium | 3 |

*(Note: Map View is not part of this release.)*

---

## CAT-0 — Epic: Doctor Discovery — Home, Search & Filters

Everything a patient does before choosing an appointment slot: browsing Home, searching for specialties or doctor names, managing recent searches, sorting results, applying multi-criteria filters, and saving favorite doctors.

### Epic Acceptance Criteria
- Home renders with the right sections for guests, first-time signed-in patients, and returning patients with bookings.
- A single search input finds both specialties and doctors, clearly labeled, while remembering each user's recent searches.
- Search results support three sorting modes, reliable pagination, and a helpful empty state that preserves filter and sort controls.
- Nine filter dimensions narrow results accurately, including genuine real-time slot availability for Today and Tomorrow.
- Signed-in patients can favorite and unfavorite doctors consistently across all screens and receive an in-app notification when adding a favorite.

---

## CAT-1 — Home Screen — Personalized Overview, Categories, Top Doctors & Articles

**Priority:** Highest · **Points:** 5 · **Labels:** `discovery,home,sprint-2`

### User Story
As a patient or visitor opening DOCURA
I want a Home screen with specialties, top doctors, medical articles, and my upcoming visit
So that I can start finding care or manage my next visit right away

### Business Context & User Flow
When the user opens **Home** (either signed in or as a guest), the screen displays from top to bottom:
1. **Header:** Profile avatar, time-of-day greeting (e.g., `"Good Morning !"` / `"Hello,"`) + user's full name for signed-in patients (or a generic greeting for guests), and the **Notification bell** icon.
2. **Search bar & Filter button:** `"Search by doctor name or specialty"` alongside a quick-filter icon.
3. **Categories:** Horizontal specialty chips (Neurology, Cardiology, Orthopedics, Dentistry, etc.) + **See All**.
4. **Personal Appointment Sections (returning signed-in patients only):**
   - **My Recent Visit** (with doctor details and **Book Now** shortcut) + **See All**
   - **Upcoming Appointment** (with doctor name, specialty, date, and time) + **See All**
5. **Top Doctors:** Cards showing doctor photo, name, specialty, star rating, consultation fee in **EGP**, and a **heart icon** (for signed-in patients) + **See All**.
6. **Ask a Doctor Banner:** `"Have a medical question? Ask a doctor anonymously for free and get a response within 24 hours"` with an **Ask now** button.
7. **Medical Articles:** Article cards with cover image, title, and `"Read more"` + **See All** → **Medical Articles** list → **Article Detail** screen.

### Business Rules
- **Cairo local greeting:** The time-of-day greeting reflects Cairo local time (`Africa/Cairo`). Guests see a generic greeting without a name.
- **Clean personal sections:** Guests and signed-in patients with no upcoming or past visits do not see empty appointment placeholders—those sections are omitted completely.
- **Only active, verified doctors:** Unverified doctors or inactive doctor-clinic listings never appear anywhere on Home.
- **Consistent clinic-based pricing:** Because a doctor can practice at multiple clinics with different fees, Home and Search cards display one consistent price per doctor in **EGP** according to one documented product rule (for example, the doctor's lowest active clinic fee or primary clinic fee), matching price sorting.
- **Consistent Top Doctors ranking:** Top Doctors are ranked by a clear, repeatable rule (combining rating and patient volume/activity) so refreshing the screen does not randomly shuffle doctors.
- **Favorite state:** For signed-in patients, each Top Doctor card accurately reflects whether they have already favorited that doctor. Guests do not see personalized favorite states.
- **Published articles only:** Only published medical articles appear in the Home teaser, Medical Articles list, and Article Detail views; draft or unpublished articles are hidden.
- **Responsive experience:** Home loads smoothly without noticeable delay as the catalog grows.

### Acceptance Criteria
- **Given** a returning signed-in patient with an upcoming appointment and a past visit, **When** they open Home, **Then** they see their personalized Cairo-time greeting, notification bell, Categories, My Recent Visit, Upcoming Appointment, Top Doctors, Ask a Doctor banner, and Medical Articles.
- **Given** a guest or a signed-in patient with no appointments, **When** they open Home, **Then** Upcoming Appointment and My Recent Visit are absent rather than shown as empty boxes.
- **Given** a guest opens Home, **When** Top Doctors render, **Then** no personal favorite states or another user's details appear.
- **Given** a signed-in patient who favorited a doctor in Top Doctors, **When** they open Home, **Then** that doctor's heart icon appears filled.
- **Given** a user refreshes Home twice in a row, **When** Top Doctors appear, **Then** the ordering remains consistent.
- **Given** an unverified doctor or an unpublished medical article exists, **When** Home or Medical Articles is opened, **Then** neither appears.
- **Given** a user taps "See All" on Medical Articles and selects an article, **When** the detail view opens, **Then** the full article content displays cleanly.

---

## CAT-2 — Search Suggestions & Search History

**Priority:** Highest · **Points:** 5 · **Labels:** `discovery,search,sprint-2`

### User Story
As a patient looking for care
I want a single search bar that understands both medical specialties and doctor names and remembers my recent searches
So that I can quickly find what I need even if I only know part of a name or specialty

### Business Context & User Flow
Tapping the Search bar opens the **Search** screen:
- **Before typing:** Shows **Select Specialty** chips + **See All**, and **Search History** listing the user's recent search terms (such as `"Ahmed Khaled"`, `"Sara Mahmoud"`, `"Cardiology"`, `"Pediatrics"`, `"Orthopedics"`), each with an individual **`×`** button to remove it.
- **While typing:** Live suggestions appear **grouped and labeled by type** — for example typing `"Den"` displays `"Dentistry — Speciality"`, `"Dental Procedures — Speciality"`, followed by `"Sara Mahmoud — Doctor"`, `"Kareem Ahmed — Doctor"`.
- Tapping a suggestion, tapping a history item, or submitting the search opens **Search Result** (CAT-3).

### Business Rules
- **Unified search across two types:** One input matches both **Specialities** and **Doctors**, clearly labeled with their type.
- **Grouping & ordering:** Matching **Specialities** appear before **Doctors**, ordered from closest match to looser match in a repeatable order.
- **Forgiving partial matching:** Matching is case-insensitive and works on any part of a specialty or doctor name (for example, typing `"mahmoud"` finds `"Sara Mahmoud"`). Only active, verified doctors appear.
- **Minimum query handling:** Empty or single-character inputs follow a consistent documented behavior (either not suggesting yet or returning clean results without errors).
- **Personal & guest history:** Searches are remembered per signed-in patient or per guest device (and transferred when a guest signs up or signs in per AUTH-5).
- **Deduplicated & newest first:** Searching the same term again moves it to the top of Search History without creating duplicate entries, capped to recent items.
- **Individual & full removal:** Users can delete a single search term using its **`×`** button or clear their entire Search History; removed items do not reappear after restarting the app.
- **Strict privacy:** One user's Search History is never visible to another user and never affects another user's suggestions.

### Acceptance Criteria
- **Given** the user types `"Den"` in the Search bar, **When** live suggestions appear, **Then** matching specialties (labeled `Speciality`) are listed before matching doctors (labeled `Doctor`).
- **Given** the user types `"mahmoud"` in lowercase, **When** suggestions appear, **Then** `"Sara Mahmoud — Doctor"` is included.
- **Given** a query that matches no specialty or doctor, **When** suggestions load, **Then** a clean empty state appears without any error.
- **Given** a signed-in patient or guest submits a search, **When** they return to the Search screen, **Then** that term appears at the top of Search History; searching the same term again moves it to the top without duplicating it.
- **Given** a user taps the `×` button next to one item in Search History, **When** removed, **Then** only that item disappears and stays gone after restarting the app.
- **Given** a user clears their entire Search History, **When** they reopen Search, **Then** Search History is empty.
- **Given** user A has search history, **When** user B opens Search, **Then** none of user A's searches appear.

---

## CAT-3 — Search Results, Sorting & Empty State

**Priority:** Highest · **Points:** 5 · **Labels:** `discovery,search,sorting,sprint-2`

### User Story
As a patient reviewing search results
I want to see matching doctors clearly and re-order them by recommendation or price
So that I can compare options and pick the right doctor

### Business Context & User Flow
From **Search**, tapping a **Category chip** on Home, or tapping **See All**, the user reaches **Search Result**:
- Displays the active query chip, **Filter** button, **Sort** button, horizontal **Select Specialty** strip with **See All**, and doctor cards showing photo, name, specialty, star rating, and consultation fee in **EGP**.
- Tapping **Sort** opens a bottom sheet with a **Reset** action and three mutually exclusive choices:
  1. **Most Recommended** (default)
  2. **Price Low To High**
  3. **Price High to Low**
- When no doctors match, the **Empty Search** screen appears (`"No results found! Try adjusting your search to find what you are looking for"`) while keeping **Filter**, **Sort**, and **Select Specialty** visible and interactive.

### Business Rules
- **One unified results experience:** Entering via typed search, autocomplete suggestion, Category chip, or Top Doctors "See All" behaves consistently.
- **Clear sorting rules:**
  - **Most Recommended (default):** Defined by a documented ranking rule (e.g., combining rating and patient volume/availability).
  - **Price Low To High / Price High to Low:** Ordered by the exact consultation fee displayed on the doctor's card (CAT-1).
- **Stable, repeatable paging:** Doctors with identical fees or ratings always maintain a consistent tie-breaker order so scrolling across pages never skips or duplicates a doctor.
- **Only bookable doctors:** Unverified or deactivated doctors never appear in results.
- **Recoverable empty state:** Zero matching doctors is a normal state showing the designed empty message while allowing the patient to adjust filters, sorting, or specialties without starting over.

### Acceptance Criteria
- **Given** a search or category selection matching multiple doctors, **When** Search Result loads, **Then** each card displays the doctor's photo, name, specialty, rating, and consultation fee in EGP across clean pages.
- **Given** the user chooses "Price Low To High", **When** results load, **Then** doctors are ordered from lowest displayed fee to highest; "Price High to Low" orders them highest to lowest; tapping "Reset" returns to Most Recommended.
- **Given** multiple doctors share the same fee or rating, **When** the user scrolls through all pages, **Then** no doctor appears twice and no matching doctor is skipped.
- **Given** a query or filter set matching no doctors, **When** results load, **Then** the `"No results found!"` state appears with Filter, Sort, and Select Specialty still usable.
- **Given** a deactivated doctor matches the searched name, **When** results load, **Then** that doctor does not appear.

---

## CAT-4 — Filter Doctors Across Nine Criteria

**Priority:** Highest · **Points:** 8 · **Labels:** `discovery,filters,availability,sprint-2`

### User Story
As a patient with specific preferences and schedule constraints
I want to filter doctors by gender, availability, clinic type, title, location, specialty, price, and rating
So that every doctor in my results matches what I actually want and can book

### Business Context & User Flow
From **Home** or **Search Result**, tapping **Filter** opens the **Filter** screen with nine controls from top to bottom:
1. **Doctor Gender** (multi-select): `Male`, `Female`
2. **Availability** (multi-select): `Any Day`, `Today`, `Tomorrow`
3. **Place** (multi-select): `Clinic`, `Center`, `Hospital`
4. **Title** (multi-select): `Professor`, `Consultant`, `Specialist`
5. **Governorate** (dropdown)
6. **City** (dropdown — scoped to selected Governorate)
7. **Specialty** (dropdown)
8. **Price range**: `Min` / `Max` inputs and slider from **0 EGP** to **1000 EGP**
9. **Rating** (single-select): `All`, `1 star`, `2 stars`, `3 stars`, `4 stars`, `5 stars`

Footer actions: **Cancel** (discards changes) and **Apply** (returns to Search Result with filters applied).

### Business Rules
- **Unselected means unrestricted:** Leaving all checkboxes in a group unchecked applies no filter for that dimension. Checking both `Male` and `Female` is equivalent to checking neither.
- **Genuine real-time availability:** Filtering by **Today** or **Tomorrow** (evaluated in Cairo time, `Africa/Cairo`) includes **only** doctors who actually have at least one unbooked future slot during that day—not a static flag.
- **Location consistency:** Selecting a City that does not belong to the chosen Governorate is rejected with clear validation feedback rather than silently ignored.
- **Open-ended max price:** `Min` cannot exceed `Max`, and prices cannot be negative. Setting `Max` to **1000 EGP** means **"1000 EGP and above"**, so doctors charging 1200 or 1500 EGP remain included.
- **Minimum rating threshold:** Selecting a star rating (e.g., 3 stars) means **3.0 and above**.
- **Composable & persistent:** All 9 filters work seamlessly together with Search queries, Sorting, and Pagination, and remain active when the user opens a doctor's profile and navigates back.
- **Input validation:** Any invalid filter value produces a clear validation message naming the problematic field.

### Acceptance Criteria
- **Given** no checkboxes are selected in a group (or both Male and Female are selected), **When** filters are applied, **Then** that group does not restrict results.
- **Given** "Today" or "Tomorrow" is selected, **When** results load, **Then** doctors whose slots for that Cairo-time day are completely booked (or in the past) are excluded.
- **Given** "3 stars" is selected under Rating, **When** results load, **Then** every returned doctor has a rating of 3.0 or higher.
- **Given** Price range Max is set to 1000 EGP, **When** results load, **Then** doctors charging 1000 EGP or more (such as 1500 EGP) remain included.
- **Given** Min price exceeds Max price, or a City does not belong to the selected Governorate, **When** applied, **Then** a clear field-level validation error is shown.
- **Given** multiple filters, a search term, and a sort option are active, **When** the user opens a doctor profile and returns to results, **Then** all active filters, sort order, and paging remain intact without duplicates.
- **Given** a filter combination with zero matches, **When** applied, **Then** the empty state displays and the user can immediately adjust filters without restarting.

---

## CAT-5 — Favorite & Unfavorite a Doctor

**Priority:** Medium · **Points:** 3 · **Labels:** `discovery,favorites,sprint-2`

### User Story
As a signed-in patient
I want to save doctors I like as favorites
So that I can easily revisit them later

### Business Context & User Flow
Every doctor card (on **Home**, **Search Result**, and **Doctor Profile**) includes a **heart icon**.
- A **signed-in patient** taps the empty heart → the doctor is saved to Favorites, the heart turns filled everywhere that doctor appears, and an in-app notification is created (`"Dr. [Name] has been added to favorite"`). Tapping a filled heart removes the doctor from Favorites.
- A **guest** taps the heart → they are prompted to sign in or sign up (AUTH-1).

### Business Rules
- **Signed-in patients only:** Guests cannot save favorites and are directed to sign in.
- **Consistent across all screens:** Favorite status stays synchronized across Home, Search Result, and Doctor Profile.
- **Consistent actions:** Favoriting an already-favorited doctor leaves a single favorite (never duplicates); unfavoriting a doctor not in favorites succeeds cleanly without an error.
- **In-app notification:** Adding a doctor to favorites creates a corresponding notification in the patient's Notifications inbox without delaying the tap response.
- **Private per patient:** Each patient's favorites list is strictly private to them.

### Acceptance Criteria
- **Given** a signed-in patient, **When** they tap the heart on a doctor card, **Then** the doctor is saved as a favorite, the heart shows as filled across Home, Search Result, and Doctor Profile, and a favorite notification appears in their inbox.
- **Given** a signed-in patient taps the heart on an already-favorited doctor, **When** they unfavorite them, **Then** the heart returns to unfilled across all screens.
- **Given** a guest taps the heart icon, **When** they attempt to favorite a doctor, **Then** the action is blocked and they are prompted to sign in.
- **Given** user A favorites a doctor, **When** user B views that doctor or their own favorites, **Then** user A's favorite does not affect user B.

---

## Out of Scope for Sprint 2
- Map View (removed from scope).
- Doctor Profile schedule selection, booking, holds, payments, and cancellations (Sprint 3).
- Writing or submitting doctor reviews (ratings and reviews are read-only).
- Full Notifications Inbox screen (Sprint 4; favorite notifications appear there once built).
- Ask AI and Ask a Doctor (Sprint 4).
