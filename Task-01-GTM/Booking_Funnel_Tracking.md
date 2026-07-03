# Booking Funnel Tracking — 3-Step Appointment Form

## 1. The Core Problem

Google Tag Manager has **no native ability to detect logical steps inside a JavaScript-driven multi-step form**. GTM can only see two kinds of things happening in the browser: **DOM events** (clicks, form submits, page loads) and **`dataLayer` pushes**. A multi-step form built with client-side JavaScript (React state, vanilla JS step toggling, etc.) does not trigger a real page load or a native form `submit` event between steps — it just shows/hides a `<div>`. GTM's "Form Submission" trigger will only fire once, on the *final* HTML `<form>` submit, and tells us nothing about which step the user reached, what they selected, or where they dropped off.

**This means step-level tracking must be deliberately engineered by the frontend developer.** It is not something a tag manager or analyst can add after the fact without code changes.

## 2. Division of Responsibility

| Role | Responsibility |
|---|---|
| **Frontend Developer** | Pushes a structured `dataLayer.push()` object to the browser's `dataLayer` array at the exact moment each step is completed (i.e., when the user clicks "Next" and client-side validation passes for that step). Owns the accuracy of field values (`clinic_location`, `specialty`, `step_number`, etc.) and ensures the push happens *before* the DOM transitions to the next step, not after. Also responsible for firing `booking_completed` only after a **successful API response** (HTTP 200) from the backend — not merely on button click — and firing `booking_failed` on any non-2xx response or network error. |
| **GTM (Analytics Engineer)** | Configures Custom Event triggers that listen for each named `event` key (`booking_step_complete`, `booking_completed`, `booking_failed`, `booking_validation_error`, `booking_abandoned`). Creates Data Layer Variables to read the parameters out of each push. Maps those variables into GA4 Event tags. Never invents step logic — GTM is a passive listener, not the source of truth. |
| **GA4 (Reporting)** | Receives the mapped events and event parameters. Aggregates them into a Funnel Exploration to visualize step-by-step drop-off. Provides the audience-building layer (e.g., "Abandoned Bookers": users who fired `booking_step_complete` step 1 or 2 but never fired `booking_completed`). Marks `booking_completed` as a **Key Event** (GA4's term for conversion) so it flows into Google Ads. |

---

## 3. dataLayer Payloads (Actual JSON, Fired by Frontend)

All pushes assume `window.dataLayer = window.dataLayer || [];` has already run in `<head>`.

### Step 1 — Location & Specialty Selected

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain"
}
```

### Step 2 — Preferred Date & Time Selected

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "datetime_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-08",
  "preferred_time": "11:30 AM"
}
```

### Step 3 — Contact Details Entered

```json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "contact_details_entered",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "has_name": true,
  "has_phone": true
}
```

> Note: raw `patient_name` and `phone` are **not** included in this push (see PII Handling Note in `GTM_Event_Schema.md`). They are captured separately by the frontend and sent directly to the backend API over HTTPS, bypassing the dataLayer entirely, so they never pass through GTM/GA4.

### Booking Completed

```json
{
  "event": "booking_completed",
  "booking_id": "ON-20260701-00417",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain",
  "lead_source": "organic",
  "preferred_date": "2026-07-08",
  "preferred_time": "11:30 AM",
  "total_steps_completed": 3,
  "time_to_complete_seconds": 94
}
```

### Booking Failed (Backend/API Error)

```json
{
  "event": "booking_failed",
  "step_number": 3,
  "step_name": "contact_details_entered",
  "error_type": "api_error",
  "error_message": "Backend returned HTTP 500 while creating appointment",
  "clinic_location": "Indiranagar"
}
```

### Booking Validation Error (Client-Side)

```json
{
  "event": "booking_validation_error",
  "step_number": 3,
  "step_name": "contact_details_entered",
  "error_field": "phone",
  "error_type": "invalid_format",
  "error_message": "Phone number must be 10 digits"
}
```

### Form Abandoned

```json
{
  "event": "booking_abandoned",
  "last_step_completed": 2,
  "last_step_name": "datetime_selected",
  "time_on_form_seconds": 61,
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain"
}
```

> **Implementation detail:** `booking_abandoned` is fired from a `visibilitychange`/`pagehide` listener with a guard flag (`bookingCompleted = false`) so it never fires after a successful `booking_completed` push. A `navigator.sendBeacon()`-backed dataLayer push (or GTM's automatic use of `sendBeacon` for exit-triggered tags) ensures the event is not lost when the tab closes.

---

## 4. GTM Configuration Detail

### 4.1 Custom Event Triggers
Each event above gets its own **Custom Event** trigger in GTM (Trigger Type: *Custom Event*), matching the exact `event` string. For `booking_step_complete`, a single trigger fires for all three steps; the **GA4 Event tag** then reads `step_number` via a Data Layer Variable and appends it as an event parameter — this avoids creating three near-duplicate triggers and keeps the tag count low.

### 4.2 Data Layer Variables
Each JSON key above (`clinic_location`, `specialty`, `step_number`, `step_name`, `preferred_date`, `preferred_time`, `booking_id`, `lead_source`, `error_field`, `error_type`, `last_step_completed`, `time_on_form_seconds`) is registered as a **Data Layer Variable (v2)** in GTM's Variables section, with the Data Layer Variable Name matching the JSON key exactly.

### 4.3 Custom Dimensions (GA4 Side)
Once the GA4 Event tags send these parameters, each must be registered as a **Custom Definition → Custom Dimension** in GA4 Admin (Event scope) before it can be used in Explorations, Free-Form reports, or Funnel building. See the full list in `GTM_Event_Schema.md`, Section 1.

---

## 5. GA4 Funnel Exploration Setup

**Path:** GA4 → Explore → Funnel Exploration

**Steps configured:**

| Step | Condition |
|---|---|
| 1. Location & Specialty Selected | `event_name` = `booking_step_complete` AND `step_number` = 1 |
| 2. Date & Time Selected | `event_name` = `booking_step_complete` AND `step_number` = 2 |
| 3. Contact Details Entered | `event_name` = `booking_step_complete` AND `step_number` = 3 |
| 4. Booking Completed | `event_name` = `booking_completed` |

**Settings:**
- **Open funnel** (do not require step 1 to be the first-ever event in session — patients may re-enter after browsing clinic pages)
- **Elapsed time** enabled, to see how long users take between steps
- **Breakdown dimension:** `clinic_location` — reveals whether specific clinics have disproportionate drop-off (e.g., a clinic whose calendar frequently shows no slots)
- **Secondary breakdown:** `specialty` — reveals whether "Back Pain" bookers abandon at a different rate than "Knee Pain" bookers

### Drop-off Visualization
GA4's funnel chart natively renders a **horizontal bar/funnel visualization with percentage retained and percentage dropped at each step transition**, plus a "Trend over time" tab that plots step-completion rate by day/week — critical for noticing whether a form deployment regressed conversion.

To supplement this, a **Free-Form Exploration** is built with `step_name` and `error_field` as dimensions and event count as the metric, filtered to `booking_validation_error`, so the CRO/UX team can see exactly *which field* causes the most validation friction — this is invisible in the standard funnel view since validation errors don't represent a funnel step, they represent friction within a step.

---

## 6. Why This Design Avoids Common Mistakes

1. **No reliance on GTM's native "Form Submission" trigger** for step tracking — it cannot see intermediate steps in a JS-driven form.
2. **`booking_completed` is fired only after backend confirmation**, not on button click, so GA4 conversion counts match actual appointments created in HubSpot — avoiding the classic "GA4 says 500 conversions, CRM says 300" discrepancy.
3. **Validation errors and API errors are tracked as separate events** (`booking_validation_error` vs `booking_failed`) because they have different owners: validation errors are a UX/copy problem, API errors are an engineering/infrastructure problem.
4. **PII never enters the dataLayer**, keeping the implementation GA4 ToS-compliant without needing server-side GTM for this specific flow (though server-side GTM is recommended long-term — see Task 3).
