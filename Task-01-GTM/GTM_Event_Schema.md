# GTM Event Tracking Schema — OrthoNow Website

**Author:** Senior GTM/GA4 Analytics Engineer
**Scope:** Full-site event tracking implementation covering the appointment booking funnel, call/WhatsApp conversion points, content engagement, and lead-generation assets.
**Container Type:** Google Tag Manager (Web) → GA4 Configuration Tag → GA4 Property
**Naming Convention:** `snake_case`, verb-agnostic, GA4-recommended event naming (no spaces, no GA4-reserved prefixes such as `google_`, `ga_`, `firebase_`).

---

## 1. Custom Dimensions to Register in GA4 (Admin → Custom Definitions)

These are the event-scoped custom dimensions that must be registered against the event parameters below before they will appear in GA4 Explorations/Reports.

| Custom Dimension Name | Scope | Parameter Key | Used By Events |
|---|---|---|---|
| Clinic Location | Event | `clinic_location` | booking_step_complete, booking_completed, call_click, whatsapp_click, clinic_page_view |
| Specialty / Condition | Event | `specialty` | booking_step_complete, booking_completed, blog_article_view |
| Booking Step Number | Event | `step_number` | booking_step_complete |
| Booking Step Name | Event | `step_name` | booking_step_complete |
| Lead Source | Event | `lead_source` | consultation_form_submitted, booking_completed |
| Form Validation Error | Event | `error_field` | booking_validation_error |
| Scroll Depth Threshold | Event | `percent_scrolled` | scroll_depth |
| CTA Location | Event | `cta_location` | call_click, whatsapp_click, book_now_click |
| Content Category | Event | `content_category` | blog_article_view, guide_download |
| File Name | Event | `file_name` | guide_download |

> **Note:** GA4 auto-collects `page_location`, `page_title`, `page_referrer`; these are not re-declared as custom dimensions since they are already default-collected and available in reports without additional configuration.

---

## 2. Master Event Schema

| Event Name | Event Description | GTM Trigger Type | Trigger Condition | Variables Used | Event Parameters (min. 3) | GA4 Event Name | GA4 Report | Audience Used | Conversion (Y/N) | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| **Booking Step 1 Complete** | User selects clinic location + specialty on Step 1 of the booking form | Custom Event | `event` equals `booking_step_complete` AND `step_number` equals `1` | DLV - clinic_location, DLV - specialty, DLV - step_name | `step_number`, `step_name`, `clinic_location`, `specialty` | `booking_step_complete` | Engagement report / Funnel Exploration | Booking Starters | No | First micro-conversion in the funnel; used as funnel entry point |
| **Booking Step 2 Complete** | User enters preferred date/time on Step 2 | Custom Event | `event` equals `booking_step_complete` AND `step_number` equals `2` | DLV - preferred_date, DLV - preferred_time, DLV - step_name | `step_number`, `step_name`, `preferred_date`, `preferred_time` | `booking_step_complete` | Funnel Exploration | Booking Starters | No | Same GA4 event name, disambiguated by `step_number` parameter |
| **Booking Step 3 Complete** | User enters personal/contact details on Step 3 (name, phone) | Custom Event | `event` equals `booking_step_complete` AND `step_number` equals `3` | DLV - patient_name, DLV - phone, DLV - step_name | `step_number`, `step_name`, `has_phone`, `has_name` | `booking_step_complete` | Funnel Exploration | Booking Starters | No | Do **not** send raw PII (name/phone) as GA4 event parameters — see PII note below |
| **Booking Completed** | Booking form successfully submitted and confirmed by backend | Custom Event | `event` equals `booking_completed` | DLV - clinic_location, DLV - specialty, DLV - booking_id | `booking_id`, `clinic_location`, `specialty`, `lead_source` | `booking_completed` | Conversions report | Converted Leads | **Yes** | Primary macro-conversion; mark as Key Event in GA4 Admin |
| **Booking Failed** | Backend/API returns an error after form submission (server/API failure, not validation) | Custom Event | `event` equals `booking_failed` | DLV - error_type, DLV - step_name | `error_type`, `error_message`, `step_number` | `booking_failed` | Custom Exploration | N/A | No | Critical for diagnosing lead-loss caused by backend/API issues |
| **Booking Validation Error** | Front-end field validation fails (invalid phone, empty required field, etc.) | Custom Event | `event` equals `booking_validation_error` | DLV - error_field, DLV - step_name | `error_field`, `error_type`, `step_number` | `booking_validation_error` | Custom Exploration | N/A | No | Helps UX team identify friction fields in the form |
| **Booking Abandoned** | User leaves the page/tab after starting Step 1 but before `booking_completed`, detected via `beforeunload`/visibility change with a timeout | Custom Event | `event` equals `booking_abandoned` | DLV - last_step_completed, DLV - time_on_form | `last_step_completed`, `time_on_form_seconds`, `clinic_location` | `booking_abandoned` | Custom Exploration | Abandoned Bookers | No | Fired via `visibilitychange`/`pagehide`; used to build remarketing audience |
| **Call Now Click** | User clicks any "Call Now" / click-to-call button or tel: link | Click - Just Links | Click URL contains `tel:` OR Click Classes contains `call-now-btn` | Click URL, Click Classes, DLV - cta_location | `cta_location`, `clinic_location`, `phone_number_masked` | `call_click` | Conversions report | Call Intenders | **Yes** (secondary) | Mark as Key Event; consider offline call-tracking integration for true call conversion |
| **WhatsApp Widget Click** | User clicks the floating WhatsApp widget or any WhatsApp CTA | Click - Just Links | Click URL contains `wa.me` OR `api.whatsapp.com` | Click URL, DLV - cta_location | `cta_location`, `clinic_location`, `page_path` | `whatsapp_click` | Conversions report | WhatsApp Intenders | **Yes** (secondary) | High-intent signal; feeds into Karix WhatsApp automation (see Task 3) |
| **Patient Guide Download** | User downloads the PDF Patient Guide | Click - Just Links | Click URL contains `.pdf` AND Click URL contains `patient-guide` | Click URL, DLV - file_name | `file_name`, `content_category`, `link_url` | `guide_download` (maps to GA4 recommended `file_download`) | Engagement / Conversions | Guide Downloaders | **Yes** (secondary) | GTM's built-in "File Downloads" trigger auto-fires `file_download`; this is layered with a custom event for clean naming |
| **Clinic Location Page View** | User views any `/clinics/{location}` page | Page View / History Change | Page Path matches RegEx `^/clinics/` | DLV - clinic_location, Page Path | `clinic_location`, `page_path`, `page_title` | `clinic_page_view` | Engagement report | Location Researchers | No | Feeds the "clinic locator" engagement funnel |
| **Blog Article View** | User views any `/blog/{slug}` article page | Page View / History Change | Page Path matches RegEx `^/blog/` | DLV - content_category, Page Path | `content_category`, `article_title`, `author` | `blog_article_view` | Engagement report | Content Readers | No | `content_category` derived from CMS taxonomy (e.g., "Knee Pain", "Back Pain") |
| **Scroll Depth** | User scrolls to 25/50/75/90% of page height | Scroll Depth (built-in GTM trigger) | Vertical Scroll Depths: 25, 50, 75, 90 | Scroll Depth Threshold, Page Path | `percent_scrolled`, `page_path`, `page_title` | `scroll` (GA4 auto-event, enhanced with custom parameter) | Engagement report | Engaged Readers | No | Use GTM's native Scroll Depth trigger; GA4 already auto-tracks 90% via Enhanced Measurement, this extends granularity |
| **Video Engagement** | User plays/completes an embedded doctor-testimonial or procedure-explainer video | YouTube Video (built-in) | Trigger fires on Start, 25%, 50%, 75%, Complete | Video Percent, Video Title | `video_title`, `video_percent`, `video_provider` | `video_progress` | Engagement report | Video Engagers | No | Requires "Enable video tracking" checked in GTM's built-in variables |
| **CTA Book Now Click** | User clicks any primary "Book Appointment" CTA button (hero, sticky bar, nav) | Click - All Elements | Click Classes contains `book-now-btn` | Click Text, DLV - cta_location | `cta_location`, `button_text`, `page_path` | `book_now_click` | Engagement report | Booking Starters | No | Precedes `booking_step_complete`; useful for CTA A/B testing |
| **Outbound Link Click** | User clicks a link to an external domain (e.g., Google Maps, review platforms) | Click - Just Links | Click URL does not contain `orthonow.in` (or actual domain) | Click URL, Click Text | `link_url`, `link_domain`, `outbound` | `click` (GA4 Enhanced Measurement auto-event) | Engagement report | N/A | No | Covered by GA4 Enhanced Measurement if enabled; documented here for completeness |
| **Consultation Form Submitted (Landing Page)** | Lead form on the standalone landing page (Task 2) submitted successfully | Custom Event | `event` equals `consultation_form_submitted` | DLV - clinic_preference, DLV - lead_source | `lead_source`, `clinic_preference`, `form_location` | `consultation_form_submitted` | Conversions report | Landing Page Leads | **Yes** | Primary conversion for the paid-media landing page; see Task 2 for implementation |
| **Testimonial Interaction** | User expands/interacts with a patient testimonial carousel | Click - All Elements | Click Classes contains `testimonial-nav` | Click Text, DLV - testimonial_id | `testimonial_id`, `interaction_type`, `page_path` | `testimonial_interaction` | Engagement report | N/A | No | Micro-engagement signal for trust-section effectiveness |
| **Session Start (High Intent)** | User lands on site via a paid campaign with knee/back pain intent keywords | Custom Event / Page View | Page URL contains `utm_medium=cpc` | DLV - utm_source, DLV - utm_campaign | `utm_source`, `utm_campaign`, `utm_term` | `campaign_landing` | Acquisition report | Paid Traffic | No | Cross-referenced with GA4's native UTM auto-tagging; documented for QA purposes |

---

## 3. PII Handling Note (Compliance)

GA4's Terms of Service **prohibit sending Personally Identifiable Information** (name, phone number, email, full address) as event parameters or user properties. For `booking_step_complete` (Step 3) and `consultation_form_submitted`:

- The **raw** `patient_name` and `phone` values pushed to `dataLayer` are consumed by the **HubSpot integration** (server-side, via the backend API — see Task 3) and are **never mapped to a GA4 Event Parameter** inside GTM.
- Only **boolean/derived** signals (`has_phone: true`, `has_name: true`) or a **hashed** identifier are passed to GA4 where field-level confirmation is genuinely needed for funnel QA.
- A GTM **Custom JavaScript Variable** (`PII Stripper`) is used on the GA4 tag's parameter mapping to strip any field matching a phone/email RegEx before it reaches the GA4 hit.

---

## 4. GTM Trigger Inventory (Summary)

| Trigger Name | Type | Fires On |
|---|---|---|
| CE - Booking Step Complete | Custom Event | `booking_step_complete` |
| CE - Booking Completed | Custom Event | `booking_completed` |
| CE - Booking Failed | Custom Event | `booking_failed` |
| CE - Validation Error | Custom Event | `booking_validation_error` |
| CE - Booking Abandoned | Custom Event | `booking_abandoned` |
| CE - Consultation Form Submitted | Custom Event | `consultation_form_submitted` |
| Click - Call Now | Click - Just Links | URL contains `tel:` |
| Click - WhatsApp | Click - Just Links | URL contains `wa.me` |
| Click - PDF Guide | Click - Just Links | URL contains `.pdf` |
| PV - Clinic Pages | Page View | Path matches `^/clinics/` |
| PV - Blog Pages | Page View | Path matches `^/blog/` |
| Scroll - 25/50/75/90 | Scroll Depth | Native GTM trigger |
| YT - Video Engagement | YouTube Video | Native GTM trigger |
| Click - Book Now CTA | Click - All Elements | Class contains `book-now-btn` |

---

## 5. GA4 Variables Required in GTM

| Variable Name | Type | Data Layer Key |
|---|---|---|
| DLV - clinic_location | Data Layer Variable | `clinic_location` |
| DLV - specialty | Data Layer Variable | `specialty` |
| DLV - step_number | Data Layer Variable | `step_number` |
| DLV - step_name | Data Layer Variable | `step_name` |
| DLV - lead_source | Data Layer Variable | `lead_source` |
| DLV - clinic_preference | Data Layer Variable | `clinic_preference` |
| DLV - error_field | Data Layer Variable | `error_field` |
| DLV - error_type | Data Layer Variable | `error_type` |
| DLV - booking_id | Data Layer Variable | `booking_id` |
| DLV - cta_location | Data Layer Variable | `cta_location` |
| DLV - content_category | Data Layer Variable | `content_category` |
| DLV - file_name | Data Layer Variable | `file_name` |
| DLV - last_step_completed | Data Layer Variable | `last_step_completed` |
| DLV - time_on_form | Data Layer Variable | `time_on_form_seconds` |

---

*Continue to `Booking_Funnel_Tracking.md` for full JSON payloads and funnel exploration setup, and `Google_Ads_Conversion.md` for the conversion-import decision.*
