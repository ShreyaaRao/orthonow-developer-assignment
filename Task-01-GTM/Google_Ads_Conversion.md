# Google Ads Conversion Import — Selection & Rationale

## Selected Conversion: `booking_completed`

Of the four candidate events available for import into Google Ads — **Booking Completed**, **Call Click**, **WhatsApp Click**, and **PDF Guide Download** — `booking_completed` is the event that should be imported as the **primary conversion action** and used to optimize Smart Bidding (Maximize Conversions / Target CPA).

---

## Comparison Matrix

| Signal | Intent Strength | Verifiability | Distance to Revenue | Volume | Risk as Sole Bidding Signal |
|---|---|---|---|---|---|
| **Booking Completed** | Highest — user has selected a clinic, a specialty, a date/time, and submitted contact details | High — confirmed by backend API response, tied to a real `booking_id` in HubSpot | Shortest — one step removed from an actual clinic visit | Lower volume than clicks, but highest quality | Low — closely mirrors real business outcomes |
| **Call Click** | Medium-high — user intends to call, but click ≠ connected call ≠ booked appointment | Low — a "click" only registers that the `tel:` link was tapped, not that the call connected or resulted in a booking | Long — many calls are inquiries, wrong numbers, or non-converting | High volume | High — easy for bidding algorithms to over-optimize toward accidental taps or curiosity clicks |
| **WhatsApp Click** | Medium — expresses interest but conversation may stall or never proceed to booking | Low-medium — click event only, no visibility into whether a booking resulted from the chat | Long — depends entirely on manual/automated follow-up quality | High volume | High — same weakness as Call Click; optimizes for chat-opens, not patients |
| **PDF Guide Download** | Low-medium — often an early-funnel research action, not a booking signal | High (click fires reliably) but weak business meaning | Longest — many downloaders are self-researching and not ready to book, some may not even have back/knee pain themselves (caregivers, students) | Highest volume, lowest quality | Very high — optimizing toward this trains Smart Bidding to find *content consumers*, not patients |

---

## Why `booking_completed` Is the Best Optimization Signal

**1. It is the closest digital proxy to an actual paying patient.** Google Ads' Smart Bidding algorithms (Maximize Conversions, Target CPA, Target ROAS) work by finding more auctions that *resemble* the conversion event they're told to optimize toward. If we import Call Click or WhatsApp Click, the algorithm will aggressively find users who are likely to *tap a button* — which correlates weakly with users who are likely to become *patients*. Optimizing toward `booking_completed` trains the algorithm on the actual downstream behavior we care about: someone who went through location selection, specialty selection, date/time selection, and contact submission, and had that booking **confirmed by the backend**.

**2. It has the lowest false-positive rate.** Call clicks and WhatsApp clicks are trivially easy to trigger accidentally (a misplaced tap on a sticky mobile bar, idle curiosity, price-shopping across competitors' identical WhatsApp buttons). PDF downloads are frequently grabbed by people with no near-term booking intent (researchers, competitors, students, family members forwarding the guide). `booking_completed`, by contrast, requires multi-step, multi-minute, backend-confirmed commitment — it is very difficult to trigger by accident.

**3. It closes the loop with the CRM.** Because `booking_completed` carries a `booking_id` that also exists in HubSpot (see Task 3's Integration Architecture), OrthoNow can later layer in **offline conversion imports** — marking a Google Ads conversion as "void" if the patient never shows up, or upgrading it with an actual **appointment value** once billing data is available. This is not possible with Call Click or WhatsApp Click, which have no corresponding CRM record to reconcile against.

**4. It protects budget efficiency.** Because volume is naturally lower and quality naturally higher, using `booking_completed` as the primary Target CPA conversion avoids the common pitfall of a "conversion-rich but revenue-poor" campaign, where CPA looks artificially low (lots of cheap WhatsApp clicks) while actual patient acquisition cost is invisible and out of control.

---

## Recommended Secondary Setup (Not Primary Bidding Signal)

`call_click`, `whatsapp_click`, and `guide_download` should still be **imported into Google Ads**, but configured as **"Observation" / secondary conversion actions** (excluded from "Primary" conversion goals used for bidding). This gives the paid media team visibility into assisted-conversion behavior — e.g., seeing that 40% of bookers clicked WhatsApp before booking — without letting Smart Bidding chase the wrong signal. This is configured in Google Ads under **Goals → Conversion Actions → set "Include in 'Conversions'" to No** for the secondary three, while `booking_completed` remains the sole event with **"Primary action"** status and a **Target CPA** bid strategy attached.
