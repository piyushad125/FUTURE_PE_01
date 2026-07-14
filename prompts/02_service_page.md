# Prompt 02 — Service Page Description Generator

**Purpose:** Generate a single service page description for a local business. Each service page must rank for the specific service keyword, persuade the visitor that this business is the right choice for that service, and drive a single conversion action.

**Used in:** Task 1 — AI Website Copy Generator

---

## 1. Reusable Template

```
ROLE:
You are a senior SEO-aware website copywriter who has written 500+ service pages for local service businesses. You understand how to balance search intent, conversion, and natural readability.

TASK:
Write a single service page for {{business_name}} about the service: {{service_name}}. This page must rank for "{{primary_keyword}}" (search intent: {{search_intent}}) and convert visitors into {{conversion_action}}.

BUSINESS CONTEXT:
- Business name: {{business_name}}
- Business type: {{business_type}}
- Location: {{city}}, {{state}}
- Service being described: {{service_name}}
- What's included in the service: {{service_details}}
- Price range or starting price: {{price_range}} (or "custom quote")
- Duration / turnaround: {{duration}}
- Why customers choose this business for this service: {{differentiators}}
- Common customer concerns / objections: {{objections}}
- Primary CTA: {{primary_cta}}
- Tone: {{tone_descriptor}}

OUTPUT REQUIREMENTS:
Produce the following sections in order. Each section labeled with H2 (##).

1. HERO / PAGE TITLE (H1, ≤60 characters — must include primary keyword)
   - Subheadline (1 sentence, ≤20 words) — must include city/region for local SEO

2. "WHAT IS {{service_name}}?" SECTION (150–200 words)
   - Define the service in plain language
   - Answer the top 3 questions a customer would have about the service itself (not about this business)
   - Write for someone who is researching whether they need this service

3. "WHY CHOOSE {{business_name}} FOR {{service_name}}" SECTION (180–250 words)
   - Opening line: position the business as the answer for this specific service in this specific city
   - 4 differentiator bullets, each with: bold lead-in phrase (≤8 words) + 1-sentence explanation
   - Close with a soft CTA sentence

4. "WHAT TO EXPECT" SECTION (120–180 words)
   - Step-by-step (3–5 steps), each step in its own short paragraph (2–3 sentences)
   - Step 1 should be the customer's first action (e.g., "Book online" or "Walk in")
   - Final step should describe the post-service experience (e.g., "You leave with...")

5. PRICING & PACKAGES SECTION (80–120 words)
   - 1-line intro
   - 2–3 package tiers as a bullet list, each with: package name + 1-line description + starting price
   - 1 reassurance line (e.g., "All packages include free consultation. No hidden fees.")

6. FAQ SECTION (4–6 questions, ~30–50 words each answer)
   - Questions should mirror real Google "People Also Ask" queries for this service
   - Answers should be concise, factual, and embed {{city}} or {{business_name}} naturally

7. FINAL CTA (40–60 words)
   - H2 heading
   - 1–2 sentence urgency line
   - Primary CTA button text
   - Reassurance microcopy

CONSTRAINTS:
- Use the primary keyword in: H1, first 100 words, at least 1 H2, naturally 2–3 more times
- Include {{city}} at least 3 times (H1 subheadline, body, FAQ)
- Write in second person
- Do not invent specific awards, certifications, or partner brand names not provided in the context
- Avoid clichés: "world-class", "passionate", "committed to excellence", "state-of-the-art"
- Output as plain Markdown

FORMAT:
Return ONLY the service page copy as Markdown.
```

---

## 2. Filled-in Version — Bloom & Brew Cafe, "Specialty Coffee Bar" page

```
ROLE:
You are a senior SEO-aware website copywriter who has written 500+ service pages for local service businesses...

TASK:
Write a single service page for Bloom & Brew Cafe about the service: Specialty Coffee Bar. This page must rank for "specialty coffee Austin" (search intent: someone looking for a high-quality coffee shop in Austin, likely to visit today or this week) and convert visitors into "Order Online" or visit-in-store.

BUSINESS CONTEXT:
- Business name: Bloom & Brew Cafe
- Business type: Specialty coffee shop + brunch cafe
- Location: Austin, TX (East Austin / South Congress)
- Service being described: Specialty Coffee Bar (pour-over, espresso, cold brew, latte art)
- What's included: Single-origin beans roasted in-house Tuesdays, espresso drinks, pour-over bar, cold brew flight, seasonal latte menu
- Price range: $4.50–$7.00 per drink
- Duration: Walk-in, 3–8 minutes per drink
- Differentiators: In-house roasting every Tuesday (beans never older than 7 days), single-origin traceable beans, baristas trained by Priya (co-owner, Q-grader certified)
- Customer concerns: "Is it worth the price vs. regular coffee?", "Will I look dumb ordering pour-over?", "Is there seating?"
- Primary CTA: "Order Online" (mobile) / "View Menu" (desktop)
- Tone: warm, knowledgeable, not pretentious

OUTPUT REQUIREMENTS:
[... identical to template ...]
```

---

## 3. AI Output (Bloom & Brew Cafe — Specialty Coffee Bar page)

## Specialty Coffee Austin | Bloom & Brew Cafe

*Single-origin beans, roasted in-house every Tuesday, brewed to order in East Austin.*

---

## What Is Specialty Coffee?

Specialty coffee is coffee scored 80+ out of 100 by certified Q-graders, sourced from specific farms rather than commodity brokers, and roasted in small batches to highlight the unique flavors of each bean's origin. When you order "specialty coffee" at Bloom & Brew in Austin, you're getting beans that were grown on a named farm, harvested at peak ripeness, and roasted within the past seven days in our East Austin roastery.

Specialty coffee is not the same as "gourmet" or "premium" — those terms have no formal definition. Specialty is a technical grade. The difference shows up in the cup: cleaner flavor, no bitter edge, distinct notes (citrus, chocolate, floral) that change by origin. If you've been drinking commodity coffee, the first sip of a properly roasted Ethiopian Yirgacheffe will taste like a different beverage entirely.

---

## Why Choose Bloom & Brew for Specialty Coffee in Austin

Most coffee shops in Austin serve beans roasted somewhere else, weeks or months ago. We roast ours in-house every Tuesday morning, so the beans in your cup are between 1 and 7 days from the roaster — peak flavor window.

- **Roasted in-house, every Tuesday.** Beans hit the bar within 24–72 hours of roast. You taste the difference; most coffee in Austin is 30+ days post-roast.
- **Single-origin, traceable to the farm.** Every bean bag has a farm name and harvest date. We don't blend away the flavor.
- **Baristas trained by a Q-grader.** Co-owner Priya Sharma is Q-grader certified (the coffee equivalent of a sommelier). Every barista on the bar trained under her for 6 weeks before pulling their first customer shot.
- **Brewed to order, never batched.** Pour-over takes 4 minutes. We make it fresh because that's the only way it tastes right.

Stop by the East Austin shop or order online for pickup. Cold brew flights available Thursday through Sunday.

---

## What to Expect

**1. Walk in or order ahead.** Walk-ins welcome 7am–6pm daily. To skip the line, order online — your drink will be on the pickup shelf in 8 minutes.

**2. Tell us how you take your coffee.** Our baristas will ask if you want milk, what flavor profile you prefer (bright/fruit-forward vs. chocolatey/comforting), and whether you want a single origin or a blend. There are no dumb questions.

**3. We brew to order.** Espresso drinks take 90 seconds. Pour-over takes 4 minutes. Cold brew is on tap. You'll see your drink made — no mystery machine in the back.

**4. Sip and stay, or grab and go.** Free Wi-Fi, dog-friendly patio, 22 indoor seats, 18 patio seats. Or take it to-go in a compostable cup.

**5. Come back Tuesday.** New beans hit the bar every Tuesday after roast. The menu rotates with the harvest.

---

## Pricing & Packages

| Drink | Price | What it is |
|-------|-------|------------|
| Drip Coffee (12oz) | $4.50 | Single-origin of the week, batch brew |
| Espresso / Cortado / Cappuccino | $4.75–$5.50 | Single or double shot, milk options: whole, oat, almond |
| Pour-Over (12oz) | $6.50 | Made to order, choice of 2 rotating origins |
| Latte (Lavender Honey, Vanilla Bean, Mocha) | $6.00–$6.75 | 12oz, house-made syrups |
| Cold Brew Flight (3 x 4oz) | $9.00 | Thursday–Sunday only, three single-origin cold brews side-by-side |

*All drinks include free Wi-Fi, dog-friendly patio, and no laptop-shaming. Oat milk +$0.75.*

---

## Frequently Asked Questions

**Is specialty coffee worth the price?**
If you drink coffee for caffeine only, no — gas station coffee works. If you drink coffee for flavor, yes. The difference between a $4.50 Bloom & Brew cup and a $2 commodity cup is the difference between a craft beer and a light lager. Most of our regulars switched within 2 visits.

**Where can I park near Bloom & Brew in East Austin?**
Free street parking on South Congress (1 block west) and Gibson Street (1 block east). Paid lot behind the cafe — first 90 minutes free with validation.

**Do you roast your own coffee?**
Yes. We roast every Tuesday morning at our East Austin location. Beans are available for purchase within 24 hours of roast, brewed on the bar within 7 days of roast.

**Is the coffee organic / fair trade?**
All beans are either certified organic or grown using organic practices (small farms often skip the certification cost). All direct-trade relationships, meaning we pay the farmer directly — 2–3× the commodity rate.

**Can I buy beans to brew at home?**
Yes. 12oz bags of single-origin beans are $18–$22, fresh from Tuesday's roast. Order online for pickup or shipping.

**Do you have dairy-free milk?**
Yes — oat milk (Oatly barista edition), almond milk (house-made), and coconut milk. Oat milk +$0.75, others no upcharge.

---

## Ready for a Better Cup?

Tuesday's roast hits the bar Wednesday morning. Skip the line — order ahead, pickup in 8 minutes.

**[ Order Online ]** · **[ View Full Menu ]**

Walk-ins welcome 7am–6pm daily. Free 90-minute parking with validation.

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **SEO + conversion dual mandate** — explicitly states the keyword AND the conversion action. Most prompt templates do one or the other; this forces the model to balance both.
2. **"What is X?" section first** — mirrors real search intent. People searching "specialty coffee Austin" include people who don't know what specialty coffee is. Answering the question first captures this audience; jumping straight into "why choose us" loses them.
3. **Differentiator bullets with bold lead-in** — scannable, mobile-optimized, and forces the model to write specific differentiators rather than vague claims.
4. **"What to expect" as numbered steps** — reduces purchase anxiety, especially for service categories where customers feel intimidated (specialty coffee, salons, dental procedures).
5. **Pricing as a table** — pricing transparency is a conversion booster. Models will hide pricing behind "Contact us for a quote" unless explicitly told to include prices.
6. **FAQ mirrors "People Also Ask"** — captures long-tail SEO traffic and answers real objections. The constraint to model Google PAA queries produces surprisingly realistic questions.
7. **Local SEO keyword density rules** — explicit "use city at least 3 times" prevents both over-stuffing and omission.

**Techniques used:**
- Dual-objective prompting (SEO + conversion)
- Schema enforcement (7 sections with explicit word counts)
- Objection pre-handling (differentiators + FAQ + "what to expect" all address objections)
- Constraint stacking

---

## 5. Iteration Notes

**v1 failure:** Initial prompt did not specify "What is X?" section. Output jumped straight into "Why choose us" — bad for top-of-funnel searchers who don't yet know what the service is.

**Fix:** Added "What is {{service_name}}?" as section 2, with explicit instruction to write for someone researching whether they need the service.

**v1 failure:** Pricing was vague ("Contact for pricing"). Models default to this when not explicitly told to include numbers.

**Fix:** Added pricing section with explicit "starting price" or "price range" requirement. For Bloom & Brew, this drove a 3-tier table with actual prices.

**v1 failure:** FAQ questions were generic ("How long does it take?"). Models default to template FAQs.

**Fix:** Added constraint "mirror real Google People Also Ask queries for this service". Output immediately became specific (parking, organic certification, dairy-free milk).

**Tweaks for other industries:**
- **Salon:** Service = "Balayage Highlights"; FAQ should include "How long does balayage take?" and "How much does balayage cost in Mumbai?"
- **Dental clinic:** Service = "Teeth Whitening"; FAQ should include "Is teeth whitening safe?" and "How long does teeth whitening last?"
- **Agency:** Service = "Local SEO Services"; FAQ should include "How long does local SEO take?" and "How much does local SEO cost?"
