# SYSCOM — Monetization foundation 2027

## Mission
Turn the existing SYSCOM website into a measurable, sustainable revenue platform. Prioritize validated customer demand, conversion, recurring revenue and operating margin over traffic vanity metrics.

## Baseline audit (2027-01-02)
- Static site deployed through GitHub Pages with a Cloudflare Worker serving the chat endpoint.
- Main page includes a service catalog, currency converter, world clock, content/experience sections and a chat interface.
- Google Analytics 4, Google Tag Manager and AdSense scripts are present in the main page. Their account configuration, policy eligibility, event quality and actual revenue have not been verified.
- The Sofía chat sends up to 12 messages to a Cloudflare Worker. The Worker validates origin, method, content type and body size, then calls Gemini when an API key is configured and falls back to local responses on failure.
- The current service catalog is rendered from a hard-coded JavaScript array. Business services include landing pages, institutional websites, communication diagnostics and monthly communication management.
- The catalog currently has no clear end-to-end lead capture and persistence flow. No CRM, payment reconciliation or revenue attribution was verified in this repository.
- The homepage combines business services, adult-oriented experiences, university/content sections and interactive experiments. Audience segmentation and advertising suitability need separate review.

## Commercial priorities

### P0 — Measurement before growth
1. Define conversion events: service_view, quote_start, quote_submit, contact_click, checkout_start, purchase_confirmed and subscription_renewed.
2. Ensure events contain no sensitive personal data and never send message bodies, payment details or private information to analytics.
3. Validate GA4/GTM configuration, consent requirements, AdSense eligibility and reporting before using revenue assumptions.
4. Establish a baseline: sessions, qualified leads, quote completion, paid conversions, refunds, recurring revenue and contribution margin.

### P1 — Service quote funnel
1. Give each business service a dedicated, indexable detail view with scope, deliverables, exclusions, timeline assumptions and price basis.
2. Build a short guided quote flow: service type, project scope, deadline and preferred contact channel.
3. Show an estimate only when pricing rules are explicit; label it as an estimate and route custom projects to a human proposal.
4. Add a clear privacy notice and explicit consent before collecting contact information.
5. Persist leads only through a secured backend with validation, rate limiting, spam protection and access controls. Never store credentials or payment card data in the static site.

### P2 — Sofía as a commercial assistant
1. Keep general conversation separate from commercial qualification.
2. Add structured service intents and handoff to the quote flow.
3. Make prices and service terms come from one maintained source, not model-generated guesses.
4. Add abuse protection, usage limits, error monitoring and cost tracking for Gemini calls.
5. Do not claim a booking, sale or payment has completed unless a trusted backend confirms it.

### P3 — Recurring revenue
Test monthly communication retainers, website care plans and clearly scoped digital products. Validate willingness to pay with real prospects before building subscription infrastructure.

### P4 — Immersive experiences
Build a lightweight, progressive-enhancement showroom only after the quote funnel and analytics are reliable. Keep core service information accessible without 3D, heavy scripts or high-end devices.

## Technical and operational safeguards
- Work on feature branches; do not force-push or overwrite main.
- Keep API keys and secrets in provider-side secret storage, never in repository files or client-side code.
- Review adult-content separation, age gating, privacy, consumer disclosures, payment-provider terms and advertising policies before monetization changes.
- Avoid adding third-party trackers without reviewing consent and privacy requirements.
- Run automated checks and manual mobile/desktop smoke tests before deployment.
- Deploy only changes that pass tests; preserve a rollback path.
- Do not make financial claims, user-count claims or revenue projections without measured evidence.

## Initial acceptance criteria
- A visitor can understand the business offer and its price basis without opening the chat.
- A visitor can request a quote in a short, accessible flow.
- A submitted lead is validated, consented, protected from spam and retrievable by the business owner.
- Analytics record funnel events without transmitting sensitive data.
- The experience remains usable on mobile and with JavaScript or 3D features unavailable.
- No production deployment occurs if tests fail.

## Weekly scorecard
Track qualified leads, quote completion rate, paid conversion rate, average order value, monthly recurring revenue, churn, gross margin, acquisition cost and revenue per visitor. Compare by traffic source and service line; do not combine adult and business audiences into one undifferentiated funnel.
