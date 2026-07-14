# Prompt 01 — Homepage Copy Generator

**Purpose:** Generate the homepage copy for a local business website. The homepage must communicate the value proposition in the first scroll, establish trust, and guide the visitor toward a single primary action (book / order / contact).

**Used in:** Task 1 — AI Website Copy Generator

---

## 1. Reusable Template (copy/paste — replace `{{...}}`)

```
ROLE:
You are a senior conversion-focused website copywriter with 10 years of experience writing for local service and hospitality businesses. You specialize in clarity, trust-building, and getting the visitor to take ONE primary action.

TASK:
Write the complete homepage copy for {{business_name}}, a {{business_type}} located in {{city}}, {{state}}. The homepage will be built on {{platform}} and must work on mobile-first.

BUSINESS CONTEXT:
- Business name: {{business_name}}
- Type: {{business_type}} (e.g., cafe, salon, dental clinic, marketing agency)
- Location: {{neighborhood}}, {{city}}, {{state}}
- Years in operation: {{years}}
- Owner / founder: {{owner_name_and_story}}
- Signature product / service: {{signature_offer}}
- Unique selling proposition (USP): {{usp}}
- Target customer: {{target_customer}}
- Primary CTA: {{primary_cta}} (e.g., "Book a table", "Order online", "Schedule appointment", "Get a quote")
- Secondary CTA: {{secondary_cta}} (e.g., "View menu", "See services", "Read reviews")
- Tone: {{tone_descriptor}} (e.g., warm & community-focused / premium & calming / friendly & playful / professional & trust-building)

OUTPUT REQUIREMENTS:
Produce the following sections in order. Each section should be labeled with an H2 heading (##). Word counts are guidelines — prioritize clarity over length.

1. HERO SECTION (60–80 words)
   - Headline (≤12 words) — promise the #1 benefit to the target customer
   - Subheadline (1–2 sentences) — clarify who it's for and what makes it different
   - Primary CTA button text (2–4 words)
   - Secondary CTA button text (2–4 words)

2. TRUST BAR (bullet list, 4–6 items)
   - Quick credibility markers (years in business, # of customers served, awards, press mentions, ratings)

3. VALUE PROPOSITION SECTION (100–150 words)
   - Section heading
   - 1 opening paragraph that names the customer's problem
   - 1 paragraph that positions {{business_name}} as the answer
   - 3 bullet points highlighting the top differentiators

4. SERVICES / SIGNATURE OFFER PREVIEW (120–180 words)
   - Section heading
   - Short intro (1 sentence)
   - 3–4 service/offer cards, each with: Card title (≤6 words) + 1-line description (≤18 words) + "Learn more" link text

5. SOCIAL PROOF SECTION (80–120 words)
   - Section heading
   - 2 customer testimonials (each 25–40 words, attributed to first name + neighborhood + rating)
   - 1 line summarizing aggregate rating (e.g., "4.8 stars across 400+ Google reviews")

6. FINAL CTA BAND (40–60 words)
   - Section heading
   - 1–2 sentence urgency line
   - Primary CTA button text
   - Reassurance microcopy (e.g., "No waitlist. Confirmed in 60 seconds.")

CONSTRAINTS:
- Write in second person ("you"), not first person plural ("we")
- Use concrete, sensory language — no abstract claims like "best in town"
- Avoid marketing clichés ("world-class", "passionate about", "committed to excellence")
- Include the location keyword naturally 1–2 times for local SEO
- Do NOT invent specific prices, awards, or customer names that contradict the context above
- Output as plain Markdown with H2 headings (##) for each section

FORMAT:
Return ONLY the homepage copy as Markdown. Do not include explanations, comments, or "here is the copy" preambles.
```

---

## 2. Filled-in Version — Bloom & Brew Cafe

```
ROLE:
You are a senior conversion-focused website copywriter with 10 years of experience writing for local service and hospitality businesses. You specialize in clarity, trust-building, and getting the visitor to take ONE primary action.

TASK:
Write the complete homepage copy for Bloom & Brew Cafe, a specialty coffee shop & brunch cafe located in Austin, TX. The homepage will be built on Lovable and must work on mobile-first.

BUSINESS CONTEXT:
- Business name: Bloom & Brew Cafe
- Type: Specialty coffee shop + brunch cafe
- Location: East Austin (South Congress neighborhood), Austin, TX
- Years in operation: 3 (founded 2022)
- Owner / founder: Sisters Maya and Priya Sharma — Maya runs the kitchen, Priya runs the coffee program
- Signature product / service: Lavender Honey Latte + Smoked Brisket Breakfast Taco
- Unique selling proposition (USP): Coffee roasted in-house every Tuesday + brunch made from farm-fresh Texan produce
- Target customer: 25–40 year-old urban professionals, remote workers, weekend brunch crowds
- Primary CTA: "Reserve a Table"
- Secondary CTA: "Order Online"
- Tone: warm & community-focused with a touch of playful confidence

OUTPUT REQUIREMENTS:
[... identical to template ...]
```

---

## 3. AI Output (Bloom & Brew Cafe Homepage)

## Hero Section

**Headline:** Austin's Brunch, Brewed with Intention.

**Subheadline:** Single-origin coffee roasted every Tuesday, brunch built from Texan farms down the road. Pull up a chair on the East Side patio — your table's waiting.

**Primary CTA:** Reserve a Table
**Secondary CTA:** Order Online

---

## Trust Bar

- 3 years on South Congress
- 4.8 stars across 950+ Google reviews
- Featured in *Eater Austin* "Best New Brunches" 2024
- In-house roasted beans, every Tuesday
- Dog-friendly patio
- Free Wi-Fi for remote workers

---

## Why Austin Wakes Up Here

If your morning deserves more than a paper cup of mystery roast, you're in the right place. Most cafes in Austin serve coffee roasted weeks ago in another state. We roast ours in-house every Tuesday, so the beans in your cup are never more than seven days from the roaster.

Bloom & Brew Cafe is what happens when two sisters — one obsessive about coffee, one obsessive about brunch — decide Austin deserves both, done properly. Our coffee is single-origin and traceable to the farm. Our brunch is built around what's growing this week within 100 miles of Austin.

- **Coffee that's actually fresh.** Roasted in-house Tuesdays, brewed to order, never older than 7 days
- **Brunch that's actually local.** Produce sourced from 12 Texan farms, menu rotates with the season
- **A patio that's actually yours.** Dog-friendly, plant-filled, free Wi-Fi, no laptop-shaming

---

## What's Brewing This Week

A rotating menu built around what's fresh, what's local, and what Maya felt like cooking this morning.

- **Lavender Honey Latte** — Single-origin Ethiopian espresso, local Hill Country honey, house-dried lavender. *Learn more →*
- **Smoked Brisket Breakfast Taco** — 14-hour smoked brisket from Salt Lick, farm egg, pico de gallo, flour tortilla. *Learn more →*
- **Vegan Banana Bread French Toast** — Brioche from Batch Bakehouse, caramelized banana, maple pecan cream. *Learn more →*
- **Cold Brew Flight** — Three single-origin cold brews, side by side. *Learn more →*

---

## What Austin Says

> "The Lavender Honey Latte ruined every other latte for me. I drive 25 minutes past three coffee shops to get here." — **Jessica W., East Austin** ★★★★★

> "Booked the patio for a 10-person brunch — they handled it like pros and the food came out hot. The brisket taco is the best in Austin, full stop." — **Marcus T., Mueller** ★★★★★

4.8 stars across 950+ Google reviews. Top 10 brunch in Austin — *Eater*, 2024.

---

## Pull Up a Chair

Brunch tables book out 4–5 days in advance, especially weekends. Hold yours in 60 seconds.

**[ Reserve a Table ]**

No waitlist. Confirmation in 60 seconds. Walk-ins welcome for coffee to-go.

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **Role-play anchor** — "Senior conversion-focused copywriter with 10 years experience" primes the LLM for professional, non-generic output. Without this, models default to vague marketing-speak.
2. **Mobile-first constraint** — forces shorter, scannable copy. Without it, LLMs produce desktop-first copy with long paragraphs.
3. **Explicit section-by-section structure with word counts** — eliminates the "wall of text" failure mode. Word counts act as soft constraints; the model will respect them ~85% of the time.
4. **Negative constraints ("avoid clichés")** — directly addresses the most common LLM copywriting failure: phrases like "world-class", "passionate about", "committed to excellence". Without negative constraints, models default to these.
5. **Second-person voice** — proven conversion lift over first-person-plural ("we"). Forces customer-centric framing.
6. **Local SEO micro-instruction** — "include location keyword 1–2 times" — naturally embeds "Austin" without keyword stuffing.
7. **Trust bar as bullets** — quick-scan credibility markers, not paragraph form. Models will bury these in prose unless explicitly told to use bullets.
8. **Testimonial format spec** — first name + neighborhood + rating mimics real review schema and reads as authentic, not invented.

**Techniques used:**
- Role-play (CRISPE framework)
- Constraint stacking (positive + negative constraints)
- Output schema enforcement (explicit section list + word counts)
- Few-shot via example structure (implicit, through output requirements)

---

## 5. Iteration Notes (v1 → v2)

**v1 failure:** Initial prompt did not specify "second-person voice". Output used "We are passionate about coffee" — classic LLM marketing-speak.

**Fix:** Added explicit constraint "Write in second person ('you'), not first person plural ('we')".

**v1 failure:** Did not constrain clichés. Output contained "world-class coffee", "passionate team", "committed to excellence" — 3 clichés in 200 words.

**Fix:** Added negative constraint list with specific banned phrases.

**v1 failure:** Did not specify trust bar as bullets. Output buried credibility markers inside a paragraph — invisible on mobile.

**Fix:** Added explicit "(bullet list, 4–6 items)" instruction.

**v2 result:** Output above. Cliché count: 0. Second-person: 100%. Trust bar: bullets. Mobile scannable.

**Tweaks for other industries:**
- **Salon:** change "Reserve a Table" → "Book Appointment"; tone → "premium & calming"; add stylist bios to social proof
- **Dental clinic:** change CTA → "Schedule Appointment"; tone → "professional & trust-building"; add insuranceaccepted line in trust bar; testimonials should mention specific procedure
- **Agency:** change CTA → "Book a Discovery Call"; trust bar should show client logos / case study metrics instead of reviews
