# Task 1 — AI Website Copy Generator for Local Businesses

**Track:** Future Interns — Prompt Engineering (PE)
**Folder:** `FUTURE_PE_01/` (per naming convention `FUTURE_PE_TaskNumber`)

---

## Task Brief

Generate a complete AI-generated website copy set (Homepage + Services + CTA content) created using structured prompts, documented with prompt logic and outputs, in a public GitHub repository.

## What's in this folder

```
FUTURE_PE_01/
├── README.md                       ← you are here
├── prompt_logic.md                 ← design rationale for all 6 prompts
├── prompts/                        ← 6 reusable prompt templates
│   ├── 01_homepage_copy.md
│   ├── 02_service_page.md
│   ├── 03_cta_sections.md
│   ├── 04_tone_adapter.md
│   ├── 05_about_page.md
│   └── 06_value_proposition.md
├── outputs/
│   ├── bloom_brew_cafe/            ← primary sample client (Austin cafe)
│   │   └── complete_website_copy.md
│   └── glow_salon_spa/             ← secondary client (Mumbai salon)
│       └── complete_website_copy.md
└── Task1_Website_Copy_Generator.pdf
```

## Prompt System Overview

6 reusable prompts, each producing one website asset:

| Prompt | Asset | Conversion Role |
|--------|-------|-----------------|
| 01 | Homepage Copy (6 sections) | Top-of-funnel: introduce, trust, drive first action |
| 02 | Service Page (7 sections) | Mid-funnel: rank for keyword, overcome objections |
| 03 | CTA Kit (5 intent-staged) | Conversion: match CTA to scroll depth |
| 04 | Tone Adapter (4 industries) | Cross-industry generalization |
| 05 | About Page (6 sections) | Trust: founder narrative |
| 06 | Value Proposition (5 versions) | Positioning: clear answer to "who/what/why" |

Each prompt file contains: reusable template + filled version + AI output + prompt logic notes + iteration notes.

## Sample Clients

**Primary:** Bloom & Brew Cafe — specialty coffee + brunch cafe in East Austin, TX
**Secondary:** Glow Salon & Spa — premium hair & skincare salon in Bandra West, Mumbai

The same prompt system produced authentically different copy for both businesses — proving the prompts are true templates, not single-business generators.

## How to Reproduce / Extend

1. Open any `prompts/0X_*.md` file
2. Copy the **Reusable Template** block
3. Replace `{{placeholders}}` with your business details
4. Paste into ChatGPT / Claude / Gemini
5. Iterate using the **Iteration Notes** at the bottom of each prompt file

## Skills Gained (per task brief)

- Prompt engineering for web content ✓
- Website copywriting ✓
- Conversion-focused messaging ✓
- Client requirement understanding ✓
- AI content workflows ✓
