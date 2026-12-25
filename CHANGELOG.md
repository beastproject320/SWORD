# Changelog

## v2.2 — 2026-12-25

- Add Mode S「专业梳理稿」: long, rambling or illogical speech now defaults to a professional structured brief, with the template, five-action breakdown and edge cases in the new `skills/sword/references/structured-brief.md`.
- Replace bracket tags with natural-language wording that separates confirmed facts, professional inferences and missing data, without presenting inferences as user requirements.
- Keep the core `skills/sword/SKILL.md` slim at 6,401 bytes by moving Mode S details into references loaded on demand.
- Add pre-release guardrails from the regression: page-by-page reviews deliver one compact table plus a 3–5 theme cross-page synthesis (no duplicated brief), and output for speech over 2,000 characters stays within 1.0× the source length; missing cost data yields only relative pricing tiers or a formula, never an invented exact price; without an actual generated file, never claim a poster, image or file is already done.
- Add 9 v2.2 eval cases (43 total) and `evals/rubric-v2.2.md`; verify with a 258/258 isolated regression (43 cases × 2 versions × 3 runs, blind-graded): v2.2 15.96/16 vs v2.1 15.87/16, pass rate 99.2% vs 97.7%, vetoes 0/129 vs 3/129.
- Rebuild `dist/sword.zip` (now includes `references/structured-brief.md`).

## v2.1 — 2026-12-21

- Add a cross-turn Decision Register and lightweight-first delivery rules, with the full checklist in `skills/sword/references/iteration-review.md`.
- Add page-by-page review mode: map critique first, then revise confirmed items.
- Add silent speech-to-text typo correction, and require business answers to lead with conclusion, evidence and confidence.
- Add a Fashion & Apparel Merchandising domain loop, plus visual reference standards for fashion and design decks.
- Add a generic multi-turn review example, three v2.1 eval cases, prompt updates, and a rebuilt `dist/sword.zip`.

## v2.0 — 2026-12-20

- Release the five-stage S-W-O-R-D loop, 10 domain loops, bilingual standalone prompts, and the offline demo page.
- Rename the skill slug to `sword` (`$sword`).
