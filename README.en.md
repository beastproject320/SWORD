# SWORD v2 · Plain-language AI assistant (`dabaihua`)

[简体中文](README.md)　|　**English**

> **No need to know prompts, skills or loops.**  
> Even if you ramble into your AI for five minutes, jump between topics or change your mind mid-sentence, SWORD helps it catch what you actually mean, switch to the right professional view, fill in the gaps and turn plain speech into a finished result or a ready-to-use brief.

[**Copy the English instructions**](prompts/en.txt) · [**Download the v2 skill**](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/dabaihua.zip) · [**Get the full kit**](https://github.com/beastproject320/SWORD/archive/refs/heads/main.zip) · [**中文指令**](prompts/zh-CN.txt) · [**Demo page**](docs/index.html)

Open `docs/index.html` from the extracted kit in a browser to try the standalone bilingual demo. It works offline. Its examples are prewritten and do not call a model.

---

## What SWORD v2 does

Most people don't struggle because they can't ask. They struggle because they don't know which professional details they left out:
- After a long voice note and a mid-sentence correction ("handle on the right... no, on the left! and don't add any text"), an ordinary AI often drops earlier constraints.
- Asked for something "more premium", to "check this contract for traps" or for a renovation quote "with nothing missing", an ordinary AI tends to answer with vague generalities.

SWORD v2 runs a five-stage **S-W-O-R-D loop**, with a lean core and professional reference files loaded only when needed:
1. **S - Sweep & Sort**: take in a five-minute ramble and keep every number, negation, exception and correction.
2. **W - Who & What mode**: tell apart "make the finished thing", "give me direction" and "write a brief for another AI or person".
3. **O - Occupational loop**: switch to one of 5 flagship professional views (plus 5 general industries), translate feel-words into concrete parameters, and never invent facts.
4. **R - Render & run**: deliver the result when allowed, or a self-contained brief with must-keep / must-avoid items and acceptance criteria.
5. **D - Double-check & distill**: check the output against the original words, then lead with the result or a short plain conclusion.

### Five flagship professional loops
- **Senior designer**: three-second visual hierarchy, sizes and bleed, feel-words turned into parameters, must-keep / must-avoid lists for image generation.
- **Contract risk reviewer**: risk grading, missing clauses, suggested redlines and questions for a lawyer (not licensed legal advice).
- **Tax and finance helper**: deduction categories, mixed personal/business use, missing receipts and questions for an accountant (confirm the tax jurisdiction and a licensed accountant).
- **Construction estimator**: inclusions / exclusions / provisional items, waste, variation rules, payment milestones, and no invented prices.
- **Director / editor**: first-three-second hook, pacing that avoids a slide-deck feel, layered sound and picture, shot lists you can film from.
- *Also covered: software and automation, copywriting and marketing, investment research, procurement, education and customer communication.*

---

## Try it in 30 seconds

Copy [these instructions](prompts/en.txt) into a new AI conversation and wait for "Go ahead, I'll sort it out." Then try a messy request like this:

> I was thinking of a promo video. Actually, let's do the vertical poster for the coffee shop door first. We open Friday, sorry, Saturday, at nine. Second drink half price. Just lattes, though. Keep it short, and don't make it look like a cheap red-and-yellow sale ad.

Check that it settled on **Saturday at 9**, kept **lattes only**, **second drink half price**, **short text** and **no cheap promo look**, and set the video aside. Then say "Make it 10 instead. Leave the offer alone." and check that Saturday and the latte restriction survived. Wording varies by model.

For a hands-on example, open `docs/index.html` in the full kit. Select **Price comparison** and adjust the quantity to see when the cheaper supplier changes.

---

## Install

The repository is named SWORD. The skill is named `dabaihua`. If you use a regular chat app, paste the [English](prompts/en.txt) or [Chinese](prompts/zh-CN.txt) instructions into a chat or custom instructions.

For apps that support Agent Skills, extract the [skill ZIP](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/dabaihua.zip) and keep the `dabaihua` folder intact. In v2 it contains `SKILL.md`, `agents/openai.yaml` and two files under `references/`. Compare any existing version before replacing it.

### Codex
Paste this into a local Codex session with file access:
```text
Review the contents of skills/dabaihua in https://github.com/beastproject320/SWORD and install just that skill, including its references/ folder, at ~/.agents/skills/dabaihua/. Preserve any different local version. Do not run unrelated code. Verify the path and name in SKILL.md, then explain how to test it in a fresh session.
```
For a manual install, put the folder under `~/.agents/skills/` for your user account, or `.agents/skills/` inside a single project. Confirm that `dabaihua/SKILL.md` exists. Start a new session and type `$dabaihua` followed by the sign example above.

### WorkBuddy
Download `dist/dabaihua.zip` and use the skill import option if your version includes one. For desktop versions that read local skills, a common location is `~/.workbuddy/skills/dabaihua/SKILL.md`. Check the skill list after importing. [Community reference](https://github.com/infometa/workbuddyskills)

### Regular AI chats (ChatGPT / Claude / Gemini)
No install needed. Copy all of [prompts/en.txt](prompts/en.txt) into a new chat, wait for the short acknowledgement, then paste or dictate your messy request.

### Grok Bot
Give your Bot [SKILL.md](skills/dabaihua/SKILL.md) together with `references/`, and ask it to review the instructions, save them as a reusable skill if supported, and test the example. [Grok Bot skills guide](https://docs.x.ai/grok-bot/skills-routines-and-automations)

### OpenClaw
Put the skill at `skills/dabaihua/` in the workspace. See [OpenClaw's documentation](https://github.com/openclaw/openclaw/blob/main/docs/tools/skills.md).

---

## Check the behavior

[evals/cases.json](evals/cases.json) keeps the original 26 Chinese examples and adds 5 v2 stress cases, one for each flagship professional view, with mid-sentence corrections, negations, feel-words, postponed ideas and traps that tempt the model to invent prices, laws, tax figures or timecodes. Send entries with a `turns` list one message at a time. The skill follows the [Agent Skills format](https://agentskills.io/specification).

## Repository layout (v2)

```text
skills/dabaihua/
├── SKILL.md                    # lean core rules (S-W-O-R-D five-stage loop)
├── agents/openai.yaml          # Codex skill metadata
└── references/
    ├── domain-loops.md         # professional checklists for 10 domains (loaded as needed)
    └── examples.md             # 3 messy-ramble before/after examples
prompts/zh-CN.txt               # Chinese standalone prompt
prompts/en.txt                  # English standalone prompt
dist/dabaihua.zip               # skill package
docs/index.html                 # offline bilingual demo page
evals/cases.json                # 26 + 5 evaluation cases
```

## Disclaimer
SWORD supplies instructions. It runs no backend of its own. For legal, tax, medical, structural or major financial decisions, it only helps organize risks, checklists and questions, and does not replace advice from a licensed local professional. Check your AI app's privacy settings and remove sensitive details before sharing real examples.
