# Loom Walkthrough Script — OrthoNow Developer Assignment

**Target length:** 6–8 minutes
**Goal:** Walk the reviewer through the reasoning behind each task, not just the file structure — this is what a Senior Frontend + GTM/GA4 + CRM Integration Engineer would highlight in a real handoff.

---

## 0:00 – 0:30 | Intro

> "Hi, I'm walking through my submission for the OrthoNow developer assignment. I approached this as three connected pieces of real production work — a GTM/GA4 tracking spec, a standalone landing page, and a CRM integration architecture — rather than three disconnected exercises. I'll show how they tie together, starting with tracking."

- Screen: show the repo root folder structure (`Task-01-GTM`, `Task-02-Landing-Page`, `Task-03-Integration`).

---

## 0:30 – 2:30 | Task 1: GTM Event Schema

> "The core challenge in Task 1 is that GTM can't see inside a multi-step JavaScript form on its own — it only reacts to DOM events and dataLayer pushes. So I split ownership three ways: the frontend developer pushes structured dataLayer events at each step, GTM listens and maps those into GA4 parameters, and GA4 aggregates them into a funnel."

- Screen: open `GTM_Event_Schema.md`, scroll through the master table.
- Point out: booking funnel events, call/WhatsApp/PDF conversions, scroll tracking, and the PII-handling note — explain why raw name/phone never touch the dataLayer.

> "Here's the actual JSON payloads for each step of the booking funnel — step 1 through booking completed, plus validation errors, API failures, and abandonment."

- Screen: open `Booking_Funnel_Tracking.md`, show the JSON blocks and the Funnel Exploration setup.

> "For the Google Ads conversion, I chose `booking_completed` over Call Click, WhatsApp Click, or PDF Download — mainly because it's backend-confirmed, tied to a real CRM record, and far less prone to false positives than a button tap."

- Screen: open `Google_Ads_Conversion.md`, show the comparison table.

---

## 2:30 – 4:30 | Task 2: Landing Page

> "This is a single HTML file — no frameworks, no CDN dependencies, opens directly in a browser. Let me show it live."

- Screen: open `index.html` in browser.
- Scroll through hero, benefits, doctor credibility, testimonials.
- Click the testimonial dots to show the carousel working.

> "Here's the booking form. Watch what happens if I submit with an invalid phone number — inline validation, no page reload, focus moves to the first invalid field."

- Screen: trigger a validation error, show the red state.

> "Now with valid data — this swaps to a thank-you state without a reload, and if I open the console, you can see the dataLayer push firing only on this successful submission, never on page load."

- Screen: open DevTools console, submit form, show the `[dataLayer push]` log with `consultation_form_submitted`.

> "The whole page is inline CSS, inline SVG icons, and system fonts — no external requests at all, which is the main lever for the 90+ mobile PageSpeed target."

---

## 4:30 – 6:30 | Task 3: Integration Architecture

> "The flow is: landing page to backend API, backend to HubSpot, HubSpot to Karix for WhatsApp, and then GA4 to Google Ads for the bidding loop."

- Screen: open `Architecture-Diagram.png` or the rendered Mermaid diagram.
- Walk through the boxes left to right.

> "The part I want to highlight is the HubSpot dedup problem. HubSpot dedupes on email by default, but this form only collects phone — so the backend has to explicitly search HubSpot by phone before deciding whether to create or update a contact. Skipping that step would silently create duplicate patient records every time someone rebooks."

- Screen: open `Integration_Architecture.md`, scroll to the "Why Search-Before-Create" section.

> "For the failure path, the biggest risk is the synchronous chain across three third-party services. I designed a retry queue with exponential backoff, a dead letter queue for anything that exhausts retries, and alerting into Slack/PagerDuty so a human always follows up on a lead that automation couldn't complete — nothing silently disappears."

- Screen: scroll to the failure-point diagram in the same file.

> "And for the 2-minute WhatsApp SLA, I laid out latency monitoring, API health checks, and queue-depth monitoring with a soft alert at 90 seconds before the hard 2-minute breach."

---

## 6:30 – 7:30 | Wrap-up

> "Everything is in the repo exactly as structured in the assignment brief — Task 1 through 3, a top-level README with the completion checklist, and this Loom script. The landing page is fully self-contained and the GTM/GA4/CRM docs are written the way I'd actually hand them to a client or a teammate picking up the integration work. Thanks for reviewing — happy to walk through any part of this in more depth."

- Screen: back to repo root, show README checklist section.

---

## Recording Notes (Not Part of the Script)

- Record at 1080p minimum; landing page demo should be shown at a mobile viewport width (375px) at least once to demonstrate mobile-first responsiveness, in addition to desktop.
- Keep DevTools Console visible during the form-submission demo — this is the single most important "proof of work" moment in the video.
- No need to narrate every table row in the GTM schema — highlight 2–3 representative events and mention the rest exists in the doc for reference.
