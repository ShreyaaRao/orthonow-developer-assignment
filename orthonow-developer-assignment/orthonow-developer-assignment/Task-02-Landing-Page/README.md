# Task 2 — OrthoNow Landing Page

A single-file, dependency-free landing page targeting working professionals (28–50) in Bengaluru with knee and back pain, built for a paid-media (Google Ads) campaign.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire landing page — HTML, CSS, and JavaScript in one file. No build step required. |
| `PageSpeed-Mobile-Score.png` | **Placeholder.** See "Generating a Real PageSpeed Score" below. |

## How to Run

No installation, no build tools, no server required.

1. Download `index.html`.
2. Double-click it, or open it in any browser via `File → Open`.
3. The page is fully interactive — booking form validation, thank-you state, testimonial carousel, and the live-availability widget all work with zero backend.

To view it as it would appear when deployed, you can optionally serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## What's Implemented

- **Hero section** with headline, subheadline, dual CTA (Book / Call), and a "live availability" widget as the page's signature visual element — it directly reinforces the "same-week appointment" value proposition rather than being decorative.
- **Trust strip**: clinic count, years of experience, rating, patients treated.
- **Benefits grid**: 6 cards addressing the specific objections of a working professional (time off work, surgery fear, location convenience, evening/weekend access).
- **Doctor credibility section**: named specialists, qualifications, registration, and outcomes.
- **Stats band**: reinforcing numbers in a high-contrast section.
- **Testimonials**: three-patient carousel with dot navigation, built in vanilla JS (no library).
- **Booking form**: Name, Phone (Indian mobile format validation via regex), Clinic Preference dropdown, inline field-level error states, and a **thank-you state that swaps in without a page reload**.
- **Sticky mobile CTA bar**: visible only below 900px viewport width, hidden on desktop where the inline form and header CTA are already in view.
- **Accessibility**: semantic landmarks (`header`, `main`, `section`, `footer`), associated `<label>`s for every input, visible focus rings (`:focus-visible`), `aria-live` regions for the availability widget and thank-you state, and `prefers-reduced-motion` support.

## GTM Integration

On successful submission, the form fires:

```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "consultation_form_submitted",
  lead_source: "Google Ads",
  clinic_preference: "...",
  patient_name: "...",
  phone: "..."
});
```

This **never fires on page load** — only inside the `submit` handler, after client-side validation passes. It is also logged to the browser console (`console.log`) for demonstration, clearly labeled `[dataLayer push]`. Open DevTools → Console before submitting the form to see it live.

Additional demonstration-only console logs exist for `call_click`, `whatsapp_click`, and `book_now_click` — these show exactly what a live GTM container would receive from this markup once attached (see `Task-01-GTM/GTM_Event_Schema.md` for the full trigger configuration).

## Performance Approach

The page is built to score 90+ on PageSpeed Insights (Mobile) by construction:

- **Zero external requests.** No Google Fonts, no CDN JS/CSS, no web fonts — the entire page is one HTTP request. Typography uses system font stacks (`Georgia`/serif for display, `-apple-system`/`Segoe UI` sans stack for body) which are already cached on-device and require no download or FOIT/FOUT handling.
- **No images.** All iconography and illustrations are inline SVG (vector, tiny, no network request, no layout shift while loading).
- **Inline CSS**, avoiding a render-blocking external stylesheet request.
- **Minimal DOM.** No component framework virtual-DOM overhead; the page is authored directly as static HTML with light JS enhancement.
- **No render-blocking JavaScript.** The single `<script>` block sits at the end of `<body>` and only attaches event listeners — nothing in it blocks first paint.
- **CLS-safe layout.** Fixed-aspect containers for the doctor portrait and icon slots prevent layout shift; the sticky CTA bar is `position: fixed` and does not participate in document flow.
- **`scroll-behavior: smooth`** and all animations are wrapped in a `prefers-reduced-motion` media query.

## Generating a Real PageSpeed Score

`PageSpeed-Mobile-Score.png` in this folder is a **labeled placeholder** — it is intentionally marked as such per the assignment's instruction not to fabricate a real screenshot. To replace it:

1. Deploy `index.html` to any static host (GitHub Pages, Netlify, Vercel, or even a temporary host) so it has a public URL. PageSpeed Insights cannot test a local `file://` path.
2. Go to **https://pagespeed.web.dev**.
3. Enter the deployed URL and run the test with the **Mobile** tab selected.
4. Take a full-page screenshot of the results (score circle + Core Web Vitals table).
5. Save it as `PageSpeed-Mobile-Score.png`, replacing this placeholder, in this same folder.

## Design Notes

- **Palette**: deep teal-charcoal (`#12302C`) for authority and trust, warm coral (`#E85B3B`) reserved exclusively for primary calls-to-action so it stays a strong, unambiguous "act now" signal, and a fresh teal-green (`#2E8B7A`) for confirmations, checks, and secondary accents.
- **Type**: a serif display face (system `Georgia` stack) for headlines to read as clinically authoritative rather than "startup SaaS," paired with a neutral system sans for body copy and form fields to maximize legibility at small mobile sizes.
- **Signature element**: the hero's live-availability card was chosen over a generic stat-and-gradient hero because it does real communicative work — it makes "same-week appointments" tangible and specific instead of just claiming it in copy.
