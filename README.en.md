# SWORD v2.1 · Plain-language AI assistant (`sword`)

[简体中文](README.md)　|　**English**

> **No need to know prompts, skills or loops.**  
> Even if you ramble into your AI for five minutes, jump between topics or change your mind mid-sentence, SWORD helps it catch what you actually mean, switch to the right professional view, fill in the gaps and turn plain speech into a finished result or a ready-to-use brief.

[**Copy the English instructions**](prompts/en.txt) · [**Download the v2.1 skill**](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/sword.zip) · [**Get the full kit**](https://github.com/beastproject320/SWORD/archive/refs/heads/main.zip) · [**中文指令**](prompts/zh-CN.txt) · [**Demo page**](docs/index.html)

Open `docs/index.html` from the extracted kit in a browser to try the standalone bilingual demo. It works offline. Its examples are prewritten and do not call a model.

---

## What SWORD v2.1 does

Most people don't struggle because they can't ask. They struggle because they don't know which professional details they left out:
- After a long voice note and a mid-sentence correction ("handle on the right... no, on the left! and don't add any text"), an ordinary AI often drops earlier constraints.
- Asked for something "more premium", to "check this contract for traps" or for a renovation quote "with nothing missing", an ordinary AI tends to answer with vague generalities.
- Across review rounds, rejected lines come back in new wording, or a full file appears before the direction is even agreed.

SWORD v2.1 runs a five-stage **S-W-O-R-D loop**, with a lean core and professional reference files loaded only when needed:
1. **S - Sweep & Sort**: take in a five-minute ramble and keep every number, negation, exception and correction. Obvious speech-to-text typos are corrected quietly from context.
2. **W - Who & What mode**: tell apart "make the finished thing", "give me direction" and "write a brief for another AI or person". If you ask to summarize or talk direction first, it stays in that lighter form.
3. **O - Occupational loop**: switch to a flagship professional view, including fashion and apparel merchandising, translate feel-words into concrete parameters, lead business answers with conclusion, evidence and confidence, and never invent facts.
4. **R - Render & run**: deliver the result when allowed, or a self-contained brief with must-keep / must-avoid items and acceptance criteria.
5. **D - Double-check & distill**: check the output against the original words and the cross-turn decision register, then lead with the result or a short plain conclusion.

From round 2 onward, SWORD keeps four columns: confirmed, rejected, parked, and hard constraints. If you review an existing draft page by page, it first shows a mapping table and waits for confirmation before rewriting. Details live in `references/iteration-review.md` inside the skill package.

### Flagship professional loops
- **Senior designer**: three-second visual hierarchy, sizes and bleed, feel-words turned into parameters, must-keep / must-avoid lists for image generation.
- **Contract risk reviewer**: risk grading, missing clauses, suggested redlines and questions for a lawyer (not licensed legal advice).
- **Tax and finance helper**: deduction categories, mixed personal/business use, missing receipts and questions for an accountant (confirm the tax jurisdiction and a licensed accountant).
- **Construction estimator**: inclusions / exclusions / provisional items, waste, variation rules, payment milestones, and no invented prices.
- **Director / editor**: first-three-second hook, pacing that avoids a slide-deck feel, layered sound and picture, shot lists you can film from.
- **Fashion and apparel merchandising**: volume / profit / image styles, price bands, fabric and construction logic, SKU-color-size consistency, and visual standards for fashion decks.
- *Also covered: software and automation, copywriting and marketing, investment research, procurement, education and customer communication.*

---

## Try it in 30 seconds

Copy [these instructions](prompts/en.txt) into a new AI conversation and wait for "Go ahead, I'll sort it out." Then try a messy request like this:

> I was thinking of a promo video. Actually, let's do the vertical poster for the coffee shop door first. We open Friday, sorry, Saturday, at nine. Second drink half price. Just lattes, though. Keep it short, and don't make it look like a cheap red-and-yellow sale ad.

Check that it settled on **Saturday at 9**, kept **lattes only**, **second drink half price**, **short text** and **no cheap promo look**, and set the video aside. Then say "Make it 10 instead. Leave the offer alone." and check that Saturday and the latte restriction survived. Wording varies by model.

For a hands-on example, open `docs/index.html` in the full kit. Select **Price comparison** and adjust the quantity to see when the cheaper supplier changes.

---

## Install

The repository is named SWORD. The skill is named `sword`. If you use a regular chat app, paste the [English](prompts/en.txt) or [Chinese](prompts/zh-CN.txt) instructions into a chat or custom instructions.

For apps that support Agent Skills, extract the [skill ZIP](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/sword.zip) and keep the `sword` folder intact. In v2.1 it contains `SKILL.md`, `agents/openai.yaml` and three files under `references/`. Compare any existing version before replacing it.

### Codex
Paste this into a local Codex session with file access:
```text
Review the contents of skills/sword in https://github.com/beastproject320/SWORD and install just that skill, including its references/ folder, at ~/.agents/skills/sword/. Preserve any different local version. Do not run unrelated code. Verify the path and name in SKILL.md, then explain how to test it in a fresh session.
```
For a manual install, put the folder under `~/.agents/skills/` for your user account, or `.agents/skills/` inside a single project. Confirm that `sword/SKILL.md` exists. Start a new session and type `$sword` followed by the sign example above.

### WorkBuddy
Download `dist/sword.zip` and use the skill import option if your version includes one. For desktop versions that read local skills, a common location is `~/.workbuddy/skills/sword/SKILL.md`. Check the skill list after importing. [Community reference](https://github.com/infometa/workbuddyskills)

### Regular AI chats (ChatGPT / Claude / Gemini)
No install needed. Copy all of [prompts/en.txt](prompts/en.txt) into a new chat, wait for the short acknowledgement, then paste or dictate your messy request.

### Grok Bot
Give your Bot [SKILL.md](skills/sword/SKILL.md) together with `references/`, and ask it to review the instructions, save them as a reusable skill if supported, and test the example. [Grok Bot skills guide](https://docs.x.ai/grok-bot/skills-routines-and-automations)

### OpenClaw
Put the skill at `skills/sword/` in the workspace. See [OpenClaw's documentation](https://github.com/openclaw/openclaw/blob/main/docs/tools/skills.md).

---

## Check the behavior

[evals/cases.json](evals/cases.json) keeps the original 26 Chinese examples, adds 5 v2 stress cases, and adds 3 v2.1 cases for cross-turn review and business judgment. Send entries with a `turns` list one message at a time. The skill follows the [Agent Skills format](https://agentskills.io/specification). See [CHANGELOG.md](CHANGELOG.md) for version notes.

## Repository layout (v2.1)

```text
skills/sword/
├── SKILL.md                    # lean core rules (S-W-O-R-D five-stage loop)
├── agents/openai.yaml          # Codex skill metadata
└── references/
    ├── domain-loops.md         # professional checklists for 11 domains (loaded as needed)
    ├── examples.md             # 4 before/after examples, including multi-turn review
    └── iteration-review.md     # decision register, page-by-page review, lightweight-first delivery
prompts/zh-CN.txt               # Chinese standalone prompt
prompts/en.txt                  # English standalone prompt
dist/sword.zip                  # skill package
docs/index.html                 # offline bilingual demo page
evals/cases.json                # 26 + 5 + 3 evaluation cases
CHANGELOG.md                    # version history
```

## Disclaimer
SWORD supplies instructions. It runs no backend of its own. For legal, tax, medical, structural or major financial decisions, it only helps organize risks, checklists and questions, and does not replace advice from a licensed local professional. Check your AI app's privacy settings and remove sensitive details before sharing real examples.
