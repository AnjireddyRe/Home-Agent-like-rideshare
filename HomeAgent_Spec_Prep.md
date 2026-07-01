# Home Agent — Spec Prep Document

> **Status:** Brainstorming in progress  
> **Last updated:** June 28, 2026  
> **Purpose:** Capture all decisions, research, and open questions before writing the full product spec.

---

## 1. Product Overview

**Concept:** An AI-powered platform that serves as the operating system for homeownership. Home Agent provides a single AI agent per home that orchestrates every service the home needs throughout its lifetime — from repairs and maintenance to insurance, mortgage, property tax, home equity, and beyond. V1 launches with HVAC repairs + home insurance in Dallas, TX, but the long-term vision encompasses every physical and financial service a home requires.

**Tagline idea:** "Your AI-powered home concierge." / "The operating system for homeownership."

**The big insight:** Today, homeowners manage 12+ separate companies for different home needs (Angi for repairs, State Farm for insurance, Rocket for mortgage, Ownwell for property tax, etc.) — with zero shared data between them. Home Agent's AI is the connective tissue. Every service feeds every other service, creating compounding intelligence that no single-vertical player can replicate.

**Core differentiators vs. existing platforms (Angi, Thumbtack, Porch):**

- **DIY-first approach** — AI diagnoses the problem and suggests fixes before pushing a pro booking
- **AI-powered fraud/price detection** — cross-references pro quotes against historical job data to protect homeowners
- **Progressive home profile** — builds a "home health record" over time from every interaction
- **Uber-style auto-matching** — no browsing lists of pros; system finds the best match
- **Commission-on-completion pricing** — pros pay nothing unless they earn money (unlike Angi's pay-per-lead model)
- **Cross-platform data moat** — repair data informs insurance, renovations inform equity, insurance claims trigger repairs, property taxes get appealed with real condition data — every domain makes every other domain smarter
- **Full-lifecycle platform** — not just repairs; financial services (insurance, mortgage, HELOC, property tax, warranty) are core to the vision, not add-ons

---

## 2. Key Decisions Made

### 2.1 Launch Strategy
- **Market:** Dallas, TX (single city launch)
- **Categories:** HVAC repairs + Home Insurance (2 categories only)
- **Marketplace approach:** Supply-first (recruit pros before driving homeowner demand)
  - Research: Uber/Lyft both went supply-first. Uber paid drivers to be online; Lyft guaranteed minimum hourly earnings.
  - For Home Agent: Offer free listings, no commission for first N jobs, or guaranteed minimum to recruit pros.

### 2.2 User Experience
- **Interaction model:** Hybrid — chat-based AI for problem diagnosis and DIY suggestions, then structured UI for booking, scheduling, and payment
- **Platforms:**
  - Hybrid mobile app (web app in a native shell using React Native WebView, Flutter WebView, or Capacitor/Ionic) + responsive web app
  - **Two separate apps:** "Home Agent" for homeowners, "Home Agent Pro" for service providers
  - Pro also gets a web dashboard for managing jobs, schedule, and earnings

### 2.3 DIY Content Strategy
- **Approach:** RAG-based (Retrieval-Augmented Generation) with structured fallback
  - **If matching curated content exists:** The LLM is fed the matched curated documents as context and generates its response grounded in that content. (How curated content is collected and indexed is out of scope here.)
  - **If no matching curated content exists:** The LLM generates a response on its own. For repair problem requests, it follows a defined structure:
    1. **Symptoms** — what to check and observe
    2. **Possible causes** — derived from the symptoms
    3. **Solutions** — methods to resolve each possible cause, covering all of them
  - This structured fallback only applies to repair problem requests. Non-repair requests (e.g., insurance quote inquiries) follow standard LLM response behavior.
  - Curated content is always preferred over LLM-generated content when a match exists.

### 2.4 Revenue Model
- **Home repairs (Scenario 1):** Tiered commission on completion
  - Pros pay $0 upfront — "Unlike Angi, you pay nothing until you get paid"
  - Commission deducted from the job payment before pro receives their payout
  - Research showed pros hate pay-per-lead models (Angi charges $15–85/lead, shared with 3–8 contractors, effective acquisition cost ~$1,400/job)
  - **Commission tiers (configurable — can be adjusted at any time without an app release):**

  | Job Value | Commission Rate |
  |-----------|----------------|
  | Under $500 | 18% |
  | $500 – $2,999 | 10% |
  | $3,000 and above | 5% |
- **Insurance (Scenario 2):** Referral fee per policy sold (standard insurance lead gen model)

### 2.5 Matching Model
- **Hybrid AI-assisted matching** — system shortlists 2–3 best-fit pros based on:
  - Proximity to the homeowner
  - Availability
  - Rating/quality score
  - Expertise match to the specific problem
  - Homeowner picks from the shortlist (with estimated price ranges) and books
  - ⚠️ **UPDATED in GTM v2:** Changed from pure Uber-style auto-match to hybrid model after expert review. Auto-match doesn't transfer to high-value home services — homeowners want choice on big jobs, and pros want to qualify their leads. See HomeAgent_Pitch_GTM.md for rationale.

### 2.6 Payment Flow
- **Authorize-then-capture model (identical to hotel pre-authorization):**
  1. **At booking** — homeowner enters card details. Platform places a payment hold (authorization) for the estimated job amount. Card is NOT charged yet.
  2. **Job completion** — pro marks job complete in the Home Agent Pro app. Homeowner reviews and provides a digital signature confirming the work is done.
  3. **Capture** — platform captures (charges) the authorized amount from the homeowner's card after the homeowner signs off.
  4. **48-hour dispute hold** — payment is held for 48 hours after homeowner sign-off. If no completion dispute is filed, the hold clears automatically.
  5. **Pro payout** — platform initiates ACH payout via Stripe Connect after the 48-hour window closes, deducting the tiered commission (18% / 10% / 5% by job size). Funds deposit in the pro's bank account within 2–3 business days. No instant payout option.
- **Pricing structure:** Visit fee + Job fee
  - Visit fee ($50–$75) disclosed upfront at booking; a payment hold is placed for the estimated total (visit fee + job estimate)
  - If homeowner hires the same pro: visit fee waived → rolled into total job cost
  - If homeowner wants a 2nd opinion: first visit fee charged from the hold → new pro matched → new hold placed for second visit
- **All money flows through the platform** — no direct cash/Venmo transactions between parties
- **No payment is collected at sign-up** — card is only requested when a homeowner books a pro

### 2.7 Scope Change / Price Increase Handling
- **10% threshold:** Pro can adjust up to 10% without additional review
- **Beyond 10%:** Pro must submit a written reason for the increase to both the homeowner and the system
- **AI validation:** The AI agent cross-references the reason against historical job data:
  - Checks if similar jobs have required similar price increases
  - Flags suspicious markups (e.g., "compressor replacement" for a job that was initially a simple capacitor swap)
  - If the increase is within normal range, AI informs the homeowner with context (e.g., "Based on 200 similar jobs, this price increase is within normal range for this type of issue")
- **Homeowner options:** Approve the revised price OR request a 2nd opinion from another pro (pays visit fee for the new pro)
- **Goal:** Build trust with homeowners and minimize fraud

### 2.8 Insurance Quote Flow (Scenario 2)
- **Platform collects all homeowner/property data** needed for quoting
- **Anonymized data sharing with agencies:**
  1. Share only property data with 3 agencies (address, sq ft, year built, coverage needs)
  2. Do NOT share homeowner name, phone, or email
  3. Agencies submit quotes back through the platform
  4. Homeowner compares quotes in-app (agency names can be hidden initially as "Quote A, B, C")
  5. Homeowner selects a quote → platform reveals contact info to the winning agency ONLY
  6. Other agencies never get the homeowner's personal info
- **Contractual protection:** Agencies agree that customer data received through the platform can only be used for that specific quote request
- **This solves the disintermediation problem** — agencies can't bypass the platform because they don't have contact info until a quote is selected

### 2.9 AI Role in Insurance (Versioned Roadmap)
- **V1 (Launch):** Plain-English policy comparison — translates jargon, highlights real differences between quotes (e.g., deductible differences, coverage limits)
- **V2:** Coverage gap detection — flags missing coverage based on property details (e.g., "You're in a flood zone but none of these quotes include flood insurance")
- **V3 (The Moat):** Cross-platform intelligence — uses repair data to inform insurance recommendations (e.g., "Your AC is 15 years old, consider equipment breakdown coverage")
- **V4:** Proactive renewal shopping — auto-shops quotes 60 days before renewal, alerts homeowner if a better deal exists
- **Value for agents:**
  - V1: Pre-qualified, data-rich leads with verified property data
  - V2: Risk intelligence from repair history (well-maintained homes = lower risk = more competitive pricing)
  - V3: Cross-sell signals from renovation/repair activity

### 2.10 Pro Vetting & Quality Control
- **Onboarding requirements:**
  1. License verification (mandatory) — cross-check against state databases (Texas TDLR for HVAC), automated via API
  2. Background check (mandatory) — via Checkr or Sterling (~$30–50/pro, paid by the pro at onboarding). Criminal history, sex offender registry, identity verification
  3. Proof of insurance (mandatory) — general liability + workers' comp; platform listed as additionally insured
  4. Skills validation — V1: self-reported experience + license. V2: quiz or video submission of past work
- **Ongoing quality control:**
  - 5-star rating system: punctuality, quality, communication, pricing fairness
  - Minimum rating threshold: below 4.0 after 10+ jobs = warning; below 3.5 = review (city-specific thresholds)
  - Photo verification: before/after photos required; AI flags inconsistencies
  - Price manipulation detection via AI cross-referencing
  - Cancellation/no-show rate tracking: 2 no-shows = temporary suspension
- **Removal process:**
  - Tiered warnings: below-threshold rating → automated warning → 30-day probation (reduced job flow) → deactivation
  - Instant deactivation: safety violations, fraud, discrimination, harassment, working outside the platform
  - Reactivation path: appeal + evidence of improvement (training, certifications) → reinstated on probation
  - Dispute resolution: platform reviews photos, chat logs, and AI assessment

### 2.11 Home Profile
- **Progressive profile approach:**
  - Starts minimal at sign-up (just address + email)
  - AI builds the profile over time from each interaction
  - After an HVAC call: knows the unit model, age, and condition
  - After an insurance quote: knows sq footage, roof type, construction year
  - After a plumbing repair: knows pipe material and condition
  - Each interaction makes the next one smarter and more personalized
- **Why progressive over detailed upfront:** Zero onboarding friction, avoids data staleness, and creates a switching cost (after 5+ interactions, the AI "knows your home")

### 2.12 Warranty & Guarantees
- **Platform backs the Home Agent Repair Guarantee** — if the work isn't right, the platform sends another pro to fix it, free (see Section 2.16 for the full guarantee structure and property damage claim process)
- **Pro sets their own warranty terms** — warranty duration and scope are the pro's responsibility (on top of the platform guarantee)
  - Pro's warranty terms displayed prominently on their profile and at booking time
  - Warranty becomes a competitive differentiator — pros with longer/better warranties rank higher in matching
  - Platform tracks a "warranty honor rate" metric (how reliably a pro handles warranty claims), displayed publicly
- **Pro pays for redos** within their stated warranty window — mandatory, no exceptions
- **Visit fee policy:** No satisfaction guarantee on the visit fee — keep it simple. Visit fee is earned by the pro for showing up. Homeowner recourse is a rating/review.

### 2.13 Trust-Building Mechanisms (Without Platform Guarantee)
Since the platform doesn't guarantee pro work, trust is built through these mechanisms instead:

**Transparency & Accountability:**
- Pro warranty terms displayed prominently on profile and at booking
- "Warranty honor rate" metric — publicly visible, tracks how reliably pros handle claims
- Before/after photo requirement + AI review
- Verified reviews with job details attached (not just stars — includes job type, price, and outcome)
- Pro response to reviews visible publicly
- All vetting badges visible (licensed, insured, background-checked)

**Platform-Facilitated Enforcement:**
- If a pro refuses to honor their stated warranty → penalties (reduced job flow → probation → deactivation)
- Platform mediates disputes as a neutral third party using photos, chat logs, and AI assessment

**Financial Trust Signals:**
- Payment held until homeowner confirms satisfaction (existing flow)
- Post-job AI check-in at 3 days and 30 days ("Is your AC still working well?") — flags issues early

**Dispute Resolution Flow (based on industry research — Thumbtack + Angi best practices):**
1. Homeowner reports issue via app (must be within pro's stated warranty window)
2. Platform notifies pro — pro has 48 hours to respond and schedule a fix
3. If pro responds and fixes → resolved
4. If pro doesn't respond within 48 hours OR refuses → platform reviews evidence (photos, chat logs, AI assessment)
5. If claim is valid → platform sends a replacement pro; cost charged to the original pro (deducted from future earnings)
6. Original pro gets a strike — repeated warranty failures lead to deactivation

**Escalation when pro can't/won't fix:**
- Platform auto-matches a replacement pro to complete the repair
- Cost is charged to the original pro (deducted from future earnings or held deposit)
- Original pro receives a strike on their record

### 2.14 Membership / Subscription Model (⏳ PENDING — Tiers & Pricing TBD)

**Core decision:** Free tier gets the full core experience (AI diagnosis, DIY suggestions, pro booking, payment). Membership adds premium perks on top.

**Research — Competitor Pricing:**
| Platform | Price | Model |
|----------|-------|-------|
| Angi Key | $29.99/yr | 20% off pre-priced projects + home specialist. "90% see ROI on first purchase" |
| Lowe's HomeCare+ | $99/yr | 7 in-home maintenance services (launched March 2026) |
| Amazon Home Services | Free | No membership — Amazon takes 15–20% from pros |
| Industry average | $99–$199/yr | Maintenance + discounts + priority scheduling |

**Key stat:** 51% of homeowners now expect a membership plan from their home service provider (2025 Housecall Pro survey).

**Costco-Inspired Strategy:**
- Two-tier model (like Costco Gold Star / Executive)
- Bundle perks so perceived value clearly exceeds the fee
- Price so one waived visit fee pays for the membership ("the Costco gas trick")
- 100% satisfaction guarantee on the membership itself (cancel anytime, prorated refund)
- Progressive value — the longer you're a member, the smarter the AI gets about your home (switching cost)

**Psychology backing the model:**
- Loss aversion: once members have access, canceling feels like losing something (2x intensity vs. gains)
- Bundled value > standalone: research shows higher perceived value when services are bundled
- Sunk cost commitment: paying upfront drives engagement → more platform usage → more commission revenue
- Seasonal rhythm: quarterly video consultations align with Dallas HVAC seasons (spring prep, summer peak, fall heating, winter)

**Proposed Tiers (pending final decision):**

**Tier 1 — Home Agent+ ($49/year proposed)**
- One waived visit fee per year
- Priority matching with top-rated pros
- Annual AI home health report
- Proactive maintenance reminders
- Extended dispute support

**Tier 2 — Home Agent Premier ($99/year proposed)**
- Everything in Plus
- Property damage protection (facilitated through pro's insurance)
- 4 scheduled video consultations per year (quarterly, seasonal alignment)
- 5% discount on visit fees only (not on job costs — discount absorbed by the pro)
- Insurance renewal auto-shopping (when V4 is available)

**Video consultations:** Scheduled format (not on-demand). Homeowner books a time slot → matched with available pro → live video call where pro guides a DIY fix or diagnoses remotely. Pro earns a flat fee per call.

> ⏳ **Status:** Tier structure, pricing, and exact perk allocation are pending owner review. The Costco-inspired two-tier approach and psychology-backed design are approved as the strategic direction.

### 2.15 Competitive Comparison (vs. Angi, Thumbtack, Porch, TaskRabbit)

**Why incumbents use pay-per-lead (and why they can't switch):**
1. **Disintermediation risk** — Home services are relationship-based. After one good job, homeowner and pro go direct to avoid the fee. Pay-per-lead captures revenue at introduction, before any relationship forms.
2. **Cash flow** — Pay-per-lead = instant revenue. Commission = waiting for job completion.
3. **Verification complexity** — Commission requires controlling the entire payment flow (escrow, confirmation, dispute resolution). Pay-per-lead is just selling contact info.
4. **Incumbents are locked in** — Angi's lead revenue is 70% of total revenue. Thumbtack hit ~$500M revenue in 2025 from lead fees. Switching would destroy their business model. Classic innovator's dilemma.

**Home Agent's structural advantage:** A startup can build commission-first from day one. Incumbents would have to sacrifice billions in existing revenue to match.

**Feature-by-Feature Comparison:**

| Dimension | Home Agent | Angi | Thumbtack | Porch | TaskRabbit |
|-----------|-----------|------|-----------|-------|------------|
| **How pros pay** | 18% / 10% / 5% tiered commission on completion | $200/mo + $15-120/lead | $15-80+/lead | Subscription + leads | 15% + 7.5% per task |
| **Lead sharing** | Exclusive (1:1 match) | Shared 3-8 pros | Shared 4-5 pros | Shared | Exclusive |
| **Matching model** | Hybrid AI shortlist (2–3 pros, homeowner picks) | Browse + filter list | Browse bids | Platform suggests | Browse + select |
| **AI diagnosis** | Chat + DIY first | None | NEW: photo/voice AI (2026) | None | None |
| **DIY content** | Core feature | Cost guides only | Cost guides only | Cost guides | None |
| **Price transparency** | AI-validated ranges | Pro sets price | Pro sets price | 15-20% variance shown | Tasker sets hourly |
| **Pro vetting** | License + background + insurance | Strong (Angi Certified) | Background optional | Varies | Basic background |
| **Guarantee** | Repair guarantee (pro warranty enforced) | Happiness Guarantee | $1K money-back ($10K Plus) | Limited | $1M damage coverage |
| **Fraud detection** | AI price validation | Manual review | Manual review | None | None |
| **Insurance** | Integrated quotes | None | None | Core business (pivoted) | None |
| **Home profile** | Progressive AI-built | None | None | Basic property data | None |
| **Categories** | HVAC + insurance (V1) | 500+ | 1,100+ | Home + insurance | 140+ task types |
| **Scale** | 0 (pre-launch) | ~150K pros | 300K+ pros | 40K+ pros | ~140K taskers |

**Emerging competitors to watch:**
- **Hint (Martha Stewart)** — AI home management platform, $10M seed (May 2026), launching summer 2026. Monitoring/advice only, not a marketplace. Closest to the "AI concierge" positioning but no pro marketplace.
- **Lowe's HomeCare+** — $99/yr subscription, 7 basic maintenance services, associate-powered. Not a marketplace. Backed by massive retail distribution.
- **Thumbtack AI (April 2026)** — Only incumbent investing in AI diagnosis. Text/photo/voice input → AI scopes project → curated pro list. But no DIY-first, no home memory, no price validation.

### 2.16 Platform Guarantee (Decision Made)

**Approach: Hybrid Repair + Money-Back Guarantee**

- **Primary: Repair Guarantee** — "If it's not right, we send another pro to fix it. Free."
  - Builds on existing dispute resolution flow (Section 2.13)
  - Original pro pays for the redo (deducted from future earnings)
  - Platform auto-matches a replacement pro
  - Marketing advantage: "Others give your money back. We actually fix it."
- **Fallback: Money-Back Cap** — $500–$1,000 cap for edge cases where a redo isn't possible (e.g., water damage from botched work)
  - Funded from a 1–2% reserve on GMV
  - Claim window: within pro's stated warranty period
- **Property Damage:** Covered through pro's mandatory insurance (pro must carry general liability + workers' comp with platform listed as additionally insured — per Section 2.10)

**Property Damage Claim Process:**
1. Homeowner reports damage via app (photos required + description of what the pro did)
2. Platform escalates immediately to human support (auto-triggered — per Section 4.4.7)
3. Platform provides homeowner with the pro's COI (Certificate of Insurance)
4. Platform notifies the pro and places a hold on any pending/future earnings
5. Homeowner files a claim directly with the pro's insurance carrier
6. Platform acts as a neutral witness — provides job record, chat logs, photos, and timestamps to the insurance carrier on request
7. If the pro's insurance carrier denies the claim or the pro's policy has lapsed: platform's $500–$1,000 money-back cap applies as a fallback
8. Pro receives a strike → repeated property damage incidents lead to deactivation

> **Marketing name suggestion:** "Home Agent Repair Guarantee"

### 2.17 AI Diagnosis — 10x Strategy (vs. Thumbtack)

**What Thumbtack built (April 30, 2026):**
- Text/photo/voice input → AI interprets problem → curated pro list with "why they're a fit"
- Project hub with AI summaries of phone calls
- 87% of testers found photo/voice valuable
- Rolling out nationwide 2026

**What Thumbtack does NOT do:** No DIY suggestions, no home memory, no price validation, no predictive maintenance, no video/sound diagnosis, no cross-domain intelligence. Every interaction starts from zero.

**Home Agent's 10x AI features (versioned):**

**V1 (Launch):**
1. **DIY-first triage** — AI suggests $0 fixes before pushing a pro. Saves homeowners hundreds, builds massive trust
2. **Home memory** — Progressive profile means the AI knows your specific equipment, history, and past issues. "AC acting up" triggers context-aware diagnosis, not generic questions
3. **AI price validation** — Cross-references quotes against historical data for the exact issue, zip code, and unit type

**V2:**
4. **Sound-based diagnosis** — "Hold your phone near the AC." AI analyzes audio patterns. Clicking = bad capacitor. Hissing = refrigerant leak. Grinding = fan motor bearing. No other platform does this.
5. **Video walkthrough** — Recorded or live video lets AI spot things photos miss (ice on coils, water pooling direction, ductwork condition)
6. **Parts identification** — AI identifies the specific part from photos/model number, shows retail price range, flags excessive markups

**V3:**
7. **Predictive maintenance** — Proactive alerts based on equipment age, usage patterns, and climate data. "Schedule a tune-up before July to avoid a $2,000 emergency."
8. **Cross-domain intelligence** — Repairs inform insurance recommendations, insurance informs repair coverage awareness
9. **AR-assisted diagnosis** — Phone camera overlay highlights frost on coils, identifies model plates, shows where to check the filter

**V4+:**
10. **Neighborhood intelligence** — "47 homes in your area with the same model had this issue. 80% of the time: capacitor ($150-200 fix)."

### 2.18 Long-Term Vision: AI Agent Per Home

**Concept:** Every home on the platform gets a persistent AI agent — a digital twin of the property that monitors, predicts, manages, and communicates with other home agents.

**Agent capabilities:**
- Knows everything about the home (progressive profile, repair history, equipment specs, insurance details)
- Proactively monitors for issues and schedules maintenance
- Communicates with other home agents in a privacy-preserving way (shares aggregated insights, not personal data)

**Agent-to-agent communication use cases:**
- **Repair intelligence:** "12 homes within 3 miles had the same compressor model serviced last year. Best pro: 4.9 stars, avg $280, 2-hour response."
- **Weather events:** "Hail storm hit your zip code. 23 home agents reporting roof damage. Pre-qualified your policy for a claim. Inspection booked for Thursday."
- **Peer recommendations:** "The home 2 doors down renovated their kitchen — rated Contractor X 4.8/5. Want a quote?"
- **Comparative benchmarking:** "Homes like yours average $160/mo energy cost. You're at $240. Found 3 likely causes from your repair history."

**Network effect:** Every new home makes the entire network smarter. This is the ultimate moat — structured intelligence that compounds with scale, unlike Angi/Thumbtack's flat review systems.

**Privacy model:** Agents share patterns and aggregated data, never personal information. Homeowner controls what their agent shares (opt-in per category).

**Implication for V1:** Even though agent-to-agent is V4+, the data architecture must be designed from day one to support this. Every interaction should capture structured data (equipment model, part replaced, cost, outcome, timestamps) that feeds the future agent intelligence layer.

### 2.19 Competitive Weak Spots & Mitigation

| Risk | Severity | Mitigation |
|------|----------|------------|
| **Disintermediation** (pros/homeowners go direct) | Critical | Stack value: payment protection, warranty enforcement, AI price validation, home profile, insurance cross-sell all only work on-platform. Off-platform work = instant deactivation. |
| **Cold start** (chicken-and-egg in Dallas) | Critical | Supply-first: zero-commission first 90 days + guaranteed minimums. Concentrate on 2-3 zip codes initially (density > breadth). "Founding homeowner" waitlist. See detail below. |
| **No platform guarantee perception** | Medium | Rebrand existing flow as "Home Agent Repair Guarantee." Add $500-1K money-back fallback. Message: "We don't just refund — we fix it." |
| **Category breadth** (HVAC-only leakage) | Medium | Intentional tradeoff. Plan expansion: HVAC → Plumbing → Electrical → Handyman (add #3 within 6 months). AI can advise on non-HVAC issues even before pro booking is available. |
| **Zero brand trust** | Medium | Local-first: partner with Dallas trade associations, HVAC supply houses. Video testimonials from first 20 jobs. Radical transparency (show vetting process, AI price validation publicly). |

**Founding Homeowner Waitlist (cold-start detail):**
Pre-launch sign-up page collects homeowner email + address (Dallas zip code only). Waitlist members receive:
- Early access when the platform launches in their zip code
- A "Founding Member" badge on their profile
- One waived visit fee on their first booking

Goal: 500 waitlist sign-ups before launch. Zip codes with the most sign-ups determine which 2–3 zip codes get prioritized for supply-first pro recruitment.
| **Unit economics at small scale** | Lower | Plan 12-18 months of subsidy. Prioritize high-value jobs (HVAC replacements $5K-$15K = $875-$2,625 commission). Membership + insurance are recurring revenue. Target ~200 jobs/month breakeven. |
| **Pro resistance to payment routing** | Lower | Lead with the math: "Angi costs $1,400/job effective. Home Agent costs $52 on a $300 job — and only when you get paid." Exclusive leads, no ghost leads, verified customers, ACH payout within 2–3 business days of job completion. |

---

## 3. Research Findings

### 3.1 Rideshare Marketplace Launch Strategy
- Uber/Lyft both went **supply-first**
- Uber paid drivers to be online, subsidized ride costs
- Lyft used Craigslist ads + guaranteed minimum hourly income
- Both constrained by geography (one city at a time)
- **Takeaway:** Recruit pros first in Dallas with incentives, then drive homeowner demand

### 3.2 Pro Pricing Pain Points (Existing Platforms)
- **Angi/HomeAdvisor:** Annual fee (~$288–300) + $15–85 per lead. Leads shared with 3–8 pros. Effective acquisition cost ~$1,400/job. Widespread complaints about ghost leads, wrong numbers, billing issues. 30–35% early cancellation penalties.
- **Thumbtack:** $1.67 per credit per bid. Similar shared-lead problems.
- **Core industry problem:** All charge for access to customers, often selling same lead multiple times. Forces pros to raise prices, homeowners overpay.
- **Opportunity:** Commission-on-completion model directly addresses the #1 pain point

### 3.3 Pro Vetting Industry Standards
- **Angi:** Most rigorous — verified licenses, background checks, "Angi Certified" badge
- **Thumbtack:** Background checks optional, vetting falls on homeowners
- **TaskRabbit:** Basic background check only, no license requirements
- **Best practice:** Mandatory license + background at onboarding, then rating system + AI monitoring for ongoing quality

### 3.4 Insurance Marketplace Insights
- Home insurance leads: $60–229 per lead (B2C)
- Membership/subscription models gaining traction (retention rates mid-90s vs. 65–70% for non-members)
- Service membership plans ($99–199/year) generate 256% more revenue than non-members

### 3.5 Warranty & Dispute Resolution (Industry Research)
- **Thumbtack (strongest model):** Two-tier guarantee — Money-Back up to $2,500 (45-day window) + Property Damage up to $100,000 (14-day window). Customer must first attempt direct resolution. Must notify within deadline.
- **Angi:** Customer Solutions team mediates after hearing both sides. Tries to re-establish direct communication first. Platform makes final call. Can remove pro for negative patterns.
- **TaskRabbit:** Up to $1M property damage coverage, but only 34% of refund requests fully approved. Sides with taskers 58% of the time. Weak reputation.
- **Handy:** "Happiness Guarantee" (redo within 72 hours) — in practice routes to chatbot, often closes tickets unresolved. Poor reputation.
- **Industry standard:** 30–60 day workmanship guarantee is the norm. Cinch differentiates with 180 days.
- **Best practice pattern:** Structured timeline (Thumbtack) + human mediation (Angi). Both require customer to try resolving with pro first.

### 3.6 Membership & Subscription Models (Industry Research)
- **Costco model:** Membership fees = 66% of net profit. 93% renewal rate. Two tiers ($65/$130). 100% satisfaction guarantee on membership. Bundle value across gas, pharmacy, optical, travel so cancellation feels irrational.
- **Psychology:** Loss aversion (canceling = losing), bundled value > standalone, sunk cost drives engagement, behavioral inertia via auto-renewal.
- **Home services trend:** 51% of homeowners expect a membership plan (2025 survey). Members generate 256% more revenue than non-members.

### 3.7 Home Financial Services Market Research
- **Home equity lending market:** $179.21B in 2025, projected $220.88B by 2030 (4.27% CAGR). HELOCs hold 69% market share.
- **Home warranty market:** $4.6–11B depending on source. Frontdoor Inc. (AHS, 2-10 HBW, Landmark) = $1.84B revenue FY2024. Growing 6.4–8.4% CAGR.
- **Property tax services market:** $4.07B in 2026, projected $6.84B by 2033 (7.7% CAGR). 74% of homeowners worried about rising taxes, only 22% appeal. Ownwell: 86% success rate, avg $774 savings.
- **Mortgage lead revenue:** LendingTree charges $50–150 per exclusive mortgage lead. Zillow $30–300/lead. LendingTree Home segment $40.4M quarterly (Q2 2025), up 25% YoY.
- **Total home services TAM:** $657.4B (Angi estimate, physical services only). Financial services add ~$350B+.
- **Annual homeowner costs beyond mortgage:** $24,529/year per home (insurance, taxes, maintenance, repairs, utilities).
- **Existing competitors per service:** Trovy (home equity credit card + home management hub, live in 27 states). Haven (mortgage tech). No one platform connects all services.

### 3.8 Full-Lifecycle Platform Vision (Strategic Foundation)

**The fragmentation problem:** Homeowners today manage 12+ separate companies for different home needs, with zero shared data between them:
| Service | Current Owner | What They Don't Know |
|---------|--------------|---------------------|
| Repairs | Angi / Thumbtack | No financial data |
| Home insurance | State Farm / Allstate | No repair history |
| Mortgage | Rocket / LendingTree | No home condition data |
| Home warranty | AHS / Frontdoor | No maintenance history |
| Property tax | Ownwell / manual | No renovation data |
| HELOC | Banks / Zillow | No real condition data |
| Pest control | Terminix / Orkin | Siloed subscription |
| Solar | Sunrun / Tesla | No utility context |
| Security | ADT / Ring | No insurance tie-in |
| Lawn care | TruGreen / local | No property value data |
| Home value | Zillow / Redfin | Algorithmic, not actual |

**Home Agent's full service universe:**

**Physical Services (the home as a building) — TAM ~$657B:**
- HVAC (V1), Plumbing (V2), Electrical (V2), Roofing, General handyman, Painting, Flooring
- Pest control, Landscaping/lawn, Cleaning/maid, Pool maintenance, Appliance repair
- Home security/smart home, Solar/energy, Renovation/remodeling
- Revenue model: Commission on completion (15–20% for core trades), referral fees for recurring services

**Financial Services (the home as an asset) — TAM ~$350B+:**
- Home insurance (V1): Referral $60–229/lead. AI compares policies, detects coverage gaps, cross-references repair data
- Home warranty: Referral fee. Agent knows exactly which systems need coverage based on age/condition
- Mortgage/refinancing: Referral $50–300/lead. AI monitors rates + equity, alerts when refi saves money
- Home equity loan / HELOC: Referral $50–150/lead. "Your renovation added $40K in equity — here's how to access it"
- Property tax appeal: Referral/rev share. AI + repair data = stronger appeal cases ("Your assessed value includes a roof you just replaced — appeal it")
- Home valuation: Data monetization. More accurate than Zestimate because it knows actual condition from repair/renovation history

**Lifecycle Events (major transitions):**
- Buying a home: Inspection, mortgage, insurance, moving. Agent onboards from day one
- Selling a home: Pre-sale repairs, staging, appraisal. Repair history = verified maintenance record that increases sale price
- Major renovation: Triggers HELOC, permits, contractor, insurance update, tax reassessment — agent orchestrates all
- Weather/emergency event: Auto-files insurance claim, books emergency repairs, coordinates remediation

**Recurring/Subscription Services:**
- Home Agent membership ($49–99/year), preventive maintenance plans, energy monitoring

**Cross-domain data flows (the moat):**
- HVAC repair ($3K compressor) → Insurance: update equipment coverage → Home value: +$3K condition score
- Kitchen reno ($45K) → HELOC: "You now have $45K more equity" → Property tax: appeal if assessment lags
- Hail storm → Insurance: auto-file claim → Roofing: book repair from claim payout
- Solar install ($22K) → Insurance: update for panels → Home value: +$15K avg increase

**Key strategic insight:** The AI agent is the connective tissue. No one else connects repair history, insurance coverage, mortgage balance, property value, and tax assessment into a single intelligence layer. This cross-domain data compound is the long-term moat.

---

## 4. Topics Still To Discuss

### ~~4.1 Warranty & Guarantees~~ ✅ RESOLVED — See Section 2.12 & 2.13

### ~~4.2 Competitive Positioning~~ ✅ PARTIALLY RESOLVED — See Section 2.15, 2.16, 2.17, 2.18
- ~~Detailed feature-by-feature comparison vs. Angi, Thumbtack, Porch, TaskRabbit~~ ✅
- ~~The elevator pitch / positioning statement~~ ✅ RESOLVED — See HomeAgent_Pitch_GTM.md, Sections 1 & 2
- ~~Go-to-market strategy for Dallas launch~~ ✅ RESOLVED — See HomeAgent_Pitch_GTM.md, Section 3
  - ~~How to recruit the first 50 HVAC pros~~ ✅
  - ~~How to drive the first 1,000 homeowner sign-ups~~ ✅
  - ~~Marketing channels and budget~~ ✅
- Pricing strategy for homeowners ⏳ PENDING (configurable — working assumption: free core app + membership tiers, see HomeAgent_Pitch_GTM.md Section 4)

### 4.3 Tech Stack & AI Architecture
- LLM selection for the AI agent (diagnosis, DIY suggestions, insurance comparison)
- Backend framework and database
- Real-time matching engine architecture
- Payment processing (Stripe Connect, etc.)
- Push notification infrastructure
- AI model for fraud/price detection
- Data pipeline for progressive home profile
- Hosting and infrastructure (AWS, GCP, etc.)
- Security and compliance (PCI DSS for payments, data privacy)

### ~~4.4 Additional Topics~~ ✅ RESOLVED (7 of 8 topics — Expansion Plan deferred to own session)

> **Design principle applied throughout:** Use proven industry mechanisms, not novel inventions. Every design decision below is based on what Thumbtack, Angi, TaskRabbit, Uber, Airbnb, and ServiceTitan have validated at scale.

#### 4.4.1 Communication Model ✅

**Industry standard (Uber/Lyft/Airbnb model):** In-app chat as the primary channel, with masked phone calls for time-sensitive coordination. All major home services marketplaces use this dual-channel approach.

**How it works in Home Agent:**

**In-app chat (default channel):**
- Available from the moment a pro is matched through 48 hours after job completion.
- Supports text, photos (homeowner can send photos of the problem; pro can send photos of parts needed), and file attachments (invoices, warranty docs).
- All messages are stored and timestamped — this is the evidence trail for any disputes.
- AI can monitor chat for red flags: off-platform payment requests, personal phone number sharing, abusive language.
- Chat automatically reopens if a warranty claim is filed on a completed job.

**Masked phone (for urgent coordination):**
- One-tap call button in-app that routes through a proxy number — neither party sees the other's real number.
- Implementation: Twilio Programmable Voice + number pool (Twilio Proxy beta is closed to new customers; build directly on Programmable Voice and Conversations APIs instead).
- Proxy numbers are recycled after 48 hours post-job-completion.
- Cost: ~$1/month per number + ~$0.02/min per call. At launch scale (30 pros, ~50 active jobs/month), a pool of 20 proxy numbers costs ~$20/month + usage.
- When to use: Pro is en route and can't find the house, homeowner needs to give gate code, schedule change day-of.

**What we block:**
- Neither party can message or call until a booking is confirmed (prevents lead farming).
- AI flags messages containing phone numbers, email addresses, or "pay me directly" language — first offense gets a warning, repeat offenders risk suspension.

**Why this model:**
- Keeps the communication record on-platform (critical for dispute resolution and Repair Guarantee enforcement).
- Masked calling is table stakes — Uber, Lyft, Airbnb, Instacart, and Postmates all use it. Homeowners expect privacy.
- Prevents disintermediation: if pros and homeowners exchange real numbers, they bypass the platform on repeat jobs.

---

#### 4.4.2 Scheduling & Calendar ✅

**Industry standard (ServiceTitan/Jobber/Housecall Pro model):** Platform-managed scheduling with calendar sync, automated reminders, and configurable availability windows.

**How it works in Home Agent:**

**Pro availability setup:**
- During onboarding, pros set their weekly availability windows (e.g., Mon–Fri 8am–5pm, Sat 9am–1pm).
- Pros can block specific dates (vacation, personal) and set same-day cutoff times (e.g., no new bookings after 2pm for same-day).
- Optional Google Calendar / Outlook sync — platform reads busy/free status to prevent double-booking. Two-way sync: jobs booked on Home Agent auto-create calendar events for the pro.

**Booking flow:**
1. After the homeowner selects a pro from the AI shortlist, the app shows the pro's next 5 available time slots.
2. Homeowner picks a slot → pro gets a push notification + in-app alert.
3. Pro has **15 minutes** to confirm or suggest an alternative time. If no response, the slot auto-releases and the next pro on the shortlist is offered.
4. Confirmed booking → both parties get a calendar invite (ICS format) + confirmation push notification.

**Reminders (automated):**
- 24 hours before: push notification + SMS to both homeowner and pro.
- 2 hours before: push notification to homeowner ("Your HVAC tech arrives in ~2 hours").
- Pro marks "en route" → homeowner gets real-time ETA (uses pro's phone GPS, Uber-style).

**Rescheduling & cancellation:**
- Either party can reschedule with >24 hours notice — no penalty.
- <24 hours cancellation by homeowner: no fee for first occurrence, $25 fee after that (credited to pro).
- Pro no-show: pro is flagged, homeowner is immediately re-matched and offered a $25 credit. Two no-shows in 30 days → pro account suspended for review.

**Why this model:**
- The 15-minute confirmation window is proven by Thumbtack and TaskRabbit — long enough for pros to check their schedule, short enough that homeowners don't wait.
- Automated reminders reduce no-show rates by 30–50% (industry data from ServiceTitan and Jobber).
- Calendar sync is the #1 feature request from home services pros — most already use Google Calendar.

---

#### 4.4.3 Reviews & Reputation ✅

**Industry standard (Angi verified-review model + Uber two-way rating):** Transaction-verified reviews, two-way ratings, pro response capability, and automated fraud detection.

**How it works in Home Agent:**

**Two-way ratings (after every completed job):**
- Homeowner rates pro: 1–5 stars + written review + optional photo of completed work.
- Pro rates homeowner: 1–5 stars + private notes (visible only to platform — helps with future matching, e.g., "difficult access," "dog in yard").
- Both ratings are prompted 2 hours after job completion via push notification. Reminder at 24 hours. Review window closes at 14 days.

**Review verification:**
- Only verified reviews: you can only review a pro you actually booked and paid through the platform. No anonymous reviews. This is how Angi maintains credibility with 12M+ verified reviews.
- One review per transaction — prevents review-bombing.
- Photos are encouraged but optional (before/after shots add credibility).

**Public visibility:**
- Pro reviews are public on their profile: star average, review count, and individual reviews with homeowner first name + last initial.
- Homeowner reviews are platform-internal only (pros can see star average but not individual reviews — prevents retaliation).
- Pro can respond publicly to any review within 7 days. Response appears below the review.

**Fake review detection:**
- Automated flags: reviews submitted within 60 seconds of prompt (too fast to be genuine), reviews from accounts with no payment history, sudden clusters of 5-star reviews.
- Manual review queue: flagged reviews go to a human moderator before publishing.
- Pro solicitation of reviews outside the platform (e.g., "leave me a 5-star review and I'll give you $20 off") is a Terms of Service violation — detected via AI chat monitoring.

**Reputation tiers (earned over time):**
- **New** (0–4 jobs): no badge, shown as "New on Home Agent."
- **Verified** (5–19 jobs, 4.0+ avg): blue checkmark badge.
- **Top Pro** (30+ jobs, 4.5+ avg, <5% complaint rate, 4+ months on platform): gold badge, priority in AI matching, featured in search results.
- Tier demotion: if average drops below 3.5 for 3 consecutive months, pro is placed on probation and removed from AI shortlists until average recovers.

**Why this model:**
- Transaction-verified reviews are the gold standard — Angi built its entire brand on this. Prevents the Yelp problem of unverified drive-by reviews.
- Two-way ratings create accountability on both sides — Uber proved this at scale.
- Reputation tiers give pros a reason to maintain quality and stay on-platform (Top Pro status is a competitive advantage they can't get off-platform).

---

#### 4.4.4 Emergency Services Tier ✅

**Industry standard (One Hour Heating & Air / Service Experts model):** Separate emergency queue with faster SLA, premium pricing, and opt-in availability for pros.

**How it works in Home Agent:**

**What qualifies as "emergency":**
- AC completely out in summer (Dallas: life-safety issue when temps exceed 100°F).
- Heating completely out in winter (less common in Dallas but still urgent).
- Gas smell or carbon monoxide detector triggered (immediate safety — platform directs to 911 first, then offers follow-up service).
- Active water leak from HVAC system.
- Homeowner self-selects "Emergency" when submitting a request, but AI validates based on symptoms described. "My AC is making a weird noise" = standard. "My AC stopped working and it's 104°F outside" = emergency.

**Emergency matching flow:**
1. Homeowner taps "Emergency" → AI validates → request enters the emergency queue.
2. System simultaneously pings all emergency-opted-in pros within the service area (not a shortlist of 2–3 — speed matters more than choice in emergencies).
3. First pro to accept gets the job — but only pros with ≥3.5 star rating are eligible for emergency matching (no sending emergencies to low-rated pros). Target: pro acceptance within **10 minutes**, arrival within **2–4 hours**.
4. If no pro accepts within 15 minutes → homeowner gets a notification with estimated wait time and the option to switch to a standard (next-day) request.

**Pro opt-in for emergencies:**
- Pros choose during onboarding whether to accept emergency jobs. Not all will — and that's fine.
- Emergency-opted pros set their emergency availability separately from regular hours (e.g., "I accept emergencies 7 days/week, 7am–10pm").
- Pros who consistently accept emergencies get a "Rapid Response" badge on their profile.

**Pricing:**
- Emergency jobs carry a **$49 emergency dispatch fee** (paid by homeowner, 100% goes to the pro — platform takes no cut on the dispatch fee). This compensates the pro for dropping everything.
- Standard commission rates still apply to the repair itself.
- No surge pricing — the dispatch fee is flat. Surge pricing is toxic in emergencies (Uber learned this the hard way during crises).
- Pricing is disclosed upfront before the homeowner confirms: "Emergency dispatch fee: $49 + estimated repair: $150–$300."

**Safety protocols:**
- Gas/CO emergencies: app displays "CALL 911 FIRST" banner before allowing a service request. Platform logs that the warning was shown (timestamp, user ID, device — stored as legal evidence). ToS includes safe harbor: "Home Agent provides emergency guidance as a convenience. In any gas leak or carbon monoxide situation, call 911 immediately. Home Agent is not a substitute for emergency services." Attorney must review this language before launch.
- Heat emergencies: if Dallas is under an excessive heat warning (NWS data feed), app auto-surfaces emergency AC repair as the top option on the home screen.

**Why this model:**
- The $49 flat dispatch fee (not surge) is the model used by One Hour Heating & Air and Service Experts — pros are compensated for urgency without price-gouging homeowners in distress.
- "First to accept" matching is necessary for emergencies — the normal shortlist-and-choose flow is too slow.
- Emergency opt-in prevents pros from getting unwanted after-hours pings and burning out.

---

#### 4.4.5 Legal & Compliance ✅

**Texas-specific requirements for Home Agent's HVAC + insurance launch:**

**HVAC contractor licensing (TDLR — Texas Department of Licensing and Regulation):**
- All HVAC pros on the platform must hold a valid TDLR Air Conditioning and Refrigeration (ACR) license.
- **Class A**: Unrestricted — can work on HVAC systems of any size. Required for most residential and all commercial work.
- **Class B**: Limited to cooling systems under 25 tons and heating under 1.5M BTU/h. Sufficient for most residential jobs.
- Both classes require: 4 years supervised experience (or 1 year with technician cert + 3 years), passing the TDLR exam ($60 fee), $300,000 aggregate liability insurance, and 8 hours continuing education per 2-year renewal cycle.
- **Platform verification at onboarding**: Pro uploads license number → platform verifies against TDLR public database (API or scrape). License expiration date tracked; pro receives automated 60-day and 30-day renewal reminders. Expired license = automatic removal from matching until renewed.
- **Technicians vs. contractors**: Texas also registers HVAC technicians (who work under a licensed contractor). Home Agent only accepts licensed contractors, not technicians — the contractor holds the liability.

**Insurance requirements for pros:**
- TDLR requires $300,000 aggregate general liability insurance for ACR contractors.
- Home Agent additionally requires proof of: workers' compensation insurance (if the pro has employees), and auto insurance (for service vehicles).
- Insurance certificates (COIs) uploaded during onboarding, verified annually. Expired COI = removal from matching.

**Home Agent's own legal structure:**
- Home Agent operates as a **technology marketplace**, not a contractor. Pros are independent contractors, not employees. The platform connects homeowners with licensed pros but does not itself perform HVAC work.
- **Independent contractor classification risk**: The current design (15-min confirm windows, cancellation penalties, commission structure) could be cited as evidence of employer-level control under Texas's worker classification tests. Attorney must review the onboarding agreement, scheduling rules, and platform policies to ensure the IC relationship is defensible. Key mitigations: pros set their own hours, use their own tools, can reject jobs without penalty, and can work on competing platforms.
- Terms of Service must clearly state: "Home Agent is a marketplace platform. All services are performed by independent, licensed contractors. Home Agent is not a party to the service agreement between you and the pro."
- This distinction is critical for liability: if a pro causes damage, the pro's insurance covers it, not Home Agent's. The Repair Guarantee is a separate platform commitment backed by Home Agent's own reserves/insurance.

**Insurance marketplace compliance (for the insurance comparison feature):**
- Texas requires anyone selling, soliciting, or negotiating insurance to hold a Texas Department of Insurance (TDI) license.
- Home Agent's insurance comparison feature is structured as a **referral/lead-gen model**, not as brokerage. The platform shows side-by-side quotes from partnered agencies but does not bind policies or collect premiums. This avoids the TDI licensing requirement.
- If the model evolves to allow in-app policy purchase, Home Agent would need either a TDI agency license or a partnership with a licensed managing general agent (MGA).

**Data privacy (TDPSA — Texas Data Privacy and Security Act):**
- Effective July 1, 2024. Unlike CCPA, Texas has **no revenue or consumer-count threshold** — applies to all businesses processing personal data of Texas residents unless they qualify as an SBA-defined small business.
- Required capabilities:
  - Consumer rights: access, correction, deletion, portability, and opt-out of data sales/targeted advertising/profiling.
  - Privacy policy must disclose: categories of data collected, purpose, third parties data is shared with, and how to exercise rights.
  - 30-day cure period for violations before the AG can bring enforcement ($7,500 per violation).
  - **Global Privacy Control (GPC)**: as of January 1, 2025, must honor browser-level opt-out signals automatically.
- **AI-specific (TRAIGA)**: Effective January 1, 2026, Texas Responsible AI Governance Act imposes obligations on entities deploying AI. Home Agent's AI matching and diagnosis features likely fall under this. Consult with attorney on disclosure requirements.
- **COPPA**: If any user could be under 13 (unlikely for home services but possible), additional parental consent requirements apply. Simplest mitigation: Terms of Service require users to be 18+.

**Payment compliance (PCI DSS):**
- Home Agent does not store credit card numbers — all payment processing goes through Stripe Connect, which is PCI Level 1 certified.
- Platform only stores Stripe customer IDs and payment method tokens (not card numbers).
- This is the standard approach for marketplaces — Stripe handles PCI compliance, Home Agent handles business logic.

**Pre-launch legal checklist:**
1. ☐ Engage a Texas-licensed attorney for Terms of Service, Privacy Policy, and contractor agreement review.
2. ☐ Register as a business entity in Texas (LLC recommended).
3. ☐ Obtain general liability insurance for the platform itself (separate from pro insurance).
4. ☐ Confirm insurance comparison feature structure with TDI to ensure no licensing required.
5. ☐ Build TDLR license verification into pro onboarding flow.
6. ☐ Implement TDPSA-compliant privacy controls (consent management, data deletion, GPC support).
7. ☐ Review TRAIGA requirements with attorney for AI features.

---

#### 4.4.6 Analytics & Reporting ✅

**Industry standard (ServiceTitan KPI model):** Focus on 10–12 core metrics across four categories: growth, quality, economics, and operations. Display on a real-time dashboard visible to the founding team.

**Metrics that matter for Home Agent:**

**Growth metrics (are we growing?):**
- **Pro sign-ups / active pros**: Total registered vs. pros who completed ≥1 job in last 30 days. Target: 30 active at Month 6.
- **Homeowner sign-ups / active homeowners**: Total registered vs. homeowners who submitted ≥1 request in last 30 days. Target: 500 registered, 15–25% active.
- **Job volume**: Requests submitted, jobs matched, jobs completed. The funnel conversion between these three is the health signal.
- **Geographic coverage**: % of target zip codes with ≥3 available pros (minimum for the shortlist model to work).
- **Time to first job**: Days from pro sign-up to first completed job. Leading indicator of supply-side activation health. Target: <14 days.

**Quality metrics (are we good?):**
- **Average pro rating**: Target ≥4.3 stars. Below 4.0 = quality crisis.
- **Job completion rate**: % of matched jobs that reach "completed and confirmed" status. Target ≥90%. Drops signal pro no-shows or homeowner cancellations.
- **Repair Guarantee claim rate**: % of completed jobs that trigger a guarantee claim. Target <5%. Rising rate = quality problem.
- **Response time**: Median time from homeowner request to pro confirmation. Target <2 hours (standard), <15 minutes (emergency).

**Economic metrics (are we sustainable?):**
- **Gross Merchandise Value (GMV)**: Total dollar value of jobs processed through the platform.
- **Take rate**: Actual commission collected ÷ GMV. Should track close to the tiered schedule (18%/15%/12%/8–10%).
- **Customer Acquisition Cost (CAC)**: Marketing spend ÷ new paying customers (homeowners who completed ≥1 job). Separate from cost-per-sign-up.
- **Lifetime Value (LTV)**: Average revenue per homeowner over their platform lifetime. At Month 6 this is too early to measure reliably — use "average jobs per homeowner in first 6 months" as a proxy.
- **Monthly burn rate**: Total operating costs (marketing + tech + support + overhead). Critical for runway tracking.

**Operational metrics (is the machine running?):**
- **Pro utilization**: Jobs completed per active pro per month. Low utilization = too many pros or not enough demand.
- **Disintermediation rate**: Estimated % of repeat customers who stop booking through the platform (proxy: homeowner books pro once, never books same category again but pro stays active). Target <15%.
- **Support ticket volume**: Tickets per 100 completed jobs. Rising rate = UX or quality problem.
- **App crash rate / uptime**: Standard technical health metrics.

**Dashboard implementation:**
- Phase 1 (launch): Google Sheets dashboard updated daily by founder. Costs $0. Ugly but functional.
- Phase 2 (post-PMF): Migrate to a real-time dashboard (Metabase, Grafana, or Retool connected to the production database). Built when engineering capacity exists.
- Daily standup metric: one-line summary — "Yesterday: X requests, Y completions, Z revenue, $W burn."

---

#### 4.4.7 Customer Support & Dispute Resolution ✅

**Industry standard (Airbnb Resolution Center model):** Tiered support with self-service first, human escalation second, and structured mediation for disputes. Platform data (chat logs, payment records, photos) drives resolution — not he-said-she-said.

**Support tiers:**

**Tier 0 — Self-service (handles ~60% of issues):**
- In-app FAQ and help center covering common questions: "How do I reschedule?", "Where's my receipt?", "How do I leave a review?"
- Automated status updates: job confirmed, pro en route, job completed, payment processed.
- Cancellation and rescheduling handled entirely in-app with no human involved.

**Tier 1 — AI-assisted support (handles ~25% of issues):**
- In-app chat with AI support agent for issues that need context: "My pro is 30 minutes late," "The price changed from the estimate," "I need to update my address."
- AI agent has access to the job record, chat history, and payment status — can resolve most issues by looking up the data.
- If AI can't resolve in 3 exchanges, auto-escalates to Tier 2.

**Tier 2 — Human support (handles ~15% of issues):**
- At launch: founder handles support directly (this is intentional — founders learn the most from support tickets).
- Post-launch: hire first support agent when volume exceeds ~20 tickets/week.
- Human support handles: Repair Guarantee claims, payment disputes, pro behavior complaints, account issues.
- Response time target: <4 hours during business hours, <24 hours evenings/weekends.

**Dispute resolution process (when homeowner and pro disagree):**

**Step 1 — Direct resolution (24-hour window):**
- Platform prompts both parties to resolve directly via in-app chat.
- Most disputes are about price adjustments or scope disagreements — many resolve with a conversation.

**Step 2 — Platform mediation (if Step 1 fails):**
- Either party can escalate to "Request Mediation."
- A support agent reviews the full evidence trail: original job request, AI estimate, pro's confirmed quote, chat messages, before/after photos, and payment records.
- Resolution options: full refund, partial refund, redo by original pro, redo by new pro (covered by Repair Guarantee), or no action if claim is unfounded.
- Target: resolution within 48 hours of escalation.

**Step 3 — Final decision (rare):**
- If either party rejects the mediation outcome, the platform makes a binding decision based on the evidence.
- Home Agent offers an informal dispute resolution process for claims under $500. The platform's decision is presented as a recommended resolution, not a binding arbitration ruling — this avoids regulatory issues with mandatory arbitration in Texas consumer contracts. Either party retains the right to pursue standard legal channels. Attorney must draft this language to comply with Texas consumer protection law.

**Two distinct dispute windows (analogous to electronics return period vs. warranty period):**
- **Completion dispute — 48-hour window:** Job was left incomplete or unsatisfactory at time of delivery. This is the "return period." Pro has not yet been paid (payout is held). Platform mediates immediately.
- **Warranty claim — within pro's stated warranty window (e.g., 30–180 days):** Work was completed and accepted, but failed later. This is the "warranty period." Pro has already been paid. Platform enforces via the Home Agent Repair Guarantee (Section 2.16) — original pro must fix or platform sends a replacement, cost charged to original pro's future earnings.

**Payment holds during completion disputes (48-hour window only):**
- When a dispute is filed within 48 hours of job completion and the homeowner provides a minimum description + at least one piece of evidence (photo, chat reference, or written detail), the pro's payout is held (Stripe Connect manual payout mode). Bare "I'm not satisfied" without supporting detail does not trigger an automatic hold — this prevents bad-faith freezing of pro payments.
- Funds are released to the appropriate party once the dispute is resolved.
- Pro is notified immediately that a hold has been placed and given the reason.

**Escalation triggers (auto-flag for human review):**
- Any mention of physical safety concerns.
- Property damage claims.
- Jobs where the final price exceeds the estimate by >25%.
- Pros with 3+ disputes in 30 days.
- Homeowners with 3+ disputes in 30 days (potential bad-faith pattern).

**Why this model:**
- The Airbnb Resolution Center is the most proven marketplace dispute system — it processes millions of disputes annually with a structured evidence-based approach.
- Data-driven resolution (platform records, not verbal claims) is essential — this is why keeping all communication on-platform matters.
- Payment holds protect homeowners without unfairly penalizing pros — funds are held, not forfeited, until evidence is reviewed.

---

#### 4.4.8 Expansion Plan ⏳ DEFERRED
- Deferred to its own session — requires market-specific research for city selection and category sequencing.
- Will cover: decision criteria for next cities, category expansion playbook (plumbing → electrical → general), trigger metrics for expansion readiness, and operational scaling requirements.

---

## 5. Summary of Core User Flows

### Flow 1: Home Repair (HVAC Example)
```
Homeowner opens app
  → Describes problem in chat ("My AC is blowing warm air")
  → AI asks follow-up questions (thermostat settings, filter condition, etc.)
  → AI suggests 2-3 DIY fixes with instructions/videos
  → Homeowner tries DIY fixes
  → If problem persists → taps "Book a Pro"
  → AI shows estimated price range ($150–$300)
  → Homeowner confirms → adds payment method
  → System auto-matches best available HVAC pro
  → Pro confirms availability and time slot
  → Visit fee ($50–75) disclosed upfront → homeowner enters card → platform places payment hold (authorization)
  → Pro arrives → diagnoses → confirms/adjusts price
    → If price increase >10%: pro submits reason → AI validates → homeowner approves or gets 2nd opinion
  → Homeowner decision:
      → Hires same pro: visit fee waived → rolled into total job cost
      → Wants 2nd opinion: first visit fee captured from hold → new pro matched → new hold placed
  → Pro completes repair → uploads before/after photos
  → Pro marks job complete in Home Agent Pro app → homeowner provides digital signature
  → Platform captures (charges) authorized amount from homeowner's card
  → 48-hour dispute window begins; pro payout held during this period
  → If no dispute filed → platform initiates ACH payout via Stripe Connect
  → Platform deducts tiered commission (18% / 10% / 5% by job size) → funds deposit in pro's bank within 2–3 business days
  → Both parties rate each other
  → Home profile updated with HVAC system details
```

### Flow 2: Insurance Quote
```
Homeowner opens app
  → Selects "Insurance" → "Get Home Insurance Quotes"
  → AI collects property details (or pulls from progressive profile)
  → Platform anonymizes data → sends to 3 insurance agencies
  → Agencies submit quotes through the platform
  → AI presents quotes side-by-side with plain-English comparison
  → AI highlights differences, flags coverage gaps
  → Homeowner selects preferred quote
  → Platform reveals homeowner contact info to winning agency ONLY
  → Agency contacts homeowner to finalize and bind policy
  → Platform earns referral fee
  → Home profile updated with insurance details
```

### Flow 3: Pro Onboarding
```
Pro downloads Home Agent Pro app
  → Creates account (name, business name, service area, categories)
  → Uploads TDLR license number → platform auto-verifies against state database
  → Submits to background check (Checkr / Sterling)
  → Uploads proof of insurance (COI — general liability + workers' comp)
  → Sets weekly availability windows + same-day cutoff time
  → Optional: syncs Google Calendar / Outlook
  → Opts in/out of emergency jobs → sets emergency availability hours if opted in
  → Adds bank account for direct deposit (Stripe Connect)
  → Account status → "Pending Review"
  → Platform confirms all docs valid (license active, background clear, COI current)
  → Account activated → pro appears in AI matching pool
```

---

*This document will be updated as brainstorming continues. Next session: Tech Stack & AI Architecture, and finalize Membership Tiers.*

*See also: [HomeAgent_Pitch_GTM.md](HomeAgent_Pitch_GTM.md) — Elevator pitches (investor/pro/homeowner), positioning statement, and full Dallas GTM strategy with budget scenarios.*
