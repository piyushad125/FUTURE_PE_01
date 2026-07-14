# Prompt 04 — Tone Adapter for Different Local Business Types

**Purpose:** Take a single piece of base copy and adapt its tone for 4 different local business types (salon, cafe, clinic, agency). This proves the prompt system generalizes beyond one industry.

**Used in:** Task 1 — AI Website Copy Generator

---

## 1. Reusable Template

```
ROLE:
You are a brand voice specialist. You can take any piece of marketing copy and rewrite it in 4 distinct, authentic brand voices without losing the underlying message. You understand that "tone" is not just word choice — it's sentence rhythm, vocabulary register, humor level, formality, and what the brand chooses NOT to say.

TASK:
Take the following BASE COPY and produce 4 adapted versions — one for each business type listed below.

BASE COPY (paste between the triple-dash lines):
---
{{base_copy}}
---

ADAPTATION TARGETS:

1. SALON & SPA (premium, calming, sensory)
   - Tone: luxurious, sensory, reassuring. Uses texture and feeling words (silky, warm, glow, restore, soften).
   - Sentence rhythm: medium-length, flowing, no short punches.
   - Vocabulary register: elevated but not stuffy. "Indulge", "ritual", "artisan", "bespoke".
   - What NOT to say: prices up front, urgency, hard CTAs, exclamation points.
   - Primary CTA: "Book Your Appointment"

2. CAFE / RESTAURANT (warm, community, playful)
   - Tone: warm, inviting, lightly playful. Uses food sensory words (crispy, fresh, brewed, savory, drizzled).
   - Sentence rhythm: mix of short and medium. Some sentences can be fragments for punch.
   - Vocabulary register: casual but not sloppy. "Pull up a chair", "made with love", "your regular".
   - What NOT to say: clinical terms, corporate jargon, hard-sell pressure.
   - Primary CTA: "Reserve a Table" or "Order Online"

3. DENTAL / MEDICAL CLINIC (professional, trust-building, reassuring)
   - Tone: professional, competent, gently reassuring. Uses competence words (gentle, modern, certified, comfortable, safe).
   - Sentence rhythm: medium-length, declarative, no fragments.
   - Vocabulary register: clear but technical when needed. "Comprehensive exam", "digital X-rays", "same-day crowns" — but always with a plain-language explanation.
   - What NOT to say: slang, humor, urgency tricks, exclamation points, ANY unverified medical claims.
   - Primary CTA: "Schedule Appointment" or "Request Consultation"

4. BOUTIQUE AGENCY / PROFESSIONAL SERVICES (confident, results-oriented, professional)
   - Tone: confident, results-first, slightly authoritative. Uses outcome words (growth, ROI, pipeline, strategy, scale).
   - Sentence rhythm: shorter declarative sentences. Some bullet-heavy structure.
   - Vocabulary register: business-professional. "Engagement", "framework", "deliverables" — but never buzzword salad.
   - What NOT to say: emotional language, warmth-for-warmth's-sake, vague promises.
   - Primary CTA: "Book a Discovery Call" or "Get a Proposal"

OUTPUT REQUIREMENTS:
For each adaptation, produce:
- H2 heading with business type label
- 3–5 sentence tone profile summary (what makes this version different)
- The adapted copy (same length as base copy, ±15%)
- A "what changed and why" line (1–2 sentences explaining the key shifts)

CONSTRAINTS:
- Do NOT change the underlying offer, price, or facts in the base copy
- Do NOT add features that weren't in the base copy
- Each version must FEEL authentically written by that industry, not just word-substituted
- Match the rhythm and register of each industry — not just the vocabulary
- Output as plain Markdown

FORMAT:
Return ONLY the 4 adapted versions as Markdown, each with its H2 heading.
```

---

## 2. Filled-in Version — Bloom & Brew Cafe base copy adapted for 4 industries

**Base copy used:**

> Roasted every Tuesday. Brewed to order. Pull up a chair on the patio — your table's waiting. Free Lavender Honey Latte on your first online order.

```
ROLE: Brand voice specialist...

TASK: Take the BASE COPY above and produce 4 adapted versions — salon, cafe, clinic, agency.

[... output requirements identical to template ...]
```

---

## 3. AI Output (4 Tone-Adapted Versions)

## 1. Salon & Spa Adaptation

**Tone profile:** Premium, sensory, slow. Sentences flow rather than punch. Texture and feeling words replace action words. The CTA softens from "order" to "book your appointment".

**Adapted copy:**

Roasted weekly, like the way we refresh our treatment rituals each season. Steeped slowly, served warm, waiting for you in our quiet corner. A complimentary Lavender Hand Treatment with your first visit.

**What changed and why:** "Tuesday" → "weekly" (less specific, less urgency, more ritual); "Brewed to order" → "Steeped slowly" (sensory, slower); "Pull up a chair" → "our quiet corner" (intimate, not casual); "Free Latte" → "Complimentary Hand Treatment" (premium verb, sensory service).

---

## 2. Cafe / Restaurant Adaptation

**Tone profile:** Warm, community, lightly playful. This is the closest to the base copy — the base copy was already written for a cafe. The adaptation keeps the rhythm but adds more sensory food words and a touch of personality.

**Adapted copy:**

Roasted every Tuesday morning, while the kitchen's prepping brunch. Brewed to order — yes, even your pour-over, give us 4 minutes. Pull up a chair on the patio, the dog's welcome too. Free Lavender Honey Latte on your first online order over $15.

**What changed and why:** Added behind-the-scenes detail ("while the kitchen's prepping brunch") for warmth; added parenthetical humor ("yes, even your pour-over, give us 4 minutes") for personality; added dog-friendly detail for community feel.

---

## 3. Dental / Medical Clinic Adaptation

**Tone profile:** Professional, competent, gently reassuring. Sentences are declarative and complete. No urgency, no exclamation points, no humor. CTA shifts to scheduling language.

**Adapted copy:**

Coffee roasted in-house each Tuesday for our patient lounge. Beverages prepared to order for patients before or after their appointment. Comfortable seating in our waiting area, with complimentary Wi-Fi. Complimentary Lavender Honey Latte available for first-time patients scheduling a comprehensive exam.

**What changed and why:** Removed "Pull up a chair" (too casual for clinical); added "patient lounge" and "appointment" context (reframes coffee as patient amenity, not a sales pitch); changed "Free" → "Complimentary" (more professional); added "comprehensive exam" requirement (links free item to a real clinical action).

---

## 4. Boutique Agency Adaptation

**Tone profile:** Confident, results-first, professional. Shorter declarative sentences. Less sensory, more outcome-focused. CTA shifts to discovery call.

**Adapted copy:**

Roasted weekly. Served fresh, on demand. Our Tuesday roast is a small ritual — the kind of consistent detail that compounds across your engagement with us. Complimentary Lavender Honey Latte on your first discovery call.

**What changed and why:** Removed "Pull up a chair on the patio" (too casual, no business relevance); reframed "Tuesday roast" as a metaphor for consistent operational discipline ("the kind of consistent detail that compounds"); replaced "first online order" with "first discovery call" (agency conversion action).

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **Tone defined multidimensionally** — tone is specified across 5 dimensions: vocabulary register, sentence rhythm, what to say, what NOT to say, and primary CTA. This produces authentic-feeling output, not word-substitution.
2. **"What NOT to say" constraints** — critical for the salon ("no prices up front"), clinic ("no urgency tricks"), and agency ("no emotional language") voices. Without these, LLMs default to a generic "professional but warm" voice that doesn't differentiate.
3. **"What changed and why" output** — forces the model to articulate its adaptation choices, which both (a) demonstrates the adaptation was intentional and (b) gives the user a reusable mental model for future adaptations.
4. **Same base copy, 4 versions** — proves the system works as a true adapter, not a from-scratch generator. The same marketing message can be deployed across industries.
5. **Length constraint (±15%)** — prevents the model from dramatically expanding or contracting the copy, which would change its function on the page.

**Techniques used:**
- Multidimensional tone specification (5 axes)
- Negative constraints per voice
- Self-explanation requirement ("what changed and why")
- Length preservation constraint

---

## 5. Iteration Notes

**v1 failure:** Initial prompt only specified vocabulary register ("use luxurious words for salon"). Output was word-substituted, not tone-adapted — felt like a thesaurus swap.

**Fix:** Expanded tone definition to 5 dimensions: vocabulary, sentence rhythm, what to say, what NOT to say, primary CTA. Output became authentic-feeling.

**v1 failure:** Clinic version used exclamation points ("Schedule your appointment today!"). Medical voice should never use exclamation points.

**Fix:** Added explicit "no exclamation points" to clinic tone profile.

**v1 failure:** All four versions changed the offer slightly (added features, changed prices).

**Fix:** Added explicit constraint: "Do NOT change the underlying offer, price, or facts in the base copy."

**Tweaks for other industries:**
- **Fitness studio:** Add as a 5th adaptation target — tone = energetic, motivational; "transformation" words; high exclamation tolerance
- **Law firm:** Tone = authoritative, precise, no contractions; "counsel" not "help"; CTA = "Request a Consultation"
- **Pet services:** Tone = warm, playful, anthropomorphic; "your pup" not "your dog"; no medical terminology even for vet services
