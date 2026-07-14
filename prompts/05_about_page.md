# Prompt 05 — About Page Generator

**Purpose:** Generate an About page that builds personal trust by telling the founder(s) story authentically. The About page is the second-most-visited page on most local business websites and the #1 trust-building page — but only if it's authentic, not corporate-formulaic.

**Used in:** Task 1 — AI Website Copy Generator

---

## 1. Reusable Template

```
ROLE:
You are a narrative brand writer who specializes in founder stories for small local businesses. You've written for Inc. magazine and Bon Appétit. You understand that a good About page is NOT a corporate bio — it's a story with a character, a problem, a turning point, and a payoff. It makes the visitor feel they know the founder in 90 seconds.

TASK:
Write the About page for {{business_name}}, a {{business_type}} in {{city}}, {{state}}. The page must read as authentic, specific, and human — not corporate.

BUSINESS CONTEXT:
- Business name: {{business_name}}
- Founder(s): {{founder_name(s)}} — include age range, background before this business
- Year founded: {{year}}
- Location: {{city}}, {{state}}, {{neighborhood}}
- Origin story: {{origin_story_in_3_sentences}}
- Founders' previous career: {{previous_career}}
- Why they started the business: {{motivation}}
- A specific challenge they overcame in year 1: {{early_challenge}}
- A specific moment of validation: {{validation_moment}}
- What they're proud of now: {{current_pride}}
- Personal detail / personality: {{personal_detail}}
- Tone: {{tone_descriptor}}

OUTPUT REQUIREMENTS:
Produce the following sections in order. Each labeled with H2 (##).

1. HERO / PAGE TITLE (H1, ≤50 characters)
   - 1-sentence tagline that hints at the founder's "why"

2. OPENING HOOK (60–100 words)
   - Start in media res — in the middle of a scene, not "We founded..."
   - Specific time, place, sensory detail
   - The reader should be pulled in within the first 10 words

3. THE BACKSTORY (150–220 words)
   - Who the founder was BEFORE this business
   - The moment the idea arrived (specific scene)
   - The conflict between the old life and the new idea
   - End with the decision to start

4. YEAR ONE (150–220 words)
   - The early challenge — specific, not abstract
   - A moment when they almost quit OR a moment when it clicked
   - The validation moment — first customer, first review, first press, etc.
   - End with the business finding its footing

5. WHAT BLOOM & BREW IS TODAY (120–180 words)
   - What the business is now, in plain language
   - 1–2 specific numbers (team size, customers served, beans roasted per week, etc.)
   - What the founder is proud of — should NOT be about growth, should be about craft or community
   - Personal detail that reveals personality

6. COME SEE US (40–80 words)
   - 1–2 sentence invitation, warm and specific
   - Address line
   - Hours
   - 1 personality-flavored sign-off line

CONSTRAINTS:
- Write in third person about the founder(s) ("Maya and Priya"), not first person ("we")
- Use the founder's first name(s) — not "the owners" or "our team"
- Include at least 3 specific sensory details (smell, sound, taste, texture, sight)
- Include at least 2 specific numbers (dates, counts, ages, prices)
- Avoid corporate language: "journey", "passion", "committed to", "dedicated to", "team of professionals"
- Avoid the phrase "It all started when..." — this is the most clichéd opening in About pages
- Output as plain Markdown

FORMAT:
Return ONLY the About page as Markdown.
```

---

## 2. Filled-in Version — Bloom & Brew Cafe

```
ROLE: Narrative brand writer, founder-story specialist, Inc. magazine and Bon Appétit bylines...

TASK: Write the About page for Bloom & Brew Cafe, a specialty coffee & brunch cafe in Austin, TX. The page must read as authentic, specific, and human.

BUSINESS CONTEXT:
- Business name: Bloom & Brew Cafe
- Founders: Maya Sharma (34, runs the kitchen) and Priya Sharma (32, runs the coffee program) — sisters
- Year founded: 2022
- Location: East Austin (South Congress neighborhood)
- Origin story: Maya was a line cook at Odd Duck, Priya was a supply-chain analyst at Dell. They couldn't find a cafe in Austin that did both coffee and brunch seriously, so they opened one.
- Previous career: Maya — line cook for 8 years; Priya — corporate analyst for 5 years, Q-grader certified on the side
- Motivation: They grew up in a household where brunch was the family religion. Their mom ran a small catering business from their home in Houston.
- Early challenge: Opening week, the espresso machine broke on day 3. Priya sourced a loaner from a friend's roastery in Dallas and drove 4 hours round-trip to pick it up at 2am.
- Validation moment: Three months in, a regular named James started coming every single morning at 7:05am. He told Priya: "I drove past 4 coffee shops to get here. Don't change anything."
- Current pride: The team is now 11 people, all paid above Austin living wage. The Saturday brunch service has a 4-day waitlist.
- Personal detail: Maya has a tattoo of a whisk on her forearm. Priya collects vintage espresso cups — there are 47 on the shelf behind the bar, all from estate sales.
- Tone: warm, lightly literary, not sentimental

[... output requirements identical to template ...]
```

---

## 3. AI Output (Bloom & Brew Cafe About Page)

## Two Sisters, One Tuesday Roast

*A family brunch ritual that grew into a East Austin corner.*

---

It was a Tuesday in February 2022, the espresso machine was 36 hours old, and Priya was on her hands and knees under the counter trying to figure out why the pressure gauge wouldn't hold. Maya, flour on her apron from the morning's banana bread, was holding a flashlight and reading the manual out loud in a Spanish accent for reasons neither of them could explain. They had $4,200 left in the business account. They were, by any reasonable measure, in trouble. They were also, by any reasonable measure, exactly where they wanted to be.

---

Maya spent eight years on the line at Odd Duck, the farm-to-table institution on South Lamar. She could butcher a hog and plate a tasting menu in the same shift. Priya spent five years in supply-chain analytics at Dell, a job that paid well and made her miserable in the specific way that corporate jobs make creative people miserable. She got her Q-grader certification on weekends — the coffee equivalent of a master sommelier — because she didn't know what else to do with the obsession.

The idea arrived in their mother's kitchen in Houston, over the kind of brunch that takes four hours and ends in arguments about politics. Their mom ran a small catering business from that kitchen for 22 years. The sisters knew brunch in their bones. What they couldn't find, after a decade in Austin, was a cafe that took coffee seriously AND took brunch seriously — not one or the other. They started looking at leases the next month.

---

Year one was, in the founders' words, "a series of small disasters we somehow survived." The espresso machine broke on day three. Priya called a friend at a Dallas roastery at 1am, drove four hours round-trip in her Civic to pick up a loaner, and had it plumbed in by 7am for the morning rush. They kept that loaner for six weeks while the original was repaired — twice.

The moment it clicked wasn't a press feature or a viral post. It was a regular named James, a software engineer who started coming every morning at 7:05am three months in. He ordered the same thing — pour-over, Ethiopian, no milk. One morning he put his cup down and said, "I drive past four coffee shops to get here. Don't change anything." They didn't.

---

Bloom & Brew Cafe is, three years later, an 11-person team roasting 90 pounds of beans every Tuesday and serving 380 brunch plates on a typical Saturday. Maya runs the kitchen, Priya runs the coffee program, and their mom's catering recipes are still on the menu — the banana bread French toast is hers, unchanged.

The sisters are most proud of two things, and growth isn't one of them. First, every person on the team makes above Austin's living wage, with health insurance after six months. Second, the Saturday brunch waitlist is now four days out — which they take as proof that doing it right matters more than doing it fast. Maya has a whisk tattooed on her forearm. Priya collects vintage espresso cups — there are 47 on the shelf behind the bar, all from Texas estate sales. The oldest is from 1953.

---

Come See Us

Pull up a chair. Bring a book, bring your dog, bring your sister. We're at 1823 South Congress, Austin, TX 78704 — open 7am to 6pm, every day. The roast happens Tuesday mornings; if you come at 8am on a Tuesday, you'll smell it before you see the door.

---

## 4. Prompt Logic Notes

**Why this prompt works:**

1. **In media res opening** — explicitly forbids "It all started when..." and "We founded...". Forces the model to open with a scene. This is the single most important constraint for authentic About pages.
2. **Specific sensory details requirement** — at least 3 sensory details forces the model to write visually, not abstractly. The loaner-espresso-machine scene with the flashlight and the Spanish accent is exactly what this constraint produces.
3. **Specific numbers requirement** — at least 2 numbers prevents vague statements like "we serve many customers". The "$4,200 left" and "47 cups" details make the page feel real.
4. **Founder's first name, third person** — "Maya and Priya" reads as a story about people. "We" reads as a corporate bio. The third-person constraint is unusual but produces far more authentic About pages.
5. **"Proud of" not about growth** — most LLM About pages default to "we're proud of our 200% growth". The constraint to write about craft or community produces far more authentic pride statements.
6. **Banned phrases list** — "journey", "passion", "committed to" are the holy trinity of corporate-bio clichés. Banning them forces genuine phrasing.

**Techniques used:**
- Narrative structure enforcement (hook → backstory → year one → today → invitation)
- Sensory writing constraint
- Specific numbers constraint
- Anti-cliché negative constraints
- Founder-voice specificity (first names, third person)

---

## 5. Iteration Notes

**v1 failure:** Initial prompt produced "Bloom & Brew Cafe was founded in 2022 by two sisters passionate about coffee and community." — every cliché in one sentence.

**Fix:** Banned the words "passionate" and "journey" and "committed to". Added explicit anti-"It all started when" constraint.

**v1 failure:** Output used "we" throughout, which read as corporate bio.

**Fix:** Added "write in third person about the founders" constraint. Output immediately read as a story being told about the sisters, not by them.

**v1 failure:** Validation moment was generic ("they got their first 5-star review").

**Fix:** Added "specific moment of validation" field with example. Output produced the James story with the exact quote — feels real because the prompt forced specificity.

**v1 failure:** "What they're proud of" section listed growth metrics ("we grew 200%").

**Fix:** Added constraint: "should NOT be about growth, should be about craft or community." Output immediately shifted to "above-living-wage team" and "4-day waitlist as proof of doing it right".

**Tweaks for other industries:**
- **Salon:** Founder often solo; emphasize training lineage (e.g., "trained at Vidal Sassoon"); sensory details about smell/texture of products
- **Dental clinic:** Founder is the dentist; emphasize why they chose this specialty; early challenge = first difficult patient case
- **Agency:** Often 2 co-founders with complementary skills (creative + ops); early challenge = first big client win or loss
