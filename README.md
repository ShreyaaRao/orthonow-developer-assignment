# OrthoNow Developer Assignment

A complete submission covering GTM/GA4 analytics architecture, a production-ready landing page, and a CRM/WhatsApp integration design for **OrthoNow**, a multi-clinic orthopedic care provider in Bengaluru.

This repository was built as a Senior Frontend Developer + GTM/GA4 Analytics Engineer + CRM Integration Engineer would approach a real production handoff: fully specified, no placeholders (aside from the one screenshot the brief explicitly allows), and structured for another engineer to pick up directly.

---

## Project Overview

| Task | What It Covers |
|---|---|
| **Task 1 — GTM Event Tracking Schema** | A full event-tracking specification for the OrthoNow website: the 3-step booking funnel, call/WhatsApp/PDF conversions, clinic and blog page views, scroll tracking, GA4 custom dimensions, funnel exploration setup, and the Google Ads conversion-import decision. |
| **Task 2 — Landing Page** | A single-file, dependency-free, mobile-first landing page targeting working professionals (28–50) in Bengaluru with knee/back pain, with a validated lead form, no-reload thank-you state, and GTM `dataLayer` integration on successful submission only. |
| **Task 3 — Integration Architecture** | The end-to-end system design connecting the landing page, a backend API, HubSpot CRM, the Karix WhatsApp API, and GA4/Google Ads — including the phone-based HubSpot dedup strategy, failure-mode analysis, retry/DLQ design, and WhatsApp SLA monitoring. |

---

## Folder Structure

```
orthonow-developer-assignment/
├── README.md                          ← you are here
├── LICENSE
├── .gitignore
├── Loom-Script.md                     ← walkthrough video script
│
├── Task-01-GTM/
│   ├── GTM_Event_Schema.md            ← master event table + custom dimensions
│   ├── Booking_Funnel_Tracking.md     ← dataLayer JSON + funnel exploration setup
│   └── Google_Ads_Conversion.md       ← conversion selection & rationale
│
├── Task-02-Landing-Page/
│   ├── index.html                     ← complete landing page (HTML+CSS+JS, one file)
│   ├── README.md                      ← how to run, what's implemented, perf notes
│   └── PageSpeed-Mobile-Score.png     ← labeled placeholder (see instructions inside)
│
└── Task-03-Integration/
    ├── Integration_Architecture.md    ← full architecture write-up + HubSpot dedup + SLA
    └── Architecture-Diagram.md        ← Mermaid diagram (renders in GitHub) + PNG export
        Architecture-Diagram.png       ← static PNG render of the same diagram
```

---

## Technologies Used

- **Frontend:** Semantic HTML5, vanilla CSS3 (custom properties, CSS Grid/Flexbox, mobile-first media queries), vanilla JavaScript (ES5/ES6, no build step, no dependencies)
- **Analytics:** Google Tag Manager (Custom Event, Click, Scroll Depth, and Page View triggers), Google Analytics 4 (Event parameters, Custom Dimensions, Funnel Exploration, Key Events)
- **Ads:** Google Ads Conversion Import (Smart Bidding / Target CPA)
- **CRM:** HubSpot CRM API (Contacts Search, Create, Update; Deals)
- **Messaging:** Karix WhatsApp Business API (template messages)
- **Architecture diagramming:** Mermaid.js (rendered to both native Markdown and static PNG)
- **Backend (designed, not implemented — out of scope per brief):** REST API pattern (Node.js/Express-style), message queue (SQS/BullMQ-style), retry + Dead Letter Queue pattern

---

## Key Features

- 20-row GTM/GA4 event schema covering the full booking funnel, conversion actions, and engagement events, with GA4 custom dimensions mapped to each.
- Real (non-pseudocode) JSON `dataLayer` payloads for every stage of the 3-step booking form, including failure and abandonment states.
- A reasoned, comparative recommendation for which single event should drive Google Ads Smart Bidding.
- A fully interactive, single-file landing page: working form validation, no-reload thank-you state, testimonial carousel, live-style availability widget, and a mobile-only sticky CTA bar — all in vanilla JS.
- `dataLayer.push()` fires **only** on successful form submission, logged to console for easy verification.
- A complete integration architecture explaining the HubSpot phone-based deduplication requirement, a retry/DLQ failure-handling design, and a monitoring/alerting strategy for a hard 2-minute WhatsApp SLA.
- A rendered Mermaid architecture diagram, provided both as live Markdown and as a static PNG.

---

## How to Run

**Task 2 (the only runnable artifact) requires no setup:**

```bash
# Just open the file directly
open Task-02-Landing-Page/index.html
# or serve it locally to simulate a real deployment
cd Task-02-Landing-Page && python3 -m http.server 8000
```

Tasks 1 and 3 are documentation deliverables — open the `.md` files in any Markdown viewer (GitHub renders Mermaid diagrams natively).

---

## Assignment Completion Checklist

### Task 1 — GTM Event Tracking Schema
- [x] Markdown table with all required columns (Event Name, Description, Trigger Type, Trigger Condition, Variables, ≥3 Parameters, GA4 Event Name, GA4 Report, Audience, Conversion Y/N, Notes)
- [x] Events for: 3-step booking form, Call Now, WhatsApp widget, PDF download, clinic pages, blog articles, scroll tracking
- [x] Additional engagement/conversion events (video, testimonials, outbound links, CTA clicks)
- [x] GA4 custom dimensions list
- [x] Booking funnel explanation: Developer / GTM / GA4 responsibility split
- [x] Real JSON for Step 1, Step 2, Step 3, Booking Completed, Booking Failed, Validation Error, Form Abandoned
- [x] Custom Event Trigger, Data Layer Variable, Custom Dimension, GA4 Funnel Exploration, and drop-off visualization explained
- [x] Google Ads conversion selection with comparison against Call Click, WhatsApp Click, PDF Download

### Task 2 — Landing Page
- [x] Single HTML file, no frameworks, no CDN libraries
- [x] Hero, headline, subheadline, benefits, trust section, doctor credibility, clinic count, testimonials, statistics
- [x] Primary CTA + sticky mobile CTA
- [x] Form: name, phone, clinic preference dropdown, submit
- [x] No-reload thank-you state
- [x] Validation + accessible labels + semantic HTML
- [x] `dataLayer.push()` on successful submission only, logged to console
- [x] Performance optimization: inline CSS, SVG graphics, no render-blocking resources, minimal DOM, mobile-first CSS
- [x] PageSpeed screenshot placeholder + replacement instructions

### Task 3 — Integration Design
- [x] 300–400 word architecture explanation
- [x] Full flow: Landing Page → Backend API → HubSpot → Karix WhatsApp → GA4 → Google Ads
- [x] APIs, authentication, contact creation/update, event flow, error handling, logging, retry strategy
- [x] HubSpot phone-based search-then-create/update explained and justified
- [x] Biggest failure point identified with retry queue / DLQ / logging / monitoring / alerting fallback design
- [x] WhatsApp 2-minute SLA: failure modes, monitoring strategy, latency monitoring, health checks, queue monitoring, alerts
- [x] Mermaid architecture diagram (renders in Markdown) + PNG export

### Repository
- [x] Exact folder structure as specified
- [x] Professional README (this file) with overview, structure, tech stack, features, run instructions, checklist
- [x] LICENSE (MIT)
- [x] .gitignore
- [x] Loom-Script.md

---

## Screenshots Section

> Screenshots of the landing page (desktop + mobile) and the GA4 Funnel Exploration mockup can be added here once the page is deployed to a live URL and a GA4 property is connected. The PageSpeed Insights screenshot placeholder lives at `Task-02-Landing-Page/PageSpeed-Mobile-Score.png` — replacement instructions are in `Task-02-Landing-Page/README.md`.

---

## Loom Walkthrough

> See `Loom-Script.md` for the full script used to record a walkthrough video covering the reasoning behind Task 1's tracking design, a live demo of Task 2's form/validation/thank-you flow, and a walkthrough of Task 3's architecture diagram and failure-handling design.

---

## Notes for Reviewers

- This is a self-contained hiring-assignment build. Task 2's `index.html` works standalone with no backend attached; the `dataLayer` push and CTA-click logs are demonstrated via `console.log` since no live GTM container or backend API is wired up in this environment, exactly as a real frontend developer would leave clearly-labeled hooks for the analytics/backend teams to attach to.
- Task 3's backend, HubSpot, and Karix integration are a **design document**, not a running service — per the assignment's scope (Tasks 1–3 as documentation/frontend deliverables, not a full-stack build).
