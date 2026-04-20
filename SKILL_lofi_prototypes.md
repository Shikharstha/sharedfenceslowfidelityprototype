---
name: shared-fences-lofi-prototypes
description: >
  Low-fidelity prototype skill for Shared Fences Co. — trust-first homeowner experience.
  Use this skill whenever building lo-fi prototype screens, mockups, wireframes, or HTML/React
  artifacts for the Shared Fences platform. Grounded in the reframed problem statement from
  customer discovery: "Homeowners need a way to form confidence in home service providers
  so that the job gets done correctly." Triggers on: lo-fi prototype, wireframe, mockup,
  provider profile, trust screen, contractor card, neighbor voucher, HOA anchor, job confirmation,
  or any Shared Fences UI design task.
---

# Shared Fences Co. — Lo-Fi Prototype Skill

## North Star Before You Build Anything

> **"Homeowners need a way to form confidence in home service providers so that the job gets done correctly."**
> — Reframed HMW, Customer Discovery Report 

The original concept was group-buying discounts. Customer discovery invalidated that as the primary lever.
**Price is not the problem. Confidence is the problem.**

Homeowners are buying confidence, not services. Providers are selling predictability, not labor.
Every prototype screen must answer: **"Does this screen increase a homeowner's confidence that the job will get done correctly?"**

If it doesn't, it's out of scope for this prototype sprint.

---

## Core Product Assumptions (Design Constraints for Every Screen)

These four assumptions must be treated as hard constraints — not hypotheses to debate — in every lo-fi prototype built from this skill. Each assumption is grounded in customer discovery evidence. They override aesthetic or feature preferences if there is a conflict.

---

### Assumption 1 — Homeowners Want Less Choice, More Informed Choice

**The assumption:** Presenting fewer options — but with richer context per option — produces higher confidence and faster decisions than presenting many options.

**Discovery evidence:**
- Homeowners currently research across Google, Nextdoor, Facebook, and direct calls before deciding. The process is exhausting and still leaves doubt. More options doesn't help — better signal per option does.
- Kenzie weighs neighbor input at "like 40%" — not because neighbors are untrustworthy, but because she can't verify if their standards match hers. More options without quality context makes this worse.
- 87% of homeowners will not hire a business rated below four stars — the shortlist is already happening mentally. The product should do it explicitly (Wolf, 2026).

**UI rules this assumption enforces:**
- Hard cap: never show more than 3 providers on any list screen
- Each provider card must include the "why this one" context — not just a name and rating
- No "See all results" as a primary action. If it exists, it's visually deprioritized.
- Sorting is done by the platform on the homeowner's behalf — the homeowner does not manually filter or sort
- Every screen that shows a choice must answer: "What would help a homeowner feel informed enough to decide right now?"

---

### Assumption 2 — Faces and Names Are Non-Negotiable Trust Signals

**The assumption:** Showing the real face and full name of the person doing the work — especially the business owner — is the single highest-leverage trust conversion element in the UI.

**Discovery evidence:**
- Nearly every homeowner in the study found providers through personal referrals. What a referral delivers is a known face and a named person accountable for the outcome. The platform must replicate this.
- Kourtney on neighbor referrals: "They care about you because you're in their neighborhood." The care is communicated through a person, not a brand.
- Patel trusted a contractor after seeing output photos AND meeting the person: "I felt really good with that guy, and then from there we started." Visual identity preceded the transaction.
- Shankwar: "I feel more trust when I have one-on-one or someone already experienced that guy." The person is the product.

**UI rules this assumption enforces:**
- Provider photo must be a real face (owner or lead technician) — logos, truck photos, and house icons are prohibited as the primary provider image
- Owner name (first + last) must appear on every provider card and profile — business name alone is insufficient
- On the Provider Trust Profile (Screen 3), the Owner's Story section (first-person, signed with name) is required, not optional
- For the Job Confirmation screen (Screen 5), the provider's face must appear again — repetition of the face is intentional and deliberate
- Any screen showing "who is coming to your house" must show a face, a name, and a direct accountability statement

---

### Assumption 3 — Homeowners Want the Best Price, But Negotiated on Their Behalf (Not by Them)

**The assumption:** Homeowners are price-sensitive but do not want to negotiate — they want to trust that the platform has already done the negotiation and surfaced a fair, competitive price across 3 options.

**Discovery evidence:**
- Janapala paid $730/year for lawn treatment; a colleague revealed he was paying $500 for the same service. The price dissatisfaction came from learning he was overcharged — not from the price itself. "I overpaid for the first year. I failed to make a good negotiation on the deal."
- Ashley switched pest control services when she found a bundled promotion: "I changed services to bundle them because it was cheaper after finding out about their promotion." The deal reduced friction — she didn't seek it out, it surfaced to her.
- Provider Jared confirmed pricing dynamic: providers gamble on negotiation. Janapala: "They come with different prices so customers would come down. Some customers negotiate, some don't." This is the structural problem to solve.
- Over 70% of homeowners say they'd pay more for a provider with a better reputation — price is not the primary lever, but transparency of price relative to neighborhood norms is.

**UI rules this assumption enforces:**
- Price is never shown on Screens 1 or 2. It appears only on Screen 3 (Trust Profile) after trust has been established
- Price must be displayed with a neighborhood context anchor: "Typical range in your area: $X–$Y. This provider: $Z."
- The 3 options on Screen 2 are ranked by platform-curated trust score, not by price. Price is a secondary label on each card.
- No price negotiation UI — no back-and-forth, no counter-offer, no bidding visible to the homeowner. The platform surfaces a final price per provider.
- Price transparency on Screen 5 (Confirmation) is absolute: "This is the final price. No add-ons without your approval."

---

### Assumption 4 — The Core User Flow Is: Problem → 3 Options → Request via Email

**The assumption:** The MVP interaction loop is deliberately simple and low-friction. Homeowners state their problem, receive 3 curated options, and initiate contact via a platform-managed email request — not a booking system, not a real-time chat, not a marketplace bid.

**Why email (not instant booking) for lo-fi v1:**
- Matches how homeowners currently behave — they call or message first, then commit. Email preserves that pattern while keeping the experience in-platform.
- Reduces provider-side build complexity for the prototype — no availability calendar, no real-time slot management needed.
- Email creates a paper trail: scope, price, homeowner info are captured and sent to the provider. This is the start of the "clear expectations" chain from Theme 3 of customer discovery.
- Providers in discovery (Barry, Christy) run operations via phone + Google tools. Email meets them where they are.

**The exact flow:**
```
Step 1 — PROMPT (Screen 1)
  Homeowner selects service type (lawn / pest / gutters / treatment)
  → Platform uses neighborhood data to pre-populate context

Step 2 — 3 OPTIONS (Screen 2 + Screen 3)
  Platform surfaces Top 3 curated providers
  Homeowner can tap into any Provider Trust Profile to go deeper
  → No commitment yet — browse freely

Step 3 — REQUEST VIA EMAIL (Screen 5 trigger)
  Homeowner taps "Request [Provider Name]"
  Platform pre-fills an email with: homeowner name, address, service type, scope, preferred date range, and price from Screen 3
  Homeowner reviews the pre-filled request and taps "Send Request"
  → Email goes to provider via platform (homeowner's personal email is not exposed)
  → Homeowner sees: "Request sent to Marcus Bell. He typically responds in 2 hrs."

Step 4 — CONFIRMATION (Screen 5, post-provider-accept)
  Provider accepts → homeowner gets notification → confirms booking on Screen 5
  → Job is now scheduled
```

**UI rules this assumption enforces:**
- The primary CTA on Screen 2 and Screen 3 is "Request [Provider Name]" — NOT "Book Now" or "Buy"
- The request flow pre-fills as much as possible — homeowner should type nothing except optional notes
- Email content is visible to the homeowner before sending (no black-box sends)
- After send, a clear status screen shows: sent → provider reviewing → confirmed. No ambiguity.
- The flow must complete in ≤ 4 taps from Screen 1 to "Request Sent" state

---

## The Three Product Pillars (Post-Discovery Pivot)

These three pillars replaced the original group-discount-first framing. All lo-fi screens map to one of these:

### Pillar 1 — Build Trust: Show Who Is Showing Up
**Customer evidence:** "The hardest part is being able to find someone who's qualified, who's actually going to do the work, that you can trust." — Kourtney. 70%+ of homeowners worry about unreliable contractors. 41% have been deceived at least once (Leaf Home & Morning Consult, 2025).

**What this means for UI:**
- Contractor photo is non-negotiable. Not a logo. A real face.
- Owner's profile photo (not just crew photo) — homeowners trust the person accountable, not an anonymous crew
- Business name + years operating
- License/insurance verification badges (visual checkmarks, not buried text)
- "Who they work for" clarity — is this a solo operator or a company? How many crew?

### Pillar 2 — Reduce Cognitive Burden: Top 3 Options, Curated
**Customer evidence:** Homeowners currently research across Google reviews, Nextdoor, Facebook groups, and direct phone calls. "92% of homeowners seek out and consider online reviews before hiring" (ClickSluice, 2022). But cross-referencing is exhausting — it's a fragmented, multi-step process.

**What this means for UI:**
- Aggregate data from Google reviews, provider website, Facebook, Nextdoor into a single score
- Surface top 3 options only — not a long list. Decision fatigue is the enemy.
- Show the "why" for each option: what makes them the right fit for this job and this neighborhood
- Show neighbor usage: "3 neighbors on your street use this provider"

### Pillar 3 — One Fingertip Access: HERO Homeowner Experience
**Customer evidence:** "A service feels worth it when it gives time back in my week." — Kenzie. Evan delayed hiring because "the concept that I could do it myself, it would be cheaper, and then I just ended up not doing it."

**What this means for UI:**
- From home screen to booked provider in ≤ 3 taps
- No forms longer than 3 fields at any step
- Clear job summary before confirmation — scope, date, price, provider face
- One-tap re-book for repeat services (recurring is the moat)

---

## Lo-Fi Prototype Screens — Master Spec

There are **6 core screens** in the lo-fi prototype set. Build them in this order (dependency chain):

```
Screen 1: Home / Service Entry
     ↓
Screen 2: Curated Provider Shortlist (Top 3)
     ↓
Screen 3: Provider Trust Profile (deep dive)
     ↓
Screen 4: Neighbor Voucher Card (social proof layer)
     ↓
Screen 5: Job Confirmation & Booking
     ↓
Screen 6: Job Done Confirmation + Review Prompt
```

---

### Screen 1 — Home / Service Entry
**Purpose:** Get the homeowner to state their need without overwhelming them.

**Must show:**
- Greeting with first name (personalization signal)
- 4 service tiles (lawn mowing, pest control, gutter cleaning, lawn treatment) — icon + label only
- "Your neighborhood" indicator (street or HOA name)
- Active service badge if they have recurring service already ("Pest control — next visit June 3")
- NO price anywhere on this screen

**Must NOT show:**
- A search bar (creates decision paralysis)
- More than 4 service options
- Any pricing or "deals"
- Provider names or photos (too early — earns no trust yet)

**Lo-fi fidelity notes:**
- Gray boxes for icons, black text labels
- Mobile-first: 375px wide
- Spacing should feel generous — this is a calm, confident app, not a marketplace

---

### Screen 2 — Curated Provider Shortlist (Top 3)
**Purpose:** Reduce cognitive burden by showing 3 pre-vetted options with aggregated trust signals.

**Must show (per card):**
- Provider photo (face, not logo) — 48x48px circle avatar in lo-fi
- Business name + service type
- Aggregate star rating (labeled: "Based on Google, Nextdoor, Facebook")
- Neighbor usage signal: "Used by 4 neighbors on your street" (even if placeholder)
- One trust badge (Verified License | Neighborhood Partner | Insured)
- Response time: "Typically responds in 2 hrs"
- A single short social proof quote pulled from reviews (1 sentence max)

**Must NOT show:**
- More than 3 providers
- Hourly rate or price on this screen (price comes after trust is established)
- "Best price" or "lowest cost" labeling anywhere

**Card ranking logic to encode in spec (for developer handoff):**
```
Provider rank score =
  (Neighbor usage count × 0.40)
  + (Aggregate review score × 0.30)
  + (Response time score × 0.15)
  + (Verification completeness × 0.15)
```
Providers with Neighborhood Partner Badge are surfaced first regardless of score.

**Lo-fi fidelity notes:**
- 3 stacked cards, vertically scrollable
- Each card: ~120px tall
- Primary CTA per card: "View Profile →"
- Secondary CTA at bottom: "See more options" (deprioritized, smaller)

---

### Screen 3 — Provider Trust Profile
**Purpose:** Give the homeowner everything they need to feel confident without leaving the app.

**Must show (in order):**
1. **Hero section:** Large provider photo (owner face), business name, tagline, years in business
2. **Verification strip:** License ✓ | Insurance ✓ | Background Check ✓ | ID Verified ✓
3. **Neighborhood signal:** Map thumbnail showing jobs completed on nearby streets (dots, no addresses)
4. **Review summary:** Aggregate score + source breakdown (Google: 4.8 / Nextdoor: 4.9 / Facebook: 4.7)
5. **Top 3 recent reviews** (with reviewer first name + neighborhood only — no full name)
6. **Job scope section:** What's included in this service, what's NOT included (manages expectations)
7. **Pricing:** Shown HERE, not earlier — after trust is established
8. **Provider response to a review** (shows accountability — critical trust signal)
9. **CTA:** "Book [Provider Name]" — uses their first name on the button

**Must NOT show:**
- Full reviewer names or addresses
- Provider personal phone number or email (all comms stay in-platform)
- Any "compare" framing that makes this feel like a commodity marketplace

**Special element — Owner's Story card (50 words max):**
```
"I started [Company] in 2019 after 10 years doing pest control for [Company].
I personally inspect every job. You'll always know who is at your door."
— [Owner Name], Owner
```
This is the highest trust-conversion element on the screen. It humanizes the business.

**Lo-fi fidelity notes:**
- Full-scroll single column
- Verification strip: 4 icons with checkmarks in a horizontal row
- Map: gray rectangle with dots (placeholder, 200px tall)
- Review cards: avatar circle + text, 3 stacked
- Pricing box: slightly inset, amber/warm background to draw eye

---

### Screen 4 — Neighbor Voucher Card
**Purpose:** Convert neighbor endorsements into a structured, verifiable trust signal.

**What this is:** When a neighbor has used a provider and had a positive experience, they can issue a "Voucher" — a structured, opt-in endorsement that shows on the provider's profile and on the homeowner's discovery feed.

**Card must show:**
- Voucher issuer: First name + street ("Sarah on Maple St.")
- Photo: Small avatar (optional, defaults to house icon)
- Service used + date: "Lawn mowing — Spring 2025"
- One-sentence endorsement (free text, capped at 100 chars)
- Star rating (1–5)
- HOA Verified badge if issuer is in same HOA

**What makes this different from a Google review:**
- It's neighborhood-native — the person is geographically close and materially affected by the same provider quality
- It's tied to an address (verified but anonymized to street level)
- It creates a social obligation dynamic: "My neighbor vouched for this person" — much stronger than an anonymous internet review

**When it appears:**
- Inline on Provider Trust Profile (Screen 3) — most prominent position
- On the Provider Shortlist (Screen 2) — "4 neighbors vouched" count
- Sent as a push notification: "Sarah on Maple St. just vouched for [Provider]. You have an active pest control need."

**Lo-fi fidelity notes:**
- Card style: warm cream background, left border amber accent (3px)
- House icon default: simple outline, gray
- HOA badge: small shield icon, green

---

### Screen 5 — Job Confirmation & Booking
**Purpose:** Give the homeowner full clarity on what is happening before they commit.

This screen directly addresses the #1 post-discovery theme: **Clear expectations and follow-through.**
> "Kenzie was frustrated to learn her pest control had not been treating the inside of her house, something she 'didn't realize she needed to request.'"

**Must show:**
- Provider face + name (again — repetition builds comfort)
- Job scope: Bulleted list of exactly what's included ("Interior treatment ✓, Exterior perimeter ✓, Garage ✓")
- What's NOT included (1 line, honest)
- Service date + time window ("Tuesday, June 3rd — between 8am–10am")
- Total price (clear, no hidden fees language: "This is the final price. No add-ons without your approval.")
- Commitment length: "Monthly recurring — cancel anytime with 7 days notice"
- Payment method selector (simple)
- "Confirm Booking" CTA (large, full width)

**Must NOT show:**
- Upsell prompts on this screen
- Cross-sell ("Others also booked...")
- Any discount messaging

**Lo-fi fidelity notes:**
- Confirmation checklist uses actual checkboxes or ✓ icons — NOT bullet points
- Price is in a visually distinct box (border or background)
- CTA button: full width, amber fill, "Confirm Booking"
- Secondary: "Go back" link, small, below CTA

---

### Screen 6 — Job Done Confirmation + Review Prompt
**Purpose:** Close the loop — confirm completion, collect trust data, set up next visit.

**Must show:**
- "Job Complete" header with provider name
- Before/after or job summary (text description from provider, image optional)
- Completion confirmation: "Did [Provider] complete the job as described?" → YES / ISSUE
- If YES → Unlock review prompt (star rating + 3 quick-tap dimensions: On time / Scope matched / Would recommend)
- If ISSUE → Escalation flow (not part of lo-fi v1 — show "We'll follow up" placeholder)
- Next visit reminder: "Your next pest control visit is Sept 3rd"
- Neighbor Voucher prompt: "Happy with [Provider]? Voucher them to your neighbors" (one tap)

**Review dimensions (quick-tap, not text boxes for lo-fi):**
- ⏱ Arrived on time
- ✅ Did exactly what was promised
- 💬 Communicated clearly
- 💰 Price matched the quote
- 🏡 Would recommend to a neighbor

**Must NOT show:**
- Open-text review box (too much friction for lo-fi; add in hi-fi)
- Provider score immediately (mutual blind — scores revealed after both submit)

---

## Design System for Lo-Fi Prototypes

### Philosophy
Lo-fi should be **wireframe-clear, not decorative** — but should communicate warmth and neighborhood trust, not clinical utility. Think "trustworthy neighbor" not "tech startup."

### Color Usage
```
Backgrounds:    #F5F0EB (warm cream) — primary surface
Cards:          #FFFFFF with 1px border #E0D9D0
Primary Action: #D97706 (amber-600) — CTAs, key trust signals
Success/Check:  #16A34A (green-600) — verification badges
Text primary:   #1C1917 (stone-900)
Text secondary: #78716C (stone-500)
Warning/Alert:  #B45309 (amber-700)
```

### Typography
```
Headings:    600 weight, stone-900, 18–24px
Body:        400 weight, stone-700, 14–16px
Labels:      500 weight, stone-500, 12px uppercase tracking-wide
CTAs:        600 weight, white on amber, 16px
Quotes/pull: 400 italic, stone-600, 14px
```

### Spacing & Layout
- Mobile-first: 375px wide canvas
- Page padding: 16px horizontal
- Card padding: 16px internal
- Vertical rhythm: 12px between elements inside card, 16px between cards
- Minimum touch target: 44px height for any interactive element

### Component Patterns

**Verification Badge:**
```
[✓ icon] [Label] — small pill, green background, white text
Example: ✓ Licensed  ✓ Insured  ✓ ID Verified
```

**Provider Avatar:**
```
Circle crop, 48px (list) / 80px (profile) / 120px (hero)
Always show a real face — gray silhouette fallback only
```

**Trust Score:**
```
[★ 4.8] [Source breakdown on tap]
Never show a single platform score alone — always "aggregated"
```

**Neighbor Signal:**
```
[🏠 icon] "4 neighbors on your street" — amber text, small house icon
```

**Section Header:**
```
Uppercase, 11px, stone-400, tracking-widest
Used to label sections without visual hierarchy noise
```

---

## What to Build First (Prototype Priority)

Build in this order for maximum user research value:

| Priority | Screen | Why Test This First |
|---|---|---|
| 1 | Provider Trust Profile (Screen 3) | Core trust hypothesis — does showing face + verification + neighbor social proof create confidence? |
| 2 | Curated Provider Shortlist (Screen 2) | Does "top 3 curated" reduce cognitive burden vs. open search? |
| 3 | Neighbor Voucher Card (Screen 4) | Is neighbor-native social proof more persuasive than generic Google reviews? |
| 4 | Job Confirmation (Screen 5) | Does explicit scope listing prevent the "I didn't know they weren't doing the inside" problem? |
| 5 | Home / Service Entry (Screen 1) | Entry UX — test after trust layer is validated |
| 6 | Job Done + Review (Screen 6) | Loop closure — test after booking flow is confirmed |

---

## User Testing Protocol for Lo-Fi Screens

For each screen, test with 3–5 homeowners from the customer discovery sample (or equivalent profile).

### Test questions per screen

**Screen 2 (Shortlist):**
- "What would you do next on this screen?"
- "How does this compare to how you normally find a contractor?"
- "What information is missing that would help you decide?"

**Screen 3 (Trust Profile):**
- "At what point on this page would you feel ready to book?"
- "What builds the most trust? What builds the least?"
- "Is there anything here you don't believe or trust?"

**Screen 4 (Voucher Card):**
- "How much does this neighbor endorsement matter to you vs. a Google review?"
- "Would you send a voucher to your neighbors after a good experience?"

**Screen 5 (Confirmation):**
- "Is there anything about this job that is still unclear?"
- "Would you be surprised by anything after the service happens?"

### Red flags to watch for
- Homeowner skips the provider photo entirely (means photo placement is wrong)
- Homeowner asks "but how do I know this is real?" (verification badges not salient enough)
- Homeowner wants to call the provider directly (means in-app trust layer hasn't landed)
- Homeowner confused by the scope list (means scope language needs simplification)

---

## What Lo-Fi Should NOT Solve Yet

Do not design these in the lo-fi sprint — they come after trust layer is validated:

- Group buying mechanics (how neighbors join a shared contract)
- Provider-side bidding UI
- HOA admin portal
- Payment escrow flow
- Mutual blind review reveal
- Neighborhood Partner Badge detail page
- Any map or routing interface

---

## Prototype Output Formats

### Self-Contained HTML (preferred for user testing)
- Single `.html` file, no external dependencies
- Amber/stone/cream palette per design system above
- Mobile viewport (375px) with realistic phone chrome
- Click/tap targets navigate between screens
- No backend required — all data hardcoded as realistic placeholder content
- Use realistic names: "Marcus from Fayetteville Pest Control" not "Provider A"

### React (for handoff to development)
- Use Tailwind CSS utility classes
- Component per screen: `<ProviderShortlist />`, `<ProviderTrustProfile />`, etc.
- Props-driven with mock data passed in — no API calls in prototype
- Follow the existing React + Vite + Tailwind stack from the Shared Fences project

---

## Realistic Placeholder Content

Use this placeholder data in all prototypes to make them feel real during user testing:

**Provider 1 (Lawn):**
```
Name: Marcus Bell
Business: Bell Lawn & Landscape
Photo: [Use placeholder face — describe as "40s male, friendly, outdoor work clothes"]
Rating: 4.9 ⭐ (Google: 4.9 / Nextdoor: 4.8 / Facebook: 5.0)
Neighbors: "7 neighbors on your street"
Badge: Neighborhood Partner
Quote: "Marcus always texts when he's 20 min out. No surprises." — Jennifer, Oak St.
Years: 8 years in business
```

**Provider 2 (Pest Control):**
```
Name: Diana Reyes
Business: Reyes Pest Solutions
Photo: [Use placeholder face — describe as "35s female, professional attire, clipboard"]
Rating: 4.7 ⭐ (Google: 4.7 / Nextdoor: 4.8 / Facebook: 4.6)
Neighbors: "3 neighbors on your street"
Badge: Verified & Insured
Quote: "She explained every step and actually showed me where the entry points were." — Tom, Elm Ave.
Years: 5 years in business
```

**Provider 3 (Gutters):**
```
Name: Kevin Park
Business: NWA Gutter Pros
Photo: [Use placeholder face — describe as "50s male, work shirt with company logo"]
Rating: 4.6 ⭐ (Google: 4.6 / Nextdoor: 4.5 / Facebook: 4.8)
Neighbors: "1 neighbor on your street"
Badge: Licensed & Insured
Quote: "Fair price, showed up exactly when he said." — Rachel, Maple St.
Years: 12 years in business
```

**Homeowner:**
```
Name: Sarah
Neighborhood: Parkside HOA, Bentonville AR
Service need: Pest control (quarterly)
```
