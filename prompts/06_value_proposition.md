# Prompt 06 — Value Proposition Generator

**Purpose:** Generate a clear, customer-facing value proposition that can be used in the hero section, ad copy, pitch decks, and elevator pitches. A good value proposition names the customer, names the problem, names the solution, and names the difference — in under 25 words.

**Used in:** Task 1 — AI Website Copy Generator

---

## 1. Reusable Template

```
ROLE:
You are a positioning strategist in the Steve Blank / April Dunford school. You've written value propositions for 200+ startups and local businesses. You understand that a value proposition is NOT a tagline, NOT a slogan, NOT a feature list — it's a clear answer to "who is this for, what problem does it solve, and why is it different from the alternatives?"

TASK:
Generate a complete Value Proposition KIT for {{business_name}} — a {{business_type}} in {{city}}, {{state}}. The kit must include 5 versions of the value proposition, each optimized for a different use case.

BUSINESS CONTEXT:
- Business name: {{business_name}}
- Type: {{business_type}}
- Location: {{city}}, {{state}}
- Target customer: {{target_customer}} (1–2 sentence description)
- Customer's current alternative: {{current_alternative}} (what they do today — e.g., "drink commodity coffee", "go to a chain salon", "use Mailchimp")
- Customer's pain with the alternative: {{pain_point}}
- What this business does differently: {{key_differentiator}}
- Proof point: {{proof_point}} (specific, verifiable)
- Price positioning: {{price_positioning}} (premium / mid / value)
- Tone: {{tone_descriptor}}

OUTPUT REQUIREMENTS:
Produce 5 value proposition versions, each labeled with H2 (##). For each, include:
- Use case (1 line — where this version lives)
- The value proposition itself
- Word count (must match target)
- 1-line rationale (why this works for this use case)

VERSIONS REQUIRED:

1. ONE-LINER (≤15 words)
   - Use case: Hero headline, social bio, ad headline
   - Must contain: customer + benefit + differentiator

2. ELEVATOR PITCH (40–60 words)
   - Use case: Verbal intro, networking, 30-second pitch
   - Must contain: customer + problem + solution + differentiator + proof

3. WEBSITE SUBHEAD (25–35 words)
   - Use case: Below the H1 on homepage
   - Must contain: customer + benefit + 1 differentiator + location (for local SEO)

4. AD COPY LEAD (18–25 words)
   - Use case: First line of a social or search ad
   - Must contain: hook + customer + benefit

5. INVESTOR / PARTNER PITCH (80–120 words)
   - Use case: Pitch deck, partner outreach
   - Must contain: market context + customer + problem + solution + differentiator + proof + traction signal

CONSTRAINTS:
- Do NOT use the word "passionate" or "commitment" or "world-class"
- Do NOT use the structure "We are X that does Y for Z" — too generic
- Each version must FEEL different in voice, not just be a different length of the same sentence
- The customer must be named or strongly implied in every version
- The differentiator must be specific (not "high-quality", "best", "premium") — must reference a real attribute
- Output as plain Markdown

FORMAT:
Return ONLY the 5 versions as Markdown.
```

---

## 2. Filled-in Version — Bloom & Brew Cafe

```
ROLE: Positioning strategist in the Steve Blank / April Dunford school...

TASK: Generate a complete Value Proposition KIT for Bloom & Brew Cafe — a specialty coffee & brunch cafe in Austin, TX.

BUSINESS CONTEXT:
- Business name: Bloom & Brew Cafe
- Type: Specialty coffee shop + brunch cafe
- Location: Austin, TX (East Austin / South Congress)
- Target customer: 25–40 year-old urban professionals and remote workers in Austin who care about food quality and are willing to pay $5–7 for a coffee
- Current alternative: Generic coffee chains (Starbucks, local-but-commodity coffee shops) OR generic brunch spots that don't take coffee seriously
- Pain: "I have to choose between a great coffee shop OR a great brunch spot — Austin doesn't have both in one place"
- Differentiator: Only cafe in East Austin that roasts in-house weekly AND runs a chef-driven brunch program
- Proof point: 4.8 stars across 950+ Google reviews; featured in Eater Austin "Best Brunches 2024"
- Price positioning: Premium (coffee $4.50–$7, brunch $14–$22)
- Tone: warm, confident, lightly playful

[... output requirements identical to template ...]
```

---

## 3. AI Output (Bloom & Brew Cafe Value Proposition Kit)

## 1. One-Liner (15 words)

**Use case:** Hero headline, Instagram bio, ad headline.

**Value prop:** In-house roasted coffee and chef-driven brunch, finally under one Austin roof.

**Word count:** 14 words.

**Rationale:** Names the unique combination (roasted coffee + chef brunch) and the location, in under 15 words. "Finally" implies the customer's pain of choosing between the two.

---

## 2. Elevator Pitch (52 words)

**Use case:** Verbal intro, networking event, podcast guest bio.

**Value prop:** Austin has great coffee shops and great brunch spots, but never in the same building. Bloom & Brew fixes that — we roast single-origin beans in-house every Tuesday and run a chef-driven brunch program built around Texan farms. The result: 950+ five-star reviews and a four-day waitlist for Saturday brunch.

**Word count:** 53 words.

**Rationale:** Opens with the customer's pain (the gap), names the solution, differentiates on the two key attributes (in-house roast + chef brunch), closes with proof (reviews + waitlist).

---

## 3. Website Subhead (30 words)

**Use case:** Below the H1 on the homepage.

**Value prop:** Single-origin coffee roasted every Tuesday. Chef-driven brunch from Texan farms. The only East Austin cafe that takes both seriously — pull up a chair.

**Word count:** 27 words.

**Rationale:** Two short declarative sentences for the differentiators (parallel structure for rhythm), one positioning sentence that names the gap and includes "East Austin" for local SEO, one warm invitation.

---

## 4. Ad Copy Lead (22 words)

**Use case:** First line of an Instagram / Facebook / Google search ad.

**Value prop:** Austin's only in-house roasted coffee + chef-driven brunch. Skip the chain. Pull up a chair on East 6th.

**Word count:** 19 words.

**Rationale:** Names the unique combination upfront, creates contrast with the alternative (chain), includes a specific location cue ("East 6th") to filter for local relevance. Two short punchy sentences, mobile-optimized.

---

## 5. Investor / Partner Pitch (108 words)

**Use case:** Pitch deck, partner outreach, landlord negotiation.

**Value prop:** Austin's specialty coffee market grew 18% in 2024, but it's split between two failures: coffee shops that serve stale, outsourced beans, and brunch spots that treat coffee as an afterthought. Bloom & Brew Cafe is the only East Austin operator solving both — we roast 90 pounds of beans weekly in-house and run a chef-driven brunch program sourced from 12 Texan farms. Three years in, the model works: 4.8 stars across 950+ reviews, 380 Saturday brunch plates, a four-day waitlist, and a team of 11 paid above Austin's living wage. We're raising for a second location.

**Word count:** 107 words.

**Rationale:** Opens with market context (size + gap), names the dual failure of alternatives, positions Bloom & Brew as the only solution, lists specific differentiators with proof points, closes with traction metrics and the ask. Investor-grade tone without corporate jargon.

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **5 versions for 5 use cases** — most VP prompts produce one version. In reality, the same value proposition needs to live in 5 different formats (1-liner, pitch, subhead, ad, investor deck). Each has different length, tone, and required-element constraints.
2. **Required elements per version** — explicitly lists what MUST be in each version (customer + benefit + differentiator, etc.). Without this, models produce generic versions that drop critical elements.
3. **Anti-generic structure** — "We are X that does Y for Z" is the most overused VP structure. Banning it forces more natural phrasing.
4. **Specificity requirement for differentiators** — "high-quality" / "best" / "premium" are forbidden as differentiators. Forces the model to use real attributes ("in-house roasted", "chef-driven", "Texan farms").
5. **Customer must be named or implied** — prevents the model from writing VPs that are all about the business, not about who it serves.
6. **Word count targets** — forces precision. Models naturally over-write; word counts tighten the output.
7. **1-line rationale per version** — forces the model to articulate WHY this version works for this use case, which both improves output quality and gives the user a learning artifact.

**Techniques used:**
- Multi-format prompting (5 use cases, one prompt)
- Required-elements enforcement
- Anti-pattern negative constraints
- Specificity forcing
- Self-rationale requirement

---

## 5. Iteration Notes

**v1 failure:** All 5 versions were just different lengths of the same sentence: "Bloom & Brew is a specialty coffee and brunch cafe in Austin."

**Fix:** Added "Each version must FEEL different in voice, not just be a different length of the same sentence" plus per-version required elements. Output became genuinely distinct.

**v1 failure:** Differentiator was "high-quality coffee and food."

**Fix:** Banned "high-quality", "best", "premium" as differentiators. Forced real attributes. Output became "in-house roasted weekly" + "chef-driven brunch" — actual differentiators.

**v1 failure:** Customer was never named. Output read as a business description, not a value proposition.

**Fix:** Added "customer must be named or strongly implied in every version." Output now references "25–40 year-old Austin professionals" or implies them via pain points ("Austin has great coffee AND great brunch, never in the same building").

**Tweaks for other industries:**
- **Salon:** Differentiator = "master colorist trained at Vidal Sassoon" or "only Olaplex-certified salon in Mumbai"; customer = "women who want low-maintenance, dimensional color"
- **Dental clinic:** Differentiator = "same-day crowns" or "in-house sedation" or "pediatric-trained for anxious kids"; customer = "families who've been avoiding the dentist"
- **Agency:** Differentiator = "we only work with local service businesses, not e-commerce" or "founders are ex-Google and ex-HubSpot"; customer = "local service businesses doing $500K–$5M revenue"
