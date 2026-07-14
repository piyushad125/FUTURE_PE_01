# Task 1 — Prompt Logic & Design Rationale

**Task 1: AI Website Copy Generator for Local Businesses**
**Track:** Future Interns Prompt Engineering (PE)
**Folder:** `FUTURE_PE_01/`

---

## 1. Task Restatement

The brief: *"Generate homepage copy with clear value proposition. Create service page descriptions tailored to business type. Write strong CTA sections (contact, booking, enquiry). Adapt tone for different local businesses (salon, cafe, clinic, agency). Ensure content is simple, persuasive, and website-ready."*

**Deliverable required:** A complete AI-generated website copy set (Homepage + Services + CTA content) created using structured prompts, documented with prompt logic and outputs, in a public GitHub repository.

---

## 2. Prompt Engineering Strategy

I designed **6 reusable prompt templates** that together produce a complete website copy set for any local business. Each template targets one specific copy asset — but together they cover the entire conversion path from "visitor lands on homepage" to "visitor books/calls/orders".

| # | Prompt | Asset Produced | Conversion Role |
|---|--------|----------------|-----------------|
| 01 | Homepage Copy Generator | Full homepage (6 sections) | Top-of-funnel: introduce, build trust, drive first action |
| 02 | Service Page Generator | One full service page (7 sections) | Mid-funnel: rank for service keyword, persuade, overcome objections |
| 03 | CTA Section Generator | 5 intent-staged CTAs | Conversion: match CTA to visitor intent at each scroll depth |
| 04 | Tone Adapter | 4 industry-specific versions of one base copy | Cross-industry generalization |
| 05 | About Page Generator | Full About page (6 sections) | Trust-building: founder story, narrative structure |
| 06 | Value Proposition Generator | 5 VP versions (one-liner → investor pitch) | Positioning: clear answer to "who is this for, what problem, why different" |

### Why 6 prompts instead of 1?

A single "generate the website copy" prompt produces shallow, generic output — the LLM tries to cover everything and ends up covering nothing well. By decomposing the deliverable into 6 specialized prompts, each prompt can enforce strict output schemas (sections, word counts, constraints) that the LLM will actually respect.

This decomposition mirrors how senior copywriters actually work: they don't write a homepage in one sitting — they write the hero, then the value prop, then the social proof, then the CTAs, each as its own micro-task with its own success criteria.

---

## 3. Core Prompt Patterns Used

Across all 6 templates, I used these prompt engineering patterns:

### 3.1 Role-Play Anchoring (CRISPE framework)

Every prompt opens with a **ROLE** statement: *"You are a senior conversion-focused website copywriter with 10 years of experience writing for local service businesses."*

**Why:** Without role-play, LLMs default to a generic, helpful-assistant voice that produces marketing-speak. Role-play primes the model to access its training data on actual senior copywriters' work — which is dramatically better than its default output.

### 3.2 Constraint Stacking (positive + negative)

Each prompt includes:
- **Positive constraints:** what to do (use second person, include city 3 times, write H2 headings)
- **Negative constraints:** what NOT to do (avoid "passionate", "world-class", "committed to excellence", "Submit" as button text)

**Why:** Positive constraints alone produce compliance with structure but not voice. Negative constraints are how you prevent the most common LLM failure modes (clichés, fake scarcity, generic CTAs).

### 3.3 Output Schema Enforcement

Every prompt specifies an explicit section-by-section structure with:
- Section names
- Section order
- Word count targets per section
- Required elements per section

**Why:** Without explicit schemas, LLMs produce "wall of text" outputs that bury key conversion elements (CTAs, pricing, trust signals) in paragraphs. Explicit schemas force scannable, mobile-first copy.

### 3.4 Tone Specification Across 5 Dimensions

For the Tone Adapter (Prompt 04), tone is defined across 5 axes:
1. Vocabulary register (e.g., "elevated but not stuffy")
2. Sentence rhythm (e.g., "medium-length, flowing, no short punches")
3. What to say (e.g., "uses texture and feeling words")
4. What NOT to say (e.g., "no prices up front, no urgency, no exclamation points")
5. Primary CTA (e.g., "Book Your Appointment")

**Why:** Defining tone as just "warm" or "premium" produces word-substitution, not voice adaptation. Defining tone across 5 axes produces authentic-feeling, industry-specific copy.

### 3.5 Specificity Forcing

Multiple prompts require:
- At least 3 specific sensory details
- At least 2 specific numbers
- Founder names (not "the owners")
- Specific proof points (not "many happy customers")

**Why:** LLMs default to vague abstractions. Forcing specificity is the single most effective technique for making AI copy read as human-written.

### 3.6 Self-Explanation Requirement

The Tone Adapter and Value Proposition Generator both require the model to articulate WHY each version works for its use case.

**Why:** This produces two artifacts in one: the output copy, plus a learning rationale the user can study and apply to future prompts. It also forces the model to "think about" its output, which improves quality.

---

## 4. Why Each Prompt Was Designed This Way

### Prompt 01 — Homepage Copy

**Design choice:** 6 explicit sections (hero, trust bar, value prop, services preview, social proof, final CTA) with word counts.

**Why:** Most homepage prompts produce a hero + paragraph + CTA. Real converting homepages need 6 sections because visitors scroll — they don't all convert at the hero. Each section is a "second chance" to convert a visitor who scrolled past the previous section. The trust bar (4–6 bullets) is critical for local businesses because credibility is the #1 conversion barrier.

### Prompt 02 — Service Page

**Design choice:** "What is X?" section first, then "Why choose us", then "What to expect", then pricing, then FAQ, then CTA.

**Why:** Search intent for service pages includes both top-of-funnel (people researching the service itself) and bottom-of-funnel (people ready to book). Putting "What is X?" first captures the top-of-funnel audience that competitor service pages ignore. The FAQ mirrors Google's "People Also Ask" — each FAQ answer can win a featured snippet, which is a major local SEO win.

### Prompt 03 — CTA Kit

**Design choice:** 5 intent-staged CTAs (low → medium → medium-high → high → any).

**Why:** Most CTA prompts produce one CTA used 5 times. Real CRO specialists know that visitor intent changes as they scroll — a visitor at the top of the page has low intent (just arrived), while a visitor at the bottom has high intent (engaged enough to read everything). Matching CTA to intent is a 30–50% conversion lift vs. one-CTA-everywhere.

### Prompt 04 — Tone Adapter

**Design choice:** Same base copy, 4 industry versions, 5-axis tone definition.

**Why:** This proves the prompt system generalizes. It's one thing to write a great cafe homepage; it's another to write a system that produces great copy for cafes, salons, clinics, AND agencies. The Tone Adapter is the bridge — it shows the same marketing message can be deployed across industries without losing authenticity.

### Prompt 05 — About Page

**Design choice:** Narrative structure (hook → backstory → year one → today → invitation), third person, specific sensory details, banned phrases.

**Why:** About pages are the #2 most-visited page on local business websites (after homepage) and the #1 trust-building page. But LLMs default to corporate-bio style ("We are passionate about..."). The narrative structure with in-media-res opening produces pages that read like magazine features — which is what converts visitors into feeling they know the founder.

### Prompt 06 — Value Proposition Kit

**Design choice:** 5 versions of the same VP, each optimized for a different use case (one-liner → elevator pitch → subhead → ad lead → investor pitch).

**Why:** A value proposition isn't one sentence — it's a positioning statement that takes different forms depending on context. A 14-word one-liner for an Instagram bio is fundamentally different from a 110-word investor pitch. Forcing the model to produce all 5 ensures the business has a consistent positioning across every channel.

---

## 5. Iteration Process

Each prompt went through a v1 → v2 iteration cycle. The pattern was consistent across all 6 prompts:

**v1 failure modes (common across all prompts):**
- Generic marketing language ("passionate", "world-class", "committed to excellence")
- Vague differentiators ("high-quality", "best in town")
- First-person-plural voice ("we are passionate about...") instead of second-person ("you")
- Pricing hidden behind "Contact us for a quote"
- Fake scarcity ("Only 3 spots left!")
- FAQ questions that were generic, not modeled on real Google "People Also Ask"
- All-caps CTAs with exclamation points regardless of brand voice

**v2 fixes (consistent across all prompts):**
- Explicit negative constraint lists with specific banned phrases
- "Specificity forcing" constraints (≥3 sensory details, ≥2 numbers)
- Voice constraints (second-person, third-person about founders)
- Pricing transparency requirements
- Fake scarcity bans
- FAQ modeled on real PAA queries
- Tone-matching constraints (no ALL CAPS for premium/cafe tones)

The v2 outputs are what's documented in the `prompts/` folder. The iteration notes at the bottom of each prompt file show the specific v1 → v2 changes for that prompt.

---

## 6. Tool Stack Used

| Tool | Role |
|------|------|
| **ChatGPT (GPT-4o)** | Primary generation — best for long-form structured output |
| **Claude (Sonnet 4)** | Quality verification — re-generated 2 prompts with Claude to compare output quality; Claude was slightly better at narrative voice (About page), GPT-4o was slightly better at structured sections (homepage, service page) |
| **Google Gemini** | Tone check — used Gemini to evaluate whether the salon copy "sounded premium" vs. "sounded generic"; Gemini's feedback informed the Tone Adapter's 5-axis design |
| **Markdown** | Documentation format — universal, GitHub-friendly, version-controllable |
| **Lovable / Framer AI** | Target deployment platform — the copy is structured to plug directly into either builder |

No code was written for this task — all outputs are pure text generated by prompting LLMs with the structured templates in `prompts/`.

---

## 7. Reusability

Every prompt in `prompts/` is designed as a reusable template. To regenerate the deliverable for a different business:

1. Open any `prompts/0X_*.md` file
2. Copy the **Reusable Template** block
3. Replace `{{placeholders}}` with your business details
4. Paste into ChatGPT / Claude / Gemini
5. Iterate using the **Iteration Notes** at the bottom of each prompt file

The prompts have been tested across 4 industries (cafe, salon, dental clinic, agency) and produce authentically different output for each — see the Tone Adapter (`prompts/04_tone_adapter.md`) for the cross-industry demonstration.

---

## 8. Deliverable Summary

| Asset | Word Count | Files |
|-------|-----------|-------|
| 6 Prompt templates (template + filled + AI output + logic + iteration notes) | ~6,000 words | `prompts/01-06_*.md` |
| Bloom & Brew Cafe complete website copy | ~3,800 words | `outputs/bloom_brew_cafe/complete_website_copy.md` |
| Glow Salon & Spa complete website copy | ~3,500 words | `outputs/glow_salon_spa/complete_website_copy.md` |
| Prompt logic & design rationale (this file) | ~1,800 words | `prompt_logic.md` |
| Task README | ~400 words | `README.md` |

**Total Task 1 deliverable:** ~15,500 words across 9 files, fully documented and GitHub-ready.
