# Task 3 — Integration Architecture

## System Overview (320 words)

The OrthoNow lead pipeline connects five systems in sequence: the **Landing Page**, a **Backend API**, **HubSpot CRM**, the **Karix WhatsApp API**, and **GA4/Google Ads**. When a patient submits the consultation form, the browser sends a JSON payload over HTTPS to a backend API endpoint (`POST /api/v1/leads`), rather than writing to HubSpot directly — this keeps CRM credentials off the client and gives us one place to enforce validation, deduplication, and retry logic.

The backend authenticates to HubSpot using a **private app access token** (OAuth 2.0-style Bearer token, scoped to `crm.objects.contacts.read/write`) stored server-side as an environment secret, never exposed to the browser. Because the form collects **phone, not email**, the backend first performs a **Search API** call against HubSpot's `/crm/v3/objects/contacts/search` endpoint filtering on the `phone` property. If a matching contact exists, it issues a `PATCH` to update that contact's record (new symptom/specialty interest, latest clinic preference, updated lead source) rather than creating a duplicate. If no match exists, it issues a `POST` to create a new contact, and simultaneously creates an associated **Deal** object in the "New Lead" pipeline stage, tagged with clinic location and specialty.

Once the HubSpot write succeeds, the backend enqueues a WhatsApp confirmation job onto an internal message queue, which a worker consumes and sends via the **Karix WhatsApp Business API**, using a pre-approved template message (required for business-initiated WhatsApp conversations) containing the patient's name, clinic, and next steps.

In parallel, the backend returns a success response to the frontend, which is what triggers the `booking_completed`/`consultation_form_submitted` dataLayer push — meaning **GA4 only records a conversion once HubSpot has actually stored the lead**, keeping analytics and CRM numbers reconciled. GA4's Measurement Protocol is also called server-side as a secondary, more reliable signal, and once a Key Event is confirmed in GA4, it is automatically importable into **Google Ads** as an offline-strength conversion signal for Smart Bidding, closing the loop from ad click to CRM-verified lead.

---

## Full Data Flow

```
Landing Page (Browser)
   │  HTTPS POST /api/v1/leads  { patient_name, phone, clinic_preference, specialty, utm_* }
   ▼
Backend API (Node.js/Express or equivalent)
   │  1. Validate payload (server-side, mirrors client-side validation)
   │  2. Search HubSpot Contact by phone
   │  3. Create or Update Contact + Deal
   │  4. Enqueue WhatsApp confirmation job
   │  5. Fire GA4 Measurement Protocol event (server-side)
   │  6. Return 200 OK with booking_id
   ▼
HubSpot CRM ───────────────► Contact + Deal record created/updated
   │
   ▼
Message Queue (e.g., SQS/BullMQ) ──► Karix WhatsApp API ──► Patient receives confirmation (SLA: 2 min)
   │
   ▼
GA4 (via gtag/dataLayer client-side AND Measurement Protocol server-side)
   │
   ▼
Google Ads (Key Event imported as Conversion, used for Smart Bidding)
```

---

## Authentication Summary

| System | Auth Method | Notes |
|---|---|---|
| Frontend → Backend API | HTTPS + CORS allow-list + CSRF token | No credentials exposed client-side |
| Backend → HubSpot | Private App OAuth Bearer Token | Stored as server env secret; scoped to minimum required permissions |
| Backend → Karix WhatsApp | API Key + Secret (HMAC-signed requests) | Stored as server env secret; template messages pre-approved by Meta/WhatsApp |
| Backend → GA4 | Measurement Protocol API Secret + Measurement ID | Server-side hit, independent of client-side GTM, used as a reconciliation source |
| GA4 → Google Ads | Native GA4-Google Ads account link (no separate credential) | Configured once in GA4 Admin → Product Links |

---

## Why Search-Before-Create Is Necessary (HubSpot + Phone-Only Data)

HubSpot's default contact deduplication logic is built around **email address** as the unique identifier — it is the property HubSpot indexes for automatic dedup on import and form submission. OrthoNow's booking flow deliberately **does not collect email** (reducing friction for a mobile-first, phone-first Indian audience), which means HubSpot's built-in dedup safety net does not apply here.

Without an explicit search step, every form submission — including a patient re-booking, rescheduling, or simply re-submitting after a network blip — would create a **new, duplicate Contact** record, since HubSpot's default contact-creation API does not reject a duplicate phone number the way it would a duplicate email.

**The required approach:**

1. **Search first.** Before writing anything, call `POST /crm/v3/objects/contacts/search` with a filter: `{"propertyName": "phone", "operator": "EQ", "value": "<normalized_phone>"}`. Phone numbers are normalized to E.164 format (`+91XXXXXXXXXX`) before comparison, since raw user input may include spaces, dashes, or a missing country code — an un-normalized string match would silently fail to find real duplicates.
2. **If found → Update.** `PATCH /crm/v3/objects/contacts/{id}` with the latest `clinic_preference`, `specialty`, `lead_source`, and a note/timeline entry logging the new inquiry — preserving one contact record per patient across multiple bookings, which is essential for the clinic's ability to see a patient's full history.
3. **If not found → Create.** `POST /crm/v3/objects/contacts` with `phone` set as a required, indexed custom property (configured in HubSpot as the effective unique key for this business), plus a newly associated Deal.

This approach is necessary because **CRM data integrity directly affects clinical operations**, not just marketing reporting — a duplicated patient record risks a coordinator calling the same patient twice, missing appointment history, or worse, splitting a patient's medical inquiry history across two disconnected records.

---

## Biggest Failure Point & Fallback Design

**The biggest single point of failure is the synchronous chain: Backend → HubSpot → Karix**, because it depends on three separate third-party services (HubSpot API, message queue infrastructure, Karix WhatsApp API) all being available and fast, and any one of them can degrade independently:

- **API downtime** — HubSpot or Karix returning 5xx errors or timing out.
- **Rate limiting** — HubSpot enforces per-second and daily API call limits (429 responses); a traffic spike (e.g., a TV ad airing) could exceed them.
- **Queue delays** — a backed-up message queue during high load delays WhatsApp sends past the SLA.
- **CRM failures** — malformed payloads, schema/property mismatches, or auth token expiry silently failing writes.

### Fallback Design

```
Backend API
   │
   ├─► Attempt HubSpot write
   │     ├─ Success → continue
   │     └─ Failure → Retry Queue (exponential backoff: 1s, 5s, 30s, 2m, 10m — max 5 attempts)
   │                     ├─ Success on retry → continue
   │                     └─ All retries exhausted → Dead Letter Queue (DLQ)
   │
   ├─► Attempt Karix WhatsApp send
   │     ├─ Success → mark job complete, log latency
   │     └─ Failure → Retry Queue (max 3 attempts within the 2-minute SLA window)
   │                     └─ All retries exhausted → DLQ + fallback SMS via secondary provider
   │
   └─► DLQ entries → trigger PagerDuty/Slack alert → on-call engineer + clinic coordinator
                       notified to manually follow up with the patient
```

- **Retry Queue**: every outbound call to HubSpot or Karix is wrapped in a retry policy with exponential backoff and jitter, so transient failures (a momentary 503, a network blip) self-heal without human intervention or patient impact.
- **Dead Letter Queue (DLQ)**: after retries are exhausted, the failed job is moved to a DLQ rather than silently dropped. Nothing is ever lost — every DLQ entry is a lead that still needs a human response, and clinic coordinators have a dashboard view of open DLQ items to manually call/WhatsApp the patient directly if automation fails.
- **Logging**: every attempt (success or failure), including HubSpot's response body, HTTP status, and latency, is written to structured logs (e.g., JSON logs shipped to a service like Datadog/CloudWatch) with a correlation ID tying the lead's `booking_id` across the API, queue, HubSpot, and Karix touchpoints — essential for tracing "where did this specific patient's lead get stuck."
- **Monitoring & Alerting**: dashboards track (a) HubSpot API error rate, (b) Karix API error rate, (c) queue depth/age of oldest unprocessed message, (d) DLQ item count. Alerts fire to Slack/PagerDuty when error rate exceeds 2% over 5 minutes, or when any WhatsApp job exceeds 90 seconds unsent (a warning threshold ahead of the 2-minute hard SLA).

---

## WhatsApp SLA: Message Must Send Within 2 Minutes

**Possible failure modes against the SLA:**
- Karix API latency spikes or an outright outage.
- Message queue backlog during a traffic surge, delaying job pickup.
- WhatsApp template message rejected (e.g., approval revoked, variable mismatch) requiring a fallback path.
- Backend-to-HubSpot step itself taking too long, delaying the point at which the WhatsApp job is even enqueued.

**Monitoring strategy:**

| Layer | What's Monitored | Tooling Pattern |
|---|---|---|
| Latency monitoring | End-to-end time from `booking_completed` to WhatsApp-delivered webhook receipt, per lead | Custom metric emitted at each pipeline stage, aggregated as a p50/p95/p99 latency histogram |
| API health checks | Synthetic health-check pings to HubSpot and Karix endpoints every 60s, independent of real traffic | Uptime monitoring (e.g., a lightweight cron-based health check hitting a `/status` or lightweight authenticated GET) |
| Queue monitoring | Queue depth and age-of-oldest-message, sampled continuously | Native queue metrics (e.g., SQS `ApproximateAgeOfOldestMessage`) piped to a dashboard |
| Alerts | Any single message approaching 90s unsent (soft warning) or exceeding 120s (SLA breach) | Real-time alert to on-call Slack channel + auto-logged as an SLA-breach incident for weekly review |

A weekly SLA compliance report is generated from these logs (percentage of WhatsApp confirmations sent within 2 minutes), giving the operations team a concrete number to hold the integration accountable to, rather than relying on anecdotal patient complaints.
