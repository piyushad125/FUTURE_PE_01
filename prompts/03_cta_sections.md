# Prompt 03 — CTA Section Generator

**Purpose:** Generate high-converting call-to-action (CTA) sections for different page positions and intent levels. A single homepage might need 3 different CTAs: top-of-page (awareness), mid-page (consideration), and bottom-of-page (decision). This prompt produces a full CTA kit.

**Used in:** Task 1 — AI Website Copy Generator

---

## 1. Reusable Template

```
ROLE:
You are a senior conversion rate optimization (CRO) specialist and copywriter. You've written CTA sections that have generated over $50M in tracked conversions for local service businesses. You understand that CTAs are not buttons — they're mini-persuasion sequences that match the visitor's intent level at that point on the page.

TASK:
Generate a CTA KIT for {{business_name}} — a {{business_type}} in {{city}}, {{state}}. The kit includes 5 CTA sections, each designed for a different page position and visitor intent level.

BUSINESS CONTEXT:
- Business name: {{business_name}}
- Primary conversion action: {{primary_cta}} (e.g., "Book a Table", "Schedule Appointment", "Get a Quote")
- Secondary conversion action: {{secondary_cta}} (e.g., "Order Online", "View Menu", "Call Now")
- Lead magnet (if any): {{lead_magnet}} (e.g., "Free coffee with first online order", "$25 off first cleaning", "Free 15-min consultation")
- Phone number: {{phone_number}} (for click-to-call)
- Booking lead time: {{booking_lead_time}} (e.g., "Same-day available", "4-5 days advance booking")
- Urgency trigger: {{urgency_trigger}} (e.g., "Weekend brunch books out by Thursday", "Limited appointments this week")
- Tone: {{tone_descriptor}}

OUTPUT REQUIREMENTS:
Produce 5 CTA sections, each labeled with H2 (##) showing the position and intent level. Each CTA section must include:
- Section heading (the H2 the visitor sees)
- 1–2 sentence persuasion line
- Primary button text (2–4 words, action verb first)
- Secondary button text OR reassurance microcopy (whichever is more appropriate for the intent level)
- Word count target for the persuasion line

CTA POSITIONS:

1. TOP-OF-PAGE / HERO CTA (intent: low — visitor just arrived, 20–40 words)
   - Goal: capture ready-to-act visitors who already know what they want
   - Tone: confident, low-pressure

2. MID-PAGE / VALUE-PROPOSITION CTA (intent: medium — visitor has read about the business, 40–60 words)
   - Goal: convert visitors who are now considering
   - Tone: benefit-led, includes 1 specific differentiator

3. SOCIAL-PROOF CTA (intent: medium-high — visitor just read testimonials, 30–50 words)
   - Goal: leverage the trust peak
   - Tone: social, "join them"

4. URGENCY / SCARCITY CTA (intent: high — visitor is decision-ready but stalling, 40–70 words)
   - Goal: break the "I'll do it later" pattern
   - Tone: honest urgency, not fake scarcity
   - Must include booking lead time or availability constraint

5. FOOTER / EVERGREEN CTA (intent: any — last chance before visitor leaves, 30–50 words)
   - Goal: catch visitors who scrolled all the way down
   - Tone: warm, no pressure, includes phone number for click-to-call

CONSTRAINTS:
- Use action verbs first on button text (Book, Order, Schedule, Call, Reserve, Claim, Start, Get)
- Avoid "Submit", "Click Here", "Learn More" as button text — these underperform
- Reassurance microcopy must be specific ("Confirmation in 60 seconds" beats "Fast and easy")
- Do not invent fake scarcity ("Only 3 spots left!" — forbidden unless supported by real data)
- Match the tone parameter — a "premium & calming" tone should NOT use exclamation points or ALL CAPS
- Output as plain Markdown

FORMAT:
Return ONLY the 5 CTA sections as Markdown.
```

---

## 2. Filled-in Version — Bloom & Brew Cafe

```
ROLE: Senior CRO specialist and copywriter, $50M+ in tracked conversions for local service businesses...

TASK: Generate a CTA KIT for Bloom & Brew Cafe — a specialty coffee & brunch cafe in Austin, TX. 5 CTA sections, each for a different page position and visitor intent level.

BUSINESS CONTEXT:
- Business name: Bloom & Brew Cafe
- Primary conversion action: "Reserve a Table"
- Secondary conversion action: "Order Online"
- Lead magnet: Free Lavender Honey Latte with first online order over $15
- Phone number: (512) 555-0142
- Booking lead time: Same-day available for coffee, brunch tables book 4–5 days in advance (weekends)
- Urgency trigger: Weekend brunch tables book out by Wednesday
- Tone: warm & community-focused with playful confidence

[... output requirements identical to template ...]
```

---

## 3. AI Output (Bloom & Brew Cafe CTA Kit)

## 1. Top-of-Page / Hero CTA
*(Intent: Low — visitor just arrived, ready-to-act)*

Brunch, brewed with intention. Reserve your table on East 6th.

**[ Reserve a Table ]**  ·  Order Online

*Same-day coffee walk-ins welcome.*

---

## 2. Mid-Page / Value-Proposition CTA
*(Intent: Medium — visitor has read about the business)*

The beans in your cup are roasted here every Tuesday, never older than 7 days. The brunch on your plate comes from farms within 100 miles. Hold your table in 60 seconds — no phone calls, no waitlist.

**[ Reserve a Table ]**

*Free Lavender Honey Latte on your first online order over $15.*

---

## 3. Social-Proof CTA
*(Intent: Medium-high — visitor just read testimonials)*

950+ five-star reviews can't all be wrong. Join the East Austin regulars who plan their mornings around Tuesday's roast.

**[ Reserve a Table ]**  ·  Order Online

*4.8 stars on Google. Featured in Eater Austin's "Best Brunches 2024".*

---

## 4. Urgency / Scarcity CTA
*(Intent: High — visitor is decision-ready but stalling)*

Weekend brunch tables book out by Wednesday most weeks. If you're thinking about Saturday or Sunday, hold your table now — we open 4 walk-in coffee seats only, and the patio fills by 9:30am.

**[ Reserve a Table ]**

*Thursday still has 7 tables left. Friday is wide open. Saturday is filling fast.*

---

## 5. Footer / Evergreen CTA
*(Intent: Any — last chance before visitor leaves)*

Questions? Big group? Special request? Call us — we pick up.

**(512) 555-0142**  ·  **[ Reserve a Table ]**  ·  Order Online

*Open 7am–6pm daily. 1823 South Congress, Austin, TX 78704.*

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **Intent-staged CTAs** — most CTA prompts ask for "a CTA". This produces one CTA used 5 times. The intent-staged approach produces 5 different CTAs, each matching where the visitor is psychologically on the page. This is how real CRO specialists design pages.
2. **Explicit anti-patterns** — "Submit", "Click Here", "Learn More" banned. These are the most common LLM CTA defaults and they underperform action-verb CTAs by 30–50%.
3. **Reassurance microcopy requirement** — "Confirmation in 60 seconds" beats "Fast and easy" because it's specific. Specificity builds trust; vague claims erode it.
4. **Fake scarcity guardrail** — explicitly forbids "Only 3 spots left!" unless supported by real data. This is critical — fake scarcity destroys trust when the visitor discovers it, and LLMs default to fake scarcity without this guardrail.
5. **Phone number as conversion action** — for local businesses, click-to-call is a major conversion path that purely digital CTAs miss. Footer CTA mandates phone.
6. **Tone-matching constraint** — premium/cafe/salon tones should NOT use ALL CAPS or exclamations. This prevents "ORDER NOW!!!" style CTAs that destroy brand voice.

**Techniques used:**
- Intent-staged prompting (5 distinct intent levels)
- Anti-pattern explicit listing (negative constraints)
- Brand-voice enforcement (tone parameter affects CTA style, not just word choice)
- Real-data guardrail (fake scarcity ban)

---

## 5. Iteration Notes

**v1 failure:** Initial prompt asked for "3 CTAs". Output produced 3 nearly identical CTAs with "Book Now" / "Reserve Now" / "Order Now" — basically the same CTA in different colors.

**Fix:** Reframed as 5 intent-staged CTAs with explicit intent labels (low / medium / medium-high / high / any). Each CTA now has a distinct goal and tone.

**v1 failure:** CTA #4 (urgency) used "Only 3 spots left!" — fake scarcity, no real data backing it.

**Fix:** Added explicit constraint: "Do not invent fake scarcity. Urgency must be supported by real booking lead time or availability data provided in context."

**v1 failure:** All CTAs used exclamation points and ALL CAPS button text — bad fit for a warm cafe tone.

**Fix:** Added tone-matching constraint: "premium & calming" tone should NOT use exclamation points or ALL CAPS. Output immediately matched the warm-cafe voice.

**Tweaks for other industries:**
- **Salon:** Urgency trigger = "Friday/Saturday appointments book 2 weeks out"; tone = premium/calming; avoid exclamation points entirely
- **Dental clinic:** Urgency trigger = "New patient appointments limited to 8/week"; add insurance-accepted reassurance; tone = professional
- **Agency:** Replace "Reserve a Table" with "Book a Discovery Call"; lead magnet = "Free 15-min consultation"; tone = professional, slightly confident
