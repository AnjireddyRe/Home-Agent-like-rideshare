# Home Agent — Product Requirements Document

> **Status:** Final — CEO Review  
> **Version:** 1.1  
> **Date:** June 30, 2026  
> **Prepared for:** CEO review prior to engineering handoff  
> **Changelog:** v1.1 — Tech Stack & AI Architecture (Section 9.1) finalized

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product Vision](#2-product-vision)
3. [V1 Scope — Dallas Launch](#3-v1-scope--dallas-launch)
4. [Core Features](#4-core-features)
   - 4.1 AI Diagnosis & DIY Content
   - 4.2 Pro Matching
   - 4.3 Payment & Payout Flow
   - 4.4 Revenue Model
   - 4.5 Pro Vetting & Onboarding
   - 4.6 Warranty & Guarantees
   - 4.7 Home Insurance Quotes
   - 4.8 Communication
   - 4.9 Scheduling & Calendar
   - 4.10 Reviews & Reputation
   - 4.11 Emergency Services
   - 4.12 Home Profile
   - 4.13 Membership
5. [Platform Operations](#5-platform-operations)
   - 5.1 Customer Support & Dispute Resolution
   - 5.2 Analytics & Reporting
6. [Legal & Compliance](#6-legal--compliance)
7. [User Flows](#7-user-flows)
8. [Competitive Positioning](#8-competitive-positioning)
9. [Open Decisions](#9-open-decisions)
   - 9.1 Tech Stack & AI Architecture
     - 9.1.1 Architecture Principles
     - 9.1.2 System Architecture Overview
     - 9.1.3 Frontend
     - 9.1.4 Backend & Database
     - 9.1.5 AI & LLM Pipeline
     - 9.1.6 Payments — Stripe Connect
     - 9.1.7 Communication & Notifications
     - 9.1.8 Third-Party Integrations
     - 9.1.9 Infrastructure & DevOps
     - 9.1.10 Security Architecture
     - 9.1.11 V2+ Technical Roadmap
   - 9.2 Membership Tiers & Pricing
   - 9.3 Expansion Plan
10. [MVP Scope — What Ships First](#10-mvp-scope--what-ships-first)
11. [Interactive Prototype](#11-interactive-prototype)

---

## 1. Executive Summary

Home Agent is an AI-powered platform that serves as the operating system for homeownership. Each home on the platform gets a persistent AI agent that orchestrates every service the home needs over its lifetime — repairs, maintenance, insurance, mortgage, property tax, home equity, and beyond.

**V1 launches in Dallas, TX with two categories: HVAC repairs and home insurance quotes.** The go-to-market strategy is supply-first: recruit licensed HVAC pros before driving homeowner demand, concentrated in 2–3 zip codes for density.

**The core business model is commission-on-completion.** Pros pay nothing until they earn money — a direct counter to Angi's pay-per-lead model, which costs pros an effective ~$1,400 per job. Home Agent's tiered commission (18% / 10% / 5% by job size) only applies when a job is completed and paid.

**The long-term moat is cross-domain data.** Repair history informs insurance recommendations. Renovations unlock HELOC eligibility. Insurance claims trigger repair bookings. No single-vertical platform can replicate this — it requires all services to share a common data layer, and that architecture must be designed into V1 from day one.

---

## 2. Product Vision

**Tagline:** "The operating system for homeownership."

**The problem:** Homeowners today manage 12+ separate companies for different home needs (Angi for repairs, State Farm for insurance, Rocket for mortgage, Ownwell for property tax, etc.) with zero shared data between them. Every interaction starts from zero.

**The solution:** One AI agent per home. It knows the home's full history — equipment, repairs, coverage, condition, and value — and uses that knowledge to make every service smarter. A $3,000 compressor repair triggers an insurance coverage update and a home value score increase. A kitchen renovation surfaces a HELOC opportunity and a property tax appeal. A hail storm auto-files an insurance claim and books a roofing inspection.

**Why now:** Incumbents (Angi, Thumbtack) are structurally locked into pay-per-lead models that represent 70%+ of their revenue. They cannot switch to commission-on-completion without destroying their business. Home Agent can build commission-first from day one — a structural advantage that only a startup can have.

**Full service universe (phased):**

| Domain | V1 | V2–V3 | Long-Term |
|--------|----|--------|-----------|
| HVAC repair | ✓ | | |
| Plumbing, Electrical, Handyman | | ✓ | |
| Roofing, Renovation, Flooring | | | ✓ |
| Home insurance | ✓ | | |
| Home warranty, HELOC, Mortgage | | ✓ | |
| Property tax appeal, Solar, Security | | | ✓ |

---

## 3. V1 Scope — Dallas Launch

**Market:** Dallas, TX (single city)  
**Categories:** HVAC repairs + Home insurance quotes  
**Strategy:** Supply-first — recruit licensed HVAC pros before driving homeowner demand

**Two apps:**
- **Home Agent** — homeowner-facing (iOS, Android, web)
- **Home Agent Pro** — pro-facing (iOS, Android, web dashboard)

**Founding homeowner waitlist (pre-launch):**
- Pre-launch sign-up page collects homeowner email + Dallas zip code
- Waitlist members receive: early access, a "Founding Member" badge, and one waived visit fee on their first booking
- Goal: 500 sign-ups before launch
- Zip codes with the most sign-ups determine which 2–3 zip codes get priority for supply-first pro recruitment

**Landing page technical spec (ships before any app code):**
Static page only — no backend, no authentication, no app download required. Captures email + Dallas zip code via an embedded form (Typeform, Tally, or Google Forms feeding a Google Sheet). Hosted on homeagent.ai or a temporary subdomain. This is the first thing built. Pro recruitment conversations begin the same week the page is live.

**Cold-start supply strategy:**
- Zero commission for first 90 days for pros who join during the founding period
- Guaranteed minimum earnings (TBD amount) to reduce pro risk during low-demand early days
- Concentrated launch in 2–3 zip codes — density over breadth until the flywheel starts

---

## 4. Core Features

### 4.1 AI Diagnosis & DIY Content

**Principle:** AI diagnoses the problem and suggests free DIY fixes before pushing a pro booking. This builds homeowner trust and differentiates from every competitor.

**Interaction model:**
- Chat-based AI for problem description, follow-up questions, and DIY guidance
- Structured UI for booking, scheduling, and payment (not chat)

**Content strategy — RAG-based with structured fallback:**

1. **If matching curated content exists:** The LLM is fed the matched curated documents as context and generates its response grounded in that content. Curated content always takes priority over LLM generation.

2. **If no matching curated content exists:** The LLM generates a response on its own, following different logic by request type:
   - **Repair problem requests:** Follows a defined structure:
     1. **Symptoms** — what to check and observe
     2. **Possible causes** — derived from the described symptoms
     3. **Solutions** — methods to resolve each possible cause
   - **Non-repair requests** (e.g., insurance quote inquiries): Standard LLM response behavior

> **V1 launch note:** At launch, no curated content exists. All DIY responses use LLM generation only — following the Symptoms → Causes → Solutions structure for repair problems. The RAG retrieval layer is built into the V1 architecture from day one so it can be activated without a rewrite, but it will not serve content until a curated library exists. Activating RAG is a V2 milestone. How curated content is collected and indexed is out of scope for this document.

**AI versioned roadmap:**

| Version | Capability |
|---------|-----------|
| V1 | DIY-first triage, home memory (progressive profile) |
| V2 | RAG-based curated content, AI price validation (requires historical job data) |
| V3 | Sound-based diagnosis ("hold your phone near the AC"), video walkthrough, parts identification, predictive maintenance, cross-domain intelligence (repair → insurance) |
| V4+ | AR-assisted diagnosis, neighborhood intelligence ("47 homes near you with this model had this issue") |

---

### 4.2 Pro Matching

**Model: Hybrid AI-assisted shortlist**

The system generates a shortlist of 2–3 best-fit pros based on:
- Proximity to the homeowner
- Current availability
- Rating and quality score
- Expertise match to the specific problem (derived from job history and specializations)

The homeowner picks from the shortlist (with estimated price ranges per pro) and books. The homeowner is not auto-assigned — they choose.

**HVAC specializations (V1) — pros self-report during onboarding:**
- Residential cooling (installation, repair, replacement)
- Residential heating (furnace, heat pump)
- Ductwork and air quality
- Light commercial HVAC

The AI uses these specializations to filter the shortlist to pros whose expertise matches the homeowner's specific problem type. Specializations are self-reported at V1; V2 will cross-validate against completed job history.

**Why hybrid (not pure auto-match):** High-value home services are relationship-based. Homeowners want choice on big jobs. Pros want to qualify their leads. Auto-match works for commodities (rides); it does not transfer to $2,000 HVAC repairs.

**Emergency exception:** For validated emergency requests, the first available emergency-opted pro to accept gets the job. Speed takes precedence over homeowner choice in emergencies (see Section 4.11).

---

### 4.3 Payment & Payout Flow

**Model: Authorize-then-capture (identical to hotel pre-authorization)**

**Step-by-step:**

1. **At booking** — homeowner enters card details. Platform places a payment authorization hold for the estimated job amount. Card is NOT charged yet. Visit fee ($50–$75) disclosed upfront; hold covers estimated total (visit fee + job estimate).

2. **Job completion** — pro marks job complete in the Home Agent Pro app. Homeowner reviews the work and provides a digital signature confirming completion.

3. **Capture** — platform captures (charges) the authorized amount from the homeowner's card immediately after homeowner sign-off.

4. **48-hour dispute hold** — payment is held for 48 hours after homeowner sign-off. This is the completion dispute window. If no dispute is filed, the hold clears automatically.

5. **Pro payout** — after the 48-hour window closes with no dispute, the platform initiates ACH payout via Stripe Connect. The tiered commission (18% / 10% / 5% by job size) is deducted before transfer. Funds deposit in the pro's bank account within 2–3 business days. **No instant payout option** — instant payout before the dispute window closes creates irrecoverable fund exposure if a dispute is filed.

**Pricing structure:**
- **Visit fee:** $50–$75, disclosed upfront at booking. Covers the pro's diagnostic visit.
  - If homeowner hires the same pro: visit fee waived and rolled into the total job cost.
  - If homeowner wants a 2nd opinion: first visit fee captured from the hold → new pro matched → new hold placed for second visit.
- **All money flows through the platform.** No direct cash, Venmo, or off-platform payments between parties.
- **No payment collected at sign-up.** Card is only requested when a homeowner books a pro.

---

### 4.4 Revenue Model

**Stream 1 — HVAC repairs: Tiered commission on completion**

Pros pay $0 upfront. Commission is deducted from job payment before the pro receives their payout.

| Job Value | Commission Rate |
|-----------|----------------|
| Under $500 | 18% |
| $500 – $2,999 | 10% |
| $3,000 and above | 5% |

> **Configurable:** Commission rates can be adjusted at any time without an app release. They are stored in platform configuration, not hardcoded.

**Stream 2 — Home insurance: Referral fee per policy sold**  
Standard insurance lead-gen model. Platform earns a referral fee when a homeowner selects a quote and binds a policy with a partner agency. Lead value: $60–$229 per policy (industry range).

**Stream 3 — Membership:** ⏳ See Section 4.13 and Section 9.2 (pricing TBD)

---

### 4.5 Pro Vetting & Onboarding

**Onboarding requirements (all mandatory):**

| Requirement | Detail |
|-------------|--------|
| TDLR license | Pro uploads license number. **V1: manually verified by founder using the TDLR public license lookup tool** (no public API exists for real-time verification). Expired or invalid license = declined or removed from matching. **V2: automated verification when/if a reliable API or scrape target becomes available.** |
| Background check | Via Checkr or Sterling. Covers criminal history, sex offender registry, identity verification. Cost: ~$30–$50, **paid by the pro at onboarding.** Background checks are processed **asynchronously** — results take 2–5 business days. The platform must implement a **Checkr webhook listener** to receive the completion callback and trigger the account state change (Pending → Active or Rejected). Pro accounts remain in Pending status until the webhook fires. |
| Certificate of Insurance (COI) | General liability + workers' comp. Platform listed as additionally insured. Uploaded during onboarding, verified annually. Expired COI = removal from matching. |
| Bank account (Stripe Connect) | Direct deposit setup for payouts. Required before account activation. |

**Skills validation:**
- V1: Self-reported experience + verified license
- V2: Quiz or video submission of past work

**Ongoing quality control:**
- 5-star rating system across: punctuality, quality, communication, pricing fairness
- Minimum rating threshold: below 4.0 after 10+ jobs = automated warning; below 3.5 = platform review
- Before/after photo requirement on every job; AI flags inconsistencies
- AI price manipulation detection (cross-references job quotes against historical data) — **V2 only; no historical job data exists at V1 launch to cross-reference against**
- Cancellation/no-show tracking: 2 no-shows in 30 days = temporary suspension

**Pro removal:**
- Tiered: automated warning → 30-day probation (reduced job flow) → deactivation
- Instant deactivation: safety violations, fraud, discrimination, harassment, working off-platform
- Reactivation path: appeal + evidence of improvement → reinstated on probation

---

### 4.6 Warranty & Guarantees

**Home Agent Repair Guarantee:**
"If it's not right, we send another pro to fix it. Free."

- Original pro must fix the issue within their stated warranty window.
- If the original pro fails to respond within 48 hours or refuses → platform auto-matches a replacement pro.
- Cost of the redo is charged to the original pro (deducted from future earnings).
- The original pro receives a strike. Repeated failures lead to deactivation.
- **Marketing advantage:** "Others give your money back. We actually fix it."

**Money-back fallback:**
- $500–$1,000 cap for edge cases where a redo is not possible (e.g., water damage from botched work).
- Funded from a 1–2% reserve on Gross Merchandise Value (GMV).
- Claim window: within the pro's stated warranty period.

**Pro warranty terms:**
- Each pro sets their own warranty duration and scope (on top of the platform guarantee).
- Warranty terms displayed prominently on the pro's profile and at booking time.
- Platform tracks a "warranty honor rate" metric per pro — publicly visible.
- Warranty is a competitive differentiator; pros with better warranties rank higher in AI matching.

**Property damage claim process:**

Property damage is covered through the pro's mandatory general liability insurance. The platform acts as a neutral witness, not an insurance intermediary. Process:

1. Homeowner reports damage via app (photos + description required).
2. Platform escalates immediately to human support (auto-triggered).
3. Platform provides homeowner with the pro's Certificate of Insurance (COI).
4. Platform notifies the pro and places a hold on any pending or future earnings.
5. Homeowner files a claim directly with the pro's insurance carrier.
6. Platform provides job record, chat logs, photos, and timestamps to the insurance carrier on request.
7. If the carrier denies the claim or the pro's policy has lapsed → platform's $500–$1,000 fallback applies.
8. Pro receives a strike → repeated property damage incidents lead to deactivation.

**Two distinct dispute windows:**

| Window | Trigger | Pro Payment Status | Platform Action |
|--------|---------|--------------------|-----------------|
| Completion dispute — 48 hours from sign-off | Job incomplete or unsatisfactory at delivery | Not yet paid (payout held) | Platform mediates immediately |
| Warranty claim — within pro's stated warranty window | Work completed and accepted, but failed later | Already paid | Platform enforces Repair Guarantee |

**Visit fee:** No satisfaction guarantee on the visit fee. The visit fee is earned by the pro for showing up and diagnosing. Homeowner recourse for a bad visit is a rating and review.

---

### 4.7 Home Insurance Quotes

**How it works:**
1. Platform collects homeowner property data (or pulls from progressive home profile).
2. Platform anonymizes the data (address, sq ft, year built, coverage needs) and sends to 3 partner insurance agencies. Homeowner name, phone, and email are NOT shared.
3. Agencies submit quotes back through the platform.
4. AI presents quotes side-by-side with a plain-English comparison (translates jargon, highlights real differences in deductibles and coverage limits).
5. Homeowner selects a quote → platform reveals homeowner contact info to the winning agency only.
6. Losing agencies never receive the homeowner's personal information.
7. Platform earns a referral fee.

**Contractual protection:** Partner agencies agree contractually that homeowner data received through the platform can only be used for that specific quote request. This prevents disintermediation — agencies cannot bypass the platform because they don't have contact info until a quote is selected.

> **V1 launch dependency — BLOCKED until partnerships confirmed:** The insurance flow requires signed commercial agreements with a minimum of 3 partner agencies before it can go live. This is a business dependency, not a technical one. The feature must NOT be visible or accessible in the app until at least 3 partnership agreements are signed. Engineering can build the flow, but it ships behind a feature flag that is off by default. The flag is turned on only after partner agreements are confirmed.

**AI versioned roadmap for insurance:**

| Version | Capability |
|---------|-----------|
| V1 | Plain-English policy comparison, jargon translation |
| V2 | Coverage gap detection (e.g., "You're in a flood zone but no flood coverage in these quotes") |
| V3 | Cross-platform intelligence — uses repair history to inform recommendations (e.g., "Your AC is 15 years old — consider equipment breakdown coverage") |
| V4 | Proactive renewal shopping — auto-shops 60 days before renewal, alerts if better deal exists |

---

### 4.8 Communication

**V1 model: In-app chat only**

**In-app chat:**
- Available from pro match confirmation through 48 hours after job completion.
- Supports text, photos (problem photos, parts photos), and file attachments (invoices, warranty docs).
- All messages stored and timestamped — this is the evidence trail for disputes and Repair Guarantee enforcement.
- AI monitors chat for red flags: off-platform payment requests, personal contact sharing, abusive language.
- Chat automatically reopens if a warranty claim is filed on a completed job.
- Neither party can message until a booking is confirmed (prevents lead farming).

**Masked phone calls — deferred to V2:**
- One-tap call button routing through a Twilio proxy number (neither party sees the other's real number) is a V2 feature.
- V1 rationale: the additional operational complexity of proxy number pooling, recycling, and call recording is not justified at Dallas launch scale (~30 pros, ~50 active jobs/month). In-app chat handles all coordination needs at that volume.
- Use cases that might seem to require calls (gate codes, last-minute changes) are handled in V1 via the in-app chat with read receipts and push notifications.

**What is blocked (V1):**
- Messages containing phone numbers, email addresses, or "pay me directly" language are flagged by AI. First offense: warning. Repeat: suspension risk.

---

### 4.9 Scheduling & Calendar

**Pro availability setup:**
- During onboarding, pros set weekly availability windows (e.g., Mon–Fri 8am–5pm, Sat 9am–1pm).
- Pros can block specific dates and set same-day cutoff times (e.g., no new bookings after 2pm for same-day).
- Optional Google Calendar / Outlook sync — platform reads busy/free status to prevent double-booking. Two-way: jobs booked on Home Agent auto-create calendar events for the pro.

**Booking flow:**
1. Homeowner selects a pro from the shortlist → app shows the pro's next 5 available time slots.
2. Homeowner picks a slot → pro receives a push notification.
3. Pro has **15 minutes** to confirm or suggest an alternative. No response = slot auto-releases and the next shortlisted pro is offered.
4. Confirmed booking → both parties receive a calendar invite (ICS) + push notification.

**Automated reminders:**
- 24 hours before: push notification + SMS to both homeowner and pro.
- 2 hours before: push notification to homeowner.
- Pro marks "en route" → homeowner receives real-time GPS-based ETA (Uber-style).

**Rescheduling & cancellation policy:**
- >24 hours notice: either party can reschedule, no penalty.
- <24 hours cancellation by homeowner: no fee for first occurrence; $25 fee after that (credited to the pro).
- Pro no-show: pro flagged, homeowner immediately re-matched and issued a $25 platform credit. Two no-shows in 30 days → pro account suspended for review.

---

### 4.10 Reviews & Reputation

**Two-way ratings after every completed job:**
- Homeowner rates pro: 1–5 stars + written review + optional photo.
- Pro rates homeowner: 1–5 stars + private notes (platform-only — used for future matching quality, e.g., "difficult access").
- Review window: prompted 2 hours after job completion, reminder at 24 hours, closes at 14 days.

**Verification:**
- Only verified reviews: you can only review a pro you booked and paid through the platform.
- One review per transaction.
- Homeowner reviews of pros are public. Pro reviews of homeowners are platform-internal only (prevents retaliation).

**Pro response:**
- Pros can respond publicly to any review within 7 days. Response appears below the review.

**Fake review detection:**
- Auto-flags: reviews submitted within 60 seconds of prompt, reviews from accounts with no payment history, clusters of sudden 5-star reviews.
- Flagged reviews enter a human moderation queue before publishing.

**Reputation tiers:**

| Tier | Requirements | Badge | Effect |
|------|-------------|-------|--------|
| New | 0–4 jobs | None | Shown as "New on Home Agent" |
| Verified | 5–19 jobs, 4.0+ avg | Blue checkmark | Standard matching |
| Top Pro | 30+ jobs, 4.5+ avg, <5% complaint rate, 4+ months on platform | Gold badge | Priority in AI matching, featured in search |

Tier demotion: average below 3.5 for 3 consecutive months → probation, removed from AI shortlists until recovered.

---

### 4.11 Urgent Services & Life-Safety Protocol

**Two-tier classification — the platform does NOT book pros for true emergencies:**

| Tier | Examples | Platform Action |
|------|----------|-----------------|
| **Life-safety (true emergency)** | Gas smell, CO alarm triggered, fire, smoke | Full-screen interstitial: "CALL 911 IMMEDIATELY." Platform does NOT proceed to booking. Warning is logged (timestamp, user ID, device) as legal evidence. |
| **Urgent (time-sensitive, non-life-threatening)** | AC completely out in 104°F heat, heating completely out in winter, active water leak from HVAC | Platform fast-tracks pro booking via Urgent queue |

The platform facilitates pro bookings for **urgent** requests only. Life-safety situations route to 911 — period.

**What qualifies as urgent (platform books a pro):**
- AC completely out in summer (Dallas: heat exhaustion risk above 100°F)
- Heating completely out in winter
- Active water leak from HVAC system

**V1 classification spec:** Two-pass approach. First pass: keyword matching (Life-safety keywords: "gas smell", "gas leak", "CO alarm", "carbon monoxide", "fire", "smoke". Urgent keywords: "not working", "completely out", "no cool air", "no heat", "flooding"). Second pass: LLM context evaluation — the full symptom description is sent to Claude with a structured prompt classifying the request as Life-Safety, Urgent, or Standard. Life-safety classification triggers the 911 screen immediately, blocking all booking UI. Keyword list and prompt are hardcoded in V1 and updated as edge cases are discovered.

**Urgent matching flow:**
1. Homeowner taps "Urgent" → AI validates → request enters the urgent queue.
2. System simultaneously pings all urgent-opted pros in the service area (not a shortlist — speed over choice).
3. First pro with a ≥3.5 star rating to accept gets the job. Target: acceptance within 10 minutes, arrival within 2–4 hours.
4. If no pro accepts within 15 minutes → homeowner is notified and offered the option to switch to a standard (next-day) request.

**Pro opt-in:**
- Pros choose during onboarding whether to accept urgent jobs. Urgent availability is set separately from regular hours.
- Pros who consistently accept urgent jobs earn a "Rapid Response" badge on their profile.

**Pricing:**
- $49 flat urgent dispatch fee (paid by homeowner, 100% goes to the pro — platform takes no cut on the dispatch fee).
- Standard tiered commission applies to the repair itself.
- **No surge pricing.** The dispatch fee is flat. Pricing disclosed before the homeowner confirms: "Urgent dispatch: $49 + estimated repair: $150–$300."

**Safety protocol:**
- Gas/CO/fire: full-screen "CALL 911 IMMEDIATELY" interstitial. No booking UI shown. Warning logged (timestamp, user ID, device) as legal evidence.
- Heat conditions: if Dallas is under an NWS excessive heat warning, the app auto-surfaces urgent AC repair as the primary option on the home screen.
- ToS includes safe harbor language: "Home Agent is not a substitute for emergency services." Attorney must review before launch.

---

### 4.12 Home Profile

**Progressive profile — starts minimal, grows with each interaction:**
- At sign-up: address + email only. No lengthy onboarding form.
- After each HVAC service: AI captures unit model, age, and condition.
- After an insurance quote: captures sq footage, roof type, construction year.
- After a plumbing repair: captures pipe material and condition.

**Why progressive (not detailed upfront):**
- Zero sign-up friction
- Data stays current (built from real interactions, not a one-time form that goes stale)
- Creates a switching cost: after 5+ interactions, the AI "knows your home" in a way no competitor can replicate without that history

**Data architecture requirement:** Every interaction must capture structured data (equipment model, part replaced, cost, outcome, timestamps) from day one. This feeds the future agent-to-agent intelligence layer (V4+).

---

### 4.13 Membership

> ⏳ **Tier structure and pricing are pending final decision.** See Section 9.2 for the open decision. The strategic direction below is approved.

**Strategic direction — Costco-inspired two-tier model:**
- Free tier gets the full core experience (AI diagnosis, DIY suggestions, pro booking, payment). Membership adds premium perks on top.
- Two tiers: Home Agent+ (entry) and Home Agent Premier (premium)
- Bundle perks so perceived value clearly exceeds the fee. Price so that one waived visit fee effectively pays for the membership.
- 100% satisfaction guarantee on the membership itself (cancel anytime, prorated refund).
- Progressive value: the longer a homeowner is a member, the more their home profile builds — increasing switching cost.

**Proposed perks (pending pricing confirmation):**

**Tier 1 — Home Agent+**
- One waived visit fee per year
- Priority matching with top-rated pros
- Annual AI home health report
- Proactive maintenance reminders
- Extended dispute support

**Tier 2 — Home Agent Premier**
- Everything in Home Agent+
- Property damage protection (facilitated through pro's insurance)
- 4 scheduled video consultations per year (quarterly, seasonal)
- 5% discount on visit fees only (not on job costs — discount absorbed by the pro)
- Insurance renewal auto-shopping (when V4 AI capability is available)

**Video consultations:** Scheduled format (not on-demand). Homeowner books a time slot → matched with an available pro → live video call for remote diagnosis or DIY guidance. Pro earns a flat fee per call.

---

## 5. Platform Operations

### 5.1 Customer Support & Dispute Resolution

**Support tiers:**

**Tier 0 — Self-service (~60% of issues):**
- In-app FAQ and help center
- Automated status updates (booking confirmed, pro en route, job complete, payment processed)
- Rescheduling and cancellation handled entirely in-app

**Tier 1 — AI support agent (~25% of issues):**
- In-app chat with AI support that has access to job records, chat history, and payment status
- Auto-escalates to Tier 2 if not resolved within 3 exchanges

**Tier 2 — Human support (~15% of issues):**
- At launch: founder handles support directly (intentional — maximum learning signal)
- Hire first support agent when volume exceeds ~20 tickets/week
- Handles: Repair Guarantee claims, payment disputes, pro behavior complaints, account issues
- Response target: <4 hours during business hours, <24 hours evenings/weekends

**Dispute resolution process:**

**Step 1 — Direct resolution (24-hour window):**
Platform prompts both parties to resolve via in-app chat. Most scope/price disagreements resolve here.

**Step 2 — Platform mediation:**
Either party can escalate to "Request Mediation." Support agent reviews the full evidence trail: original request, AI estimate, confirmed quote, chat log, before/after photos, and payment records. Resolution options: full refund, partial refund, redo by original pro, redo by new pro (Repair Guarantee), or no action if claim is unfounded. Target: resolution within 48 hours of escalation.

**Step 3 — Final decision (rare):**
Platform makes a binding decision based on evidence. For claims under $500, the platform's decision is presented as a recommended resolution (not binding arbitration) — either party retains the right to pursue standard legal channels. Attorney must draft this language to comply with Texas consumer protection law.

**Two dispute windows (see also Section 4.6):**
- **Completion dispute — 48-hour window:** Job incomplete at delivery. Pro not yet paid. Payment held.
- **Warranty claim — within pro's warranty window:** Work failed after accepted completion. Pro already paid. Platform enforces via Repair Guarantee.

**Payment hold rules (completion disputes only):**
- Hold triggered when: dispute filed within 48 hours AND homeowner provides a minimum description + at least one piece of evidence (photo, chat reference, or written detail).
- Bare "I'm not satisfied" without supporting detail does NOT trigger an automatic hold — prevents bad-faith freezing of pro payments.
- Pro notified immediately of the hold with the stated reason.
- Funds released to the appropriate party once the dispute resolves.

**Auto-escalation triggers (immediate human review):**
- Any mention of physical safety concerns
- Property damage claims
- Final price exceeds estimate by >25%
- Pro with 3+ disputes in 30 days
- Homeowner with 3+ disputes in 30 days (bad-faith pattern review)

---

### 5.2 Analytics & Reporting

**10–12 core metrics across four categories. Real-time dashboard visible to the founding team.**

**Growth metrics:**
| Metric | Target |
|--------|--------|
| Active pros (completed ≥1 job in last 30 days) | 30 at Month 6 |
| Homeowner sign-ups / active homeowners | 500 registered; 15–25% active |
| Job funnel: requests → matched → completed | Conversion between these 3 is the health signal |
| Geographic coverage (% of target zip codes with ≥3 available pros) | 100% of launch zip codes |
| Time to first job (days from pro sign-up to first completed job) | <14 days |

**Quality metrics:**
| Metric | Target |
|--------|--------|
| Average pro rating | ≥4.3 stars |
| Job completion rate (matched → completed) | ≥90% |
| Repair Guarantee claim rate | <5% of completed jobs |
| Median response time: request → pro confirmation | <2 hours (standard), <15 min (emergency) |

**Economic metrics:**
| Metric | Note |
|--------|------|
| Gross Merchandise Value (GMV) | Total dollar value of completed jobs |
| Take rate | Actual commission collected ÷ GMV; should track near tiered schedule |
| Customer Acquisition Cost (CAC) | Marketing spend ÷ homeowners who completed ≥1 job |
| Monthly burn rate | Marketing + tech + support + overhead |

**Operational metrics:**
| Metric | Target |
|--------|--------|
| Pro utilization (jobs/active pro/month) | Low = supply/demand imbalance |
| Disintermediation rate (proxy) | <15% |
| Support tickets per 100 completed jobs | Tracks UX and quality health |
| App crash rate / uptime | Standard technical health |

**Dashboard implementation:**
- Phase 1 (launch): Google Sheets, updated daily by founder. Functional before investing in tooling.
- Phase 2 (post-PMF): Real-time dashboard (Metabase, Grafana, or Retool on production DB).
- Daily standup metric: "Yesterday: X requests, Y completions, Z revenue, $W burn."

---

## 6. Legal & Compliance

### 6.1 HVAC Licensing (TDLR)

All HVAC pros must hold a valid Texas TDLR Air Conditioning and Refrigeration (ACR) license:
- **Class A:** Unrestricted. Required for most residential and all commercial work.
- **Class B:** Limited to cooling systems under 25 tons and heating under 1.5M BTU/h. Sufficient for most residential jobs.

**V1: Founder manually verifies each license** using the TDLR public license lookup tool (no public real-time API exists). License number submitted by the pro is checked manually before account activation. **V2: automated verification** via API or scrape when a reliable automated path becomes available.

License expiration is tracked by storing the expiration date at verification; pros receive automated 60-day and 30-day renewal reminder notifications. Expired license = automatic removal from matching until renewed and re-verified.

Home Agent only accepts licensed contractors (not technicians). The contractor holds the liability.

### 6.2 Insurance Requirements for Pros

- TDLR requires $300,000 aggregate general liability insurance for ACR contractors.
- Home Agent additionally requires: workers' compensation (if the pro has employees) and auto insurance (for service vehicles).
- COIs uploaded at onboarding, verified annually. Expired COI = removal from matching.

### 6.3 Platform Legal Structure

Home Agent operates as a **technology marketplace**, not a contractor. Pros are independent contractors, not employees.

**Independent contractor classification risk:** The platform's scheduling rules and commission structure could be cited as evidence of employer-level control. Key mitigations: pros set their own hours, use their own tools, can reject jobs without penalty, and can work on competing platforms. Attorney must review the onboarding agreement and platform policies before launch.

Terms of Service must clearly state: *"Home Agent is a marketplace platform. All services are performed by independent, licensed contractors. Home Agent is not a party to the service agreement between the homeowner and the pro."*

### 6.4 Insurance Marketplace Compliance

Texas requires a TDI license for anyone selling, soliciting, or negotiating insurance. Home Agent's insurance feature is structured as a **referral/lead-gen model** (not brokerage) — the platform shows quotes but does not bind policies or collect premiums. This avoids the TDI licensing requirement. If the model evolves to allow in-app policy purchase, a TDI license or MGA partnership is required.

### 6.5 Data Privacy (TDPSA)

The Texas Data Privacy and Security Act (effective July 1, 2024) applies with no revenue or consumer-count threshold. Required:
- Consumer rights: access, correction, deletion, portability, opt-out of data sales and targeted advertising
- Privacy policy disclosing: categories of data collected, purpose, third parties, and how to exercise rights
- Honor Global Privacy Control (GPC) signals automatically (effective January 1, 2025)
- 30-day cure period for violations before AG enforcement ($7,500 per violation)

**TRAIGA (Texas Responsible AI Governance Act, effective January 1, 2026):** Home Agent's AI matching and diagnosis features likely fall under this act. Attorney must advise on disclosure requirements before launch.

### 6.6 Payment Compliance (PCI DSS)

Home Agent does not store credit card numbers. All processing goes through Stripe Connect (PCI Level 1 certified). Platform stores only Stripe customer IDs and payment method tokens.

### 6.7 Pre-Launch Legal Checklist

- [ ] Engage a Texas-licensed attorney for Terms of Service, Privacy Policy, and contractor agreement review
- [ ] Register as a business entity in Texas (LLC recommended)
- [ ] Obtain general liability insurance for the platform itself
- [ ] Confirm insurance comparison feature structure with TDI (no license required)
- [ ] Build manual TDLR license verification workflow for founder use at V1 (no public API — founder performs lookup via TDLR tool; V2 automates this)
- [ ] Implement TDPSA-compliant privacy controls (consent management, data deletion, GPC support)
- [ ] Review TRAIGA requirements with attorney for AI features
- [ ] Attorney review of emergency services safe harbor ToS language

---

## 7. User Flows

### Flow 1: Home Repair (HVAC)

```
Homeowner opens app
  → Describes problem in chat ("My AC is blowing warm air")
  → AI asks follow-up questions (thermostat settings, filter condition, etc.)
  → AI suggests 2–3 DIY fixes with instructions
  → Homeowner tries DIY fixes → problem persists → taps "Book a Pro"
  → AI shows estimated price range ($150–$300)
  → AI shortlists 2–3 best-fit HVAC pros with estimated prices
  → Homeowner selects a pro → picks available time slot
  → Pro confirms within 15 minutes
  → Visit fee ($50–$75) disclosed upfront
  → Homeowner enters card → platform places payment hold (authorization)
  → Pro arrives → diagnoses → confirms or adjusts price
      → If price increase >10%: pro submits reason → AI validates → homeowner approves or requests 2nd opinion
  → Homeowner decision:
      → Hires same pro: visit fee waived → rolled into total job cost
      → Wants 2nd opinion: first visit fee captured from hold → new pro matched → new hold placed
  → Pro completes repair → uploads before/after photos
  → Pro marks job complete in Home Agent Pro app
  → Homeowner reviews work → provides digital signature
  → Platform captures (charges) authorized amount from homeowner's card
  → 48-hour dispute window begins; pro payout held during this period
  → If no dispute filed → platform initiates ACH payout via Stripe Connect
  → Platform deducts tiered commission (18% / 10% / 5% by job size)
  → Funds deposit in pro's bank account within 2–3 business days
  → Both parties rate each other
  → Home profile updated with HVAC system details
```

### Flow 2: Home Insurance Quote

```
Homeowner opens app
  → Selects "Insurance" → "Get Home Insurance Quotes"
  → AI collects property details (or pulls from progressive home profile)
  → Platform anonymizes data → sends to 3 partner agencies
    (name, phone, email NOT shared)
  → Agencies submit quotes through the platform
  → AI presents quotes side-by-side with plain-English comparison
  → AI highlights coverage differences and flags gaps
  → Homeowner selects preferred quote
  → Platform reveals homeowner contact info to winning agency only
  → Agency contacts homeowner to finalize and bind policy
  → Platform earns referral fee
  → Home profile updated with insurance details
```

### Flow 3: Pro Onboarding

```
Pro downloads Home Agent Pro app
  → Creates account (name, business name, service area, categories)
  → Uploads TDLR license number → founder manually verifies via TDLR lookup tool (V1: no API)
  → Submits to background check (Checkr / Sterling) → pays fee (~$30–$50)
      → Background check is ASYNC — results take 2–5 business days
      → Account status set to "Pending" immediately; Checkr sends webhook callback when complete
      → Webhook triggers account state change: Pending → Active (clear) or Pending → Rejected (failed)
  → Uploads COI (general liability + workers' comp)
  → Sets weekly availability windows + same-day cutoff time
  → Optional: syncs Google Calendar / Outlook
  → Opts in or out of urgent jobs
      → If opted in: sets separate urgent availability hours
  → Adds bank account for direct deposit (Stripe Connect)
  → Account status stays "Pending" until: license verified (founder) + background clear (webhook) + COI current
  → When all three confirmed → account activated → pro appears in AI matching pool
```

### Flow 4: Scope Change / Price Increase

```
Pro diagnoses job → determines repair cost exceeds estimate by >10%
  → Pro submits written reason for increase in the app
  → Platform notifies homeowner with the pro's written reason for the increase
      (V1: no AI cross-reference — no historical job data exists at launch to compare against.
       V2: AI cross-references against historical job data to flag suspicious markups
       and provide homeowner context: "Based on N similar jobs, this is within/above normal range.")
  → Homeowner receives notification with pro's stated reason
  → Homeowner options:
      → Approve revised price → pro proceeds
      → Request 2nd opinion → pays visit fee for new pro → new hold placed
```

### Flow 5: Repair Guarantee Claim

```
Homeowner reports issue within pro's stated warranty window
  → Platform notifies original pro → pro has 48 hours to respond and schedule a fix
  → If pro responds and fixes → resolved
  → If pro does not respond within 48 hours OR refuses:
      → Platform reviews evidence (photos, chat logs, AI assessment)
      → If claim is valid → platform auto-matches a replacement pro
      → Replacement pro completes the fix at no charge to the homeowner
      → Cost of redo charged to original pro (deducted from future earnings)
      → Original pro receives a strike on their record
      → Repeated strikes → deactivation
```

---

## 8. Competitive Positioning

### Why Commission-on-Completion Wins

Incumbents cannot switch from pay-per-lead to commission-on-completion without destroying their business models:
- Angi's lead revenue = 70% of total revenue
- Thumbtack hit ~$500M from lead fees in 2025
- Both are structurally locked. Classic innovator's dilemma.

Home Agent builds commission-first from day one. This is only possible as a startup.

### Feature Comparison

| Dimension | Home Agent | Angi | Thumbtack | TaskRabbit |
|-----------|-----------|------|-----------|------------|
| **How pros pay** | 18% / 10% / 5% tiered commission on completion only | $200/mo + $15–120/lead | $15–80+/lead | 15% + 7.5% per task |
| **Lead sharing** | Exclusive (1:1 match) | Shared 3–8 pros | Shared 4–5 pros | Exclusive |
| **Matching model** | Hybrid AI shortlist (2–3 pros, homeowner picks) | Browse + filter list | Browse bids | Browse + select |
| **AI diagnosis** | Chat + DIY first | None | Photo/voice AI (2026) | None |
| **DIY content** | Core feature | Cost guides only | Cost guides only | None |
| **Price transparency** | AI-validated ranges | Pro sets price | Pro sets price | Hourly rate |
| **Pro vetting** | License + background + insurance (mandatory) | Strong (Angi Certified) | Background optional | Basic background |
| **Guarantee** | Home Agent Repair Guarantee + $500–1K fallback | Happiness Guarantee | $1K money-back | $1M damage only |
| **Fraud detection** | AI price validation | Manual review | Manual review | None |
| **Insurance** | Integrated quotes | None | None | None |
| **Home profile** | Progressive AI-built | None | None | None |

### Competitors to Monitor

| Competitor | Threat Level | Notes |
|-----------|-------------|-------|
| Thumbtack AI (April 2026) | Medium | Only incumbent investing in AI diagnosis. No DIY-first, no home memory, no price validation. |
| Hint (Martha Stewart, $10M seed, May 2026) | Low | AI home monitoring and advice only. No pro marketplace. |
| Lowe's HomeCare+ ($99/yr, March 2026) | Low | Associate-powered maintenance subscription. Not a marketplace. |

---

## 9. Open Decisions

Section 9.1 (Tech Stack) is finalized. Sections 9.2 and 9.3 remain pending and will be finalized in dedicated sessions before those features enter engineering.

---

### 9.1 Tech Stack & AI Architecture

> **Status:** Finalized — ready for engineering handoff  
> **Guiding constraint:** Solo founder / 1–2 dev team. Every decision optimizes for managed services, minimal ops burden, and fast time-to-market. No self-hosted infrastructure.

---

#### 9.1.1 Architecture Principles

1. **Managed everything.** If a cloud provider can run it, don't self-host it. Ops time is the scarcest resource.
2. **GCP-native.** Google Cloud as the single infrastructure provider. Reduces vendor sprawl and simplifies billing, IAM, and networking.
3. **Right language per layer.** TypeScript for mobile apps (Expo/React Native). Python for backend API and AI pipeline. Each language plays to its strengths — Python's AI/ML ecosystem is unmatched.
4. **Monorepo.** Both mobile apps share a TypeScript monorepo. Backend API is a separate Python repo. Shared contracts via OpenAPI spec generated from FastAPI.
5. **Model-agnostic AI.** Abstract LLM calls behind a service layer so the underlying model can be swapped without touching business logic.
6. **Cross-domain data from day one.** Every interaction writes structured data (equipment, cost, outcome, timestamps) to a shared schema — even if cross-domain features (repair → insurance) are V3+.

---

#### 9.1.2 System Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                     CLIENTS                              │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐ │
│  │ Home Agent  │  │ Home Agent  │  │ Pro Web Dashboard│ │
│  │ (Expo/RN)   │  │ Pro (Expo)  │  │ (Next.js)        │ │
│  └──────┬──────┘  └──────┬──────┘  └────────┬─────────┘ │
└─────────┼────────────────┼──────────────────┼────────────┘
          │                │                  │
          ▼                ▼                  ▼
┌──────────────────────────────────────────────────────────┐
│                  API LAYER (GCP)                          │
│  ┌──────────────────────────────────────────────────────┐│
│  │       Python API (FastAPI) — Cloud Run               ││
│  │  Routes: /jobs, /matching, /payments, /ai, /auth     ││
│  └──────────────────────┬───────────────────────────────┘│
└─────────────────────────┼────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────────────┐
│  GCP Data    │ │  AI Layer    │ │  Third-Party APIs    │
│  ─────────── │ │  ─────────── │ │  ──────────────────  │
│  Cloud SQL   │ │  Vertex AI   │ │  Stripe Connect      │
│  (PostgreSQL │ │  (Gemini)    │ │  Twilio              │
│  + pgvector) │ │  pgvector    │ │  Checkr              │
│  Firebase    │ │  (RAG store) │ │  TDLR                │
│  Auth        │ │              │ │  Google Maps         │
│  Cloud Store │ │              │ │                      │
└──────────────┘ └──────────────┘ └──────────────────────┘
```

**Why separate API + managed data services?** Cloud SQL and Firebase handle the data plane (database, auth, file storage) as fully managed GCP services. The FastAPI app on Cloud Run handles the business logic plane (payment orchestration, matching algorithm, AI pipeline, third-party integrations) where full control over execution flow, error handling, and testing matters. Everything stays within GCP's IAM and networking perimeter.

---

#### 9.1.3 Frontend

**Framework: Expo (React Native) — v52+**

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Cross-platform framework | Expo (React Native) | One codebase → iOS, Android, web. $45M Series B (April 2026), production-proven, largest ecosystem. |
| Monorepo tool | Turborepo + pnpm | Industry standard for Expo monorepos. Incremental builds, shared caching. |
| Navigation | Expo Router (file-based) | Convention-over-configuration. Built-in deep linking. |
| State management | Zustand + TanStack Query | Zustand for client state (simple, tiny). TanStack Query for server state (caching, invalidation, optimistic updates). |
| UI component library | Tamagui or NativeWind | Cross-platform styling with near-native performance. Decision at sprint 0 based on developer preference. |
| Maps | react-native-maps + Google Maps SDK | Pro proximity display, GPS ETA tracking. |
| Push notifications | expo-notifications → FCM (Android) + APNs (iOS) | Expo manages the token lifecycle. Server sends via FastAPI route using Firebase Admin SDK. |

**Monorepo structure:**

```
home-agent-mobile/                # TypeScript monorepo (Turborepo + pnpm)
├── apps/
│   ├── homeowner/                # Expo app — homeowner-facing
│   ├── pro/                      # Expo app — pro-facing
│   └── web-dashboard/            # Next.js — pro analytics dashboard (V1.1)
├── packages/
│   ├── shared/                   # TypeScript types, API client, utils
│   ├── ui/                       # Shared UI components
│   └── config/                   # ESLint, TypeScript configs
├── turbo.json
└── package.json

home-agent-api/                   # Python repo (separate)
├── app/
│   ├── api/                      # FastAPI route modules
│   ├── core/                     # Config, security, dependencies
│   ├── models/                   # SQLAlchemy/SQLModel ORM models
│   ├── services/                 # Business logic (matching, payments, AI)
│   └── workers/                  # Cloud Tasks handlers
├── tests/
├── Dockerfile
├── pyproject.toml
└── requirements.txt
```

**Two repos, not one monorepo.** Python and TypeScript toolchains (linters, formatters, CI, dependency management) don't share well in a single repo. The API contract between them is an OpenAPI spec auto-generated by FastAPI — the TypeScript client is generated from it.

**Two Expo apps, not one with role switching.** The homeowner and pro apps have fundamentally different navigation, UI, and permissions. A role toggle adds complexity without benefit. Shared business logic lives in `packages/shared`.

**Build & deploy:** Expo Application Services (EAS) for cloud builds, OTA updates, and app store submissions. No local Xcode/Android Studio required for routine releases.

---

#### 9.1.4 Backend & Database

**API Server: Python + FastAPI on GCP Cloud Run**

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Runtime | Python 3.12 | Best-in-class AI/ML ecosystem (Vertex AI SDK, LangChain, data processing). Strong third-party SDK support (Stripe, Twilio, Checkr). |
| Framework | FastAPI | Async-native, auto-generated OpenAPI docs, built-in Pydantic validation, high performance (Uvicorn/ASGI). |
| Hosting | GCP Cloud Run | Serverless containers — scales to zero when idle, auto-scales under load. Deploy via `gcloud run deploy` from Dockerfile. No cluster management. |
| ORM | SQLModel | Built by FastAPI's creator. Combines SQLAlchemy (queries) + Pydantic (validation) in one model definition. Type-safe, async-compatible. |
| Validation | Pydantic v2 | Built into FastAPI. Request/response validation, settings management, structured LLM output parsing. |
| Background jobs | GCP Cloud Tasks + Cloud Scheduler | Cloud Tasks for async work (payout scheduling, AI moderation, notification dispatch). Cloud Scheduler for cron (license expiry checks, analytics snapshots). Fully managed — no Redis to operate. |

**Database: Cloud SQL for PostgreSQL + pgvector (GCP-managed)**

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Database | Cloud SQL for PostgreSQL 15+ | Fully managed PostgreSQL on GCP. Automated backups, failover, maintenance. Private networking to Cloud Run via VPC connector. |
| Vector store | pgvector extension | RAG embeddings stored alongside relational data in the same Cloud SQL instance. No separate vector DB to manage. |
| Auth | Firebase Auth | Email + phone + social login. GCP-native, integrates directly with Cloud Run via Firebase Admin SDK. JWT-based. |
| Realtime | Firebase Realtime Database (or Firestore) | WebSocket-based subscriptions. Powers in-app chat and live job status updates. GCP-native, no additional vendor. |
| File storage | Google Cloud Storage (GCS) | Photos (before/after), documents (COIs, licenses), chat attachments. CDN via Cloud CDN. Signed URLs for secure access. |
| Cron | Cloud Scheduler | Scheduled tasks: license expiry checks, insurance renewal reminders, daily analytics snapshots. Triggers Cloud Tasks or Cloud Run endpoints. |

**Core data model (simplified):**

```
users
  ├── homes (1:many)
  │     ├── equipment (1:many)          ← progressive profile
  │     ├── service_history (1:many)    ← cross-domain data layer
  │     └── insurance_policies (1:many)
  ├── jobs (1:many, as homeowner or pro)
  │     ├── job_messages (1:many)       ← chat
  │     ├── job_photos (1:many)
  │     ├── payments (1:1)
  │     └── reviews (1:2, one per party)
  └── pro_profiles (1:1, pro users only)
        ├── licenses (1:many)
        ├── coi_documents (1:many)
        ├── availability_windows (1:many)
        └── stripe_connect_account_id
```

Every `service_history` record captures structured fields: `equipment_model`, `part_replaced`, `cost`, `outcome`, `warranty_duration`, `timestamps`. This is the cross-domain data layer that feeds future AI intelligence (Section 2).

---

#### 9.1.5 AI & LLM Pipeline

**Primary LLM: Google Gemini via Vertex AI**

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Primary model | Gemini 2.5 Pro | Strong long document analysis (insurance policies), multi-step instruction following (diagnosis flow), and structured output. GCP-native via Vertex AI — single billing, IAM, and low-latency networking with Cloud Run. |
| Fast model | Gemini 2.5 Flash | Ultra-fast, low-cost model for high-volume tasks: chat moderation, review sentiment analysis, emergency classification. |
| Embedding model | Vertex AI text-embedding-005 | GCP-native embeddings for RAG. High quality, consistent billing through Vertex AI. No additional vendor. |
| Abstraction | LLM service layer (custom) | Thin wrapper over the Vertex AI Python SDK. All LLM calls go through one `AIService` class — swap models or providers without touching business logic. |

**RAG pipeline (Section 4.1 content strategy):**

```
Curated content (HVAC guides, DIY instructions)
  → Chunked (512 tokens, 50-token overlap)
  → Embedded (text-embedding-005 via Vertex AI)
  → Stored in pgvector (Cloud SQL)

User query arrives:
  → Embedded → cosine similarity search (top 5 chunks)
  → If match score ≥ 0.78: inject chunks as context → Gemini generates grounded response
  → If no match: Gemini generates from its own knowledge, following the structured format
      (Symptoms → Possible Causes → Solutions for repair requests)
```

**Structured data extraction (progressive home profile):**

After every AI conversation, Gemini extracts structured data using function calling / controlled generation:

```json
{
  "equipment_identified": {
    "type": "air_conditioner",
    "brand": "Carrier",
    "model": "24ACC636A003",
    "estimated_age_years": 12
  },
  "symptoms": ["blowing warm air", "compressor not engaging"],
  "diy_attempted": true,
  "booking_recommended": true
}
```

This data auto-populates the home's progressive profile without the homeowner filling out forms. Gemini's controlled generation mode guarantees JSON schema compliance, ensuring reliable structured extraction.

**AI features by function:**

| Function | Model | How it works |
|----------|-------|-------------|
| Diagnosis & DIY chat | Gemini 2.5 Pro | RAG-augmented conversation with structured fallback (Section 4.1) |
| Insurance comparison | Gemini 2.5 Pro | Ingests 3 policy quote PDFs, generates plain-English comparison table |
| Price validation | Gemini 2.5 Pro | Compares pro quote against historical job data (same zip, same issue, same equipment). Flags outliers >1.5 std dev. |
| Chat moderation | Gemini 2.5 Flash | Scans messages for off-platform payment requests, phone numbers, abusive language. Real-time, async via Cloud Tasks. |
| Emergency validation | Gemini 2.5 Flash | Classifies request as emergency vs. standard based on symptom description + weather data. |
| Review fraud detection | Gemini 2.5 Flash | Flags reviews submitted <60s, from no-payment accounts, or in suspicious clusters. |
| Home profile extraction | Gemini 2.5 Pro (function calling) | Extracts structured equipment/condition data from every AI conversation. |

---

#### 9.1.6 Payments — Stripe Connect

**Account type: Express**

Express accounts are the right balance for V1: Stripe handles pro onboarding, identity verification, and provides pros a basic dashboard — eliminating weeks of custom onboarding UI work.

| Component | Implementation |
|-----------|---------------|
| Pro onboarding | Stripe Connect Express. Pro clicks "Set up payments" → Stripe-hosted onboarding flow → returns to app. |
| Card authorization | `PaymentIntent` with `capture_method: 'manual'`. Hold placed at booking for estimated total (visit fee + job estimate). |
| Capture | After homeowner sign-off, `PaymentIntent.capture()` for the final amount. |
| 48-hour hold | Capture happens immediately on sign-off. Payout to pro is delayed 48 hours via scheduled transfer. |
| Commission deduction | `application_fee_amount` on the PaymentIntent. Stripe automatically routes the platform's cut. |
| Pro payout | Standard Stripe Connect payout schedule (2–3 business day ACH). No instant payout — protects against post-dispute fund exposure (Section 4.3). |
| Visit fee logic | If homeowner hires same pro: original hold captures full amount (visit fee absorbed). If 2nd opinion: first visit fee captured → new PaymentIntent for new pro. |
| Webhooks | `payment_intent.succeeded`, `payment_intent.payment_failed`, `account.updated`, `payout.paid`, `charge.dispute.created`. Processed via FastAPI webhook route. |

**Commission configuration:** Stored in a `platform_config` table, not hardcoded. Rates (18% / 10% / 5%) can be adjusted via admin without a deploy.

---

#### 9.1.7 Communication & Notifications

| Channel | Technology | Use Case |
|---------|-----------|----------|
| In-app chat | Firebase Realtime Database (or Firestore with listeners) | Primary communication. Text, photos, file attachments. Messages write to Firebase → realtime listeners broadcast to both parties. Job metadata synced back to Cloud SQL for analytics and dispute evidence. |
| Masked phone calls | Twilio Programmable Voice + number pool | Urgent coordination (gate codes, schedule changes). Pool of ~20 proxy numbers, recycled 48h after job completion. |
| SMS | Twilio Programmable Messaging | Booking confirmations, reminders (24h and 2h before), pro en-route alerts. Fallback for users without push enabled. |
| Push notifications | Expo Notifications → FCM (Android) + APNs (iOS) | Real-time alerts: new match, booking confirmed, pro en route, job complete, payment processed. |
| Email | Resend (or SendGrid) | Transactional: receipts, payout confirmations, weekly pro earnings summary. Not marketing in V1. |

**GPS-based ETA:** When pro marks "en route," the pro app shares location via Expo Location (foreground only). API calculates ETA using Google Maps Distance Matrix API and pushes updates to the homeowner every 2 minutes. Location sharing auto-stops when pro marks "arrived."

---

#### 9.1.8 Third-Party Integrations

| Integration | Provider | Purpose | Integration Method |
|-------------|----------|---------|-------------------|
| License verification | TDLR (Texas) | Verify HVAC contractor license at onboarding + expiry tracking | **V1: no integration — founder performs manual lookup via TDLR public search tool. No public real-time API exists.** V2: automated via API or scrape when available; abstract behind a `LicenseVerificationService` from day one so V1 manual flow and V2 automated flow share the same interface. |
| Background checks | Checkr | Criminal history, sex offender registry, identity verification | Checkr API + webhooks for async results |
| Maps & geocoding | Google Maps Platform | Pro proximity scoring, ETA calculation, address validation | Maps SDK (mobile), Distance Matrix API, Geocoding API (server) |
| Calendar sync | Google Calendar API + Microsoft Graph API | Two-way sync: read free/busy, create job events | OAuth2 per-pro. Optional at onboarding. |
| Weather | OpenWeatherMap or NWS API | Emergency validation (heat warnings), seasonal AI prompts | Free tier sufficient for V1 volume |

---

#### 9.1.9 Infrastructure & DevOps

| Concern | Tool | Notes |
|---------|------|-------|
| Source control | GitHub (two repos: mobile monorepo + API) | Branch protection on `main`. PR-based workflow. |
| CI/CD (API) | Cloud Build (GCP) | Lint, test, build Docker image, deploy to Cloud Run on merge to `main`. Stays within GCP — no cross-vendor auth. |
| CI/CD (Mobile) | GitHub Actions | Lint, type-check, test on PR for the TypeScript monorepo. |
| Mobile builds | Expo EAS Build | Cloud builds for iOS and Android. No local Xcode/Android Studio needed. |
| OTA updates | Expo EAS Update | Push JS bundle updates without app store review. Critical for fast iteration. |
| Container registry | GCP Artifact Registry | Stores Docker images for Cloud Run deployments. |
| Error tracking | Sentry | Mobile + API. Source maps (mobile) and Python tracebacks (API). Alerts on spike. |
| Product analytics | PostHog (self-serve cloud) | Event tracking, funnels, feature flags. Free tier covers V1 volume. |
| Uptime monitoring | GCP Cloud Monitoring + Uptime Checks | Ping API health endpoint every 60s. Alerting via Cloud Monitoring policies. |
| Logging | GCP Cloud Logging + Python `structlog` | Structured JSON logs. Auto-collected from Cloud Run. Searchable in Cloud Console. No ELK/Datadog overhead at V1. |

**Environments:** Two: `staging` (Cloud SQL staging instance + Cloud Run staging service + Firebase staging project) and `production`. Keeps setup to `git clone` + `pip install` + environment variables for the API, `pnpm install` for mobile.

---

#### 9.1.10 Security Architecture

| Concern | Implementation |
|---------|---------------|
| Authentication | Firebase Auth (JWT). Access tokens in secure storage (expo-secure-store on mobile). Short-lived tokens (1h) with refresh. Firebase Admin SDK on the API verifies tokens. |
| Authorization | Application-level authorization in FastAPI (dependency injection). Role-based access: homeowner, pro, admin. Query scoping ensures homeowners see only their data, pros see only their jobs. |
| API security | Rate limiting (FastAPI `slowapi` middleware). CORS restricted to app origins. Security headers via middleware. |
| PCI DSS | Zero card data touches the platform. All payment data handled by Stripe.js (frontend) and Stripe Python SDK (backend). Platform stores only Stripe customer IDs and payment method tokens. |
| Data encryption | TLS in transit (enforced by Cloud Run + Cloud SQL). AES-256 at rest (GCP default for Cloud SQL and Cloud Storage). |
| TDPSA compliance | Privacy controls built into the API layer: data export endpoint, deletion endpoint (cascading soft-delete), consent tracking table, GPC signal detection. |
| Secrets management | GCP Secret Manager. Accessed via Vertex AI SDK / Secret Manager client in FastAPI. Never in code, never in environment variables for sensitive values. |
| File upload security | Cloud Storage with signed URLs (time-limited, scoped). File type validation (images only for job photos). Max size 10MB. Virus scanning deferred to V2. |

---

#### 9.1.11 V2+ Technical Roadmap

These capabilities are out of scope for V1 but the architecture above supports their future addition without re-platforming:

| Capability | V2 Technical Requirement | V1 Preparation |
|------------|-------------------------|----------------|
| Sound-based diagnosis | Audio upload + ML classification model (Vertex AI AutoML or custom) | GCS bucket for audio files ready. API route stubbed. |
| Video walkthrough | WebRTC or live video streaming | Twilio Video is a natural extension of existing Twilio integration. |
| Predictive maintenance | ML model trained on service_history data | Structured data capture in V1 builds the training dataset. |
| Cross-domain intelligence | Queries across service_history + insurance_policies + equipment | Shared data model and foreign keys already in place. |
| Neighborhood intelligence | Aggregation queries by zip code + equipment model | Geo-indexed data and equipment records captured from V1. |
| Real-time dashboard | Metabase or Retool connected to production DB replica | Cloud SQL read replica available on Cloud SQL Enterprise. |

---

### 9.2 Membership Tiers & Pricing

> ⏳ **Tier pricing is pending owner review. Strategic direction (Costco-inspired two-tier model) is approved. See Section 4.13 for the approved framework.**

Decisions needed:
- Final annual price for Home Agent+ (proposed: $49/year)
- Final annual price for Home Agent Premier (proposed: $99/year)
- Exact perk allocation per tier
- Flat fee per video consultation paid to the pro
- Launch timing: Day 1 or post-PMF add-on?

---

### 9.3 Expansion Plan

> ⏳ **Deferred to a dedicated session requiring market-specific research.**

Topics to be decided:
- Trigger metrics for expansion readiness (job volume, pro utilization, geographic coverage, unit economics)
- Decision criteria for next cities after Dallas
- Category expansion playbook: HVAC → Plumbing → Electrical → Handyman
- Operational scaling requirements (support, legal entity, new city supply recruitment)

---

## 10. MVP Scope — What Ships First

This section defines the hard boundary between what engineers build for the Dallas V1 launch and what is explicitly deferred. Engineering should treat anything marked **Deferred** as out of scope — it does not get designed, built, or tested until explicitly added to a future sprint.

### 10.1 What Ships in V1

**Platform foundation (must exist for any job to complete):**
- Homeowner app (iOS + Android via Expo): account creation, home profile (address + email), chat-based AI triage, pro shortlist display, booking, payment authorization, homeowner sign-off, digital dispute window, 5-star review
- Pro app (iOS + Android via Expo) + web dashboard: onboarding flow, availability calendar, job notifications, job completion marking, photo upload, earnings/payout view
- Fastify API + Supabase backend: all core data models (users, homes, jobs, payments, reviews, pro_profiles, licenses, COIs), RLS, auth
- Stripe Connect Express: payment authorization at booking, capture on sign-off, 48-hour dispute hold, ACH payout to pro after hold clears, tiered commission deduction (18/10/5%)
- AI triage: Claude Sonnet — symptom intake, follow-up questions, DIY guidance (LLM generation only, Symptoms → Causes → Solutions structure), urgency/life-safety classification (two-pass: keyword + LLM)
- Urgent queue: keyword + LLM classification, simultaneous ping to urgent-opted pros, first-accept assignment, $49 dispatch fee, 15-minute timeout fallback
- Life-safety interstitial: full-screen "CALL 911 IMMEDIATELY" for gas/CO/fire keywords, logged with timestamp + user ID
- Pro vetting: TDLR license submission + manual founder verification workflow, Checkr background check (pay at onboarding) + async webhook listener (Pending → Active/Rejected state machine), COI upload + manual review
- In-app chat: text + photos + file attachments, available booking confirmation through 48 hours post-completion, AI red-flag monitoring, message evidence trail
- Scheduling: pro availability windows, 5-slot display, 15-minute pro confirmation window, 24h/2h homeowner reminders, pro "en route" status with ETA
- Reviews: two-way post-job rating (homeowner public, pro platform-internal), verified-only, 14-day window
- Repair Guarantee flow: warranty claim trigger, 48-hour original pro response window, replacement pro match, cost chargeback to original pro
- Urgent services: first-available-urgent-pro assignment, $49 flat dispatch fee
- Basic analytics: job count, GMV, commission earned, pro utilization, review averages (admin dashboard — not public)
- Landing page (ships first, before any app code): static page + embedded form (Typeform/Tally/Google Forms → Google Sheet), email + Dallas zip capture, goal 500 waitlist sign-ups

**Insurance (conditional — ships in V1 only after partnerships confirmed):**
- Insurance quote flow: property data collection, anonymized send to partner agencies, side-by-side quote comparison with plain-English AI summary, contact reveal on selection, referral fee tracking
- Feature is behind a feature flag, off by default until ≥3 partner agency agreements are signed

### 10.2 What Is Explicitly Deferred (Not V1)

| Feature | Deferred To | Reason |
|---------|-------------|--------|
| RAG-based curated content | V2 | No curated library exists at launch; RAG layer is architecturally ready but not activated |
| AI price validation (cross-reference vs. historical data) | V2 | No historical job data exists at launch |
| TDLR auto-verification via API or scrape | V2 | No public real-time API exists; founder manual lookup is sufficient at launch scale |
| Masked phone calls (Twilio proxy) | V2 | Operational overhead not justified at V1 volume (~50 active jobs/month); in-app chat handles all coordination |
| Pro skills quiz / video submission | V2 | Self-reported experience + verified license is sufficient for V1 |
| AI price manipulation detection | V2 | Requires historical job data to cross-reference |
| Coverage gap detection (insurance) | V2 | Requires deeper policy parsing and partner API integration |
| In-app policy purchase / binding | V2+ | Requires TDI license or MGA partnership |
| Sound-based HVAC diagnosis | V3 | Hardware + ML capability not available |
| Video walkthrough diagnosis | V3 | Compute and UX complexity; not needed for V1 category |
| Predictive maintenance | V3 | Requires multi-year equipment history |
| Cross-domain intelligence (repair → insurance triggers) | V3 | Requires mature data layer across both verticals |
| AR-assisted diagnosis | V4+ | Hardware dependency (LiDAR); no V1 demand signal |
| Neighborhood intelligence | V4+ | Requires significant data density across many homes |
| HELOC, mortgage, property tax | V2–V3 | Out of HVAC/insurance scope |
| Expansion beyond Dallas | Post-PMF | Defined in Section 9.3 when trigger metrics are met |
| Membership tiers | TBD | Pricing and tier design deferred (Section 9.2) |
| Instant payout (before dispute window) | Never (policy) | Creates irrecoverable fund exposure; not a planned feature |
| Surge pricing for urgent jobs | Never (policy) | Flat $49 dispatch fee is a trust and brand decision |

### 10.3 V1 Launch Gate Criteria

Engineering is complete when ALL of the following are true:

- [ ] A pro can complete onboarding end-to-end (license submitted, background check initiated, COI uploaded, Stripe Connect linked, availability set)
- [ ] Founder can manually verify a submitted TDLR license and activate/reject a pro account
- [ ] Checkr webhook listener receives a test callback and correctly transitions account state (Pending → Active or Rejected)
- [ ] A homeowner can describe an HVAC problem, receive AI DIY guidance, book a shortlisted pro, and get a payment authorization placed — all without leaving the app
- [ ] Life-safety interstitial fires correctly for gas/CO/fire keywords and blocks booking
- [ ] Urgent request triggers simultaneous pro ping (not a shortlist) and first-accept assignment
- [ ] Pro can mark a job complete, homeowner can sign off digitally, and payment capture + 48h dispute hold triggers automatically
- [ ] After the 48h hold clears with no dispute, ACH payout initiates to pro's bank account with correct tiered commission deducted
- [ ] Insurance quote flow is hidden behind a feature flag (off by default); flag can be toggled on by an admin without an app release
- [ ] Dallas waitlist landing page is live and collecting email + zip → Google Sheet

---

---

## 11. Interactive Prototype

**File:** [`prototype/homeagent-prototype.html`](prototype/homeagent-prototype.html)  
**Run:** Open the file in any modern browser — no install, no build step, no server required.

**What it covers:** All V1 MVP flows in a mobile phone frame, switchable between Homeowner App and Pro App.

### 11.1 Homeowner App Flows

| Flow | Screens | Key behavior demonstrated |
|------|---------|--------------------------|
| AI triage chat | `home → chat → diy-guidance` | Scripted conversation with typing indicator; DIY steps accordion |
| Life-safety detection | `chat → lifesafety` | Keyword match (gas/CO/fire) triggers CALL 911 full-screen interstitial, blocks all booking UI |
| Urgent dispatch | `urgent-input → urgent-queue → booking-confirmed` | Simultaneous pro ping animation → first-accept (Marcus) → $49 flat fee |
| Standard booking | `chat → pro-shortlist → pro-profile → schedule → payment → booking-confirmed` | AI shortlist of 3 pros → pro selection → date/time picker → Stripe auth hold disclosure → card entry |
| Job tracking | `booking-confirmed → job-tracking → job-complete → review` | En route animation → before/after photos → digital sign-off → 48-hr dispute window disclosure → 2-way review |
| Insurance quotes | `insurance-home → insurance-quotes → insurance-selected` | Feature-flag badge → 3 agency quotes → AI plain-English summary → contact reveal only on selection |

### 11.2 Pro App Flows

| Flow | Screens | Key behavior demonstrated |
|------|---------|--------------------------|
| Onboarding (5 steps) | `pro-onboarding-1` through `pro-onboarding-5` | TDLR (manual verification note), Checkr async (2–5 day note + webhook state), COI upload, availability grid, Stripe Connect |
| Pending review | `pro-pending` | Checklist showing each gate: TDLR (pending), background check (pending), COI (pending), Stripe (connected) |
| Urgent job accept | `pro-dashboard → pro-job-accept` | Urgent card with pulse animation → 5-min accept window → accept/decline |
| Active job | `pro-job-accept → pro-job-active → pro-job-done` | En Route → Arrived → Complete + photo upload → earnings breakdown with commission deducted |

### 11.3 Tech Stack (prototype only)

| Layer | Choice | Reason |
|-------|--------|--------|
| UI | React 18 via CDN | No build step — open file and it works |
| Styling | Tailwind CSS via CDN + inline styles | Rapid iteration; production app uses NativeWind |
| Python | `python -m http.server 8080` in prototype/ dir | Optional local server for team sharing; file works without it |
| AI responses | Hardcoded script | Simulates Claude conversation without API calls or cost |
| Payments | Mock card form | No Stripe SDK; illustrates the UX and hold/capture disclosure |

*See also: [HomeAgent_Spec_Prep.md](HomeAgent_Spec_Prep.md) — detailed brainstorming, research findings, and rationale behind all decisions in this PRD.*

*See also: [HomeAgent_Pitch_GTM.md](HomeAgent_Pitch_GTM.md) — investor pitch, pro pitch, homeowner pitch, and full Dallas go-to-market strategy with budget scenarios.*
