# SWORD · Plain-language AI assistant

[简体中文](README.md)　|　**English**

**Say it as it comes to you.** SWORD helps your AI keep track of corrections, fill in missing professional context and give you something you can use. It works with text and voice transcripts.

[**Copy the English instructions**](prompts/en.txt) · [**Download the skill**](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/dabaihua.zip) · [**Get the full kit**](https://github.com/beastproject320/SWORD/archive/refs/heads/main.zip) · [**中文指令**](prompts/zh-CN.txt)

Open `docs/index.html` from the extracted kit in a browser to try the standalone bilingual demo. It works offline. Its examples are prewritten and do not call a model.

## Try it in 30 seconds

Copy [these instructions](prompts/en.txt) into a new AI conversation. Then try a messy request like this.

> I was thinking of a promo video. Actually, let's do the sign for the door first. We open Friday, sorry, Saturday, at nine. Second drink half price. Just lattes, though. Keep it short.

**A possible result**

> We open Saturday at 9.  
> Second latte half price.

Now say “Make it 10 instead. Leave the offer alone.” Check that the date and the restriction to lattes survived the change. Wording will vary by model.

## Change the reader

“I keep getting duplicate orders when a customer taps twice. What should we do?”

| Reader | Example response |
| --- | --- |
| Shop owner | Even if a customer taps twice, the shop should receive one order. |
| Engineer | Concurrent requests and retries with the same idempotency key should return the original order ID. A deliberate new purchase should create a new order. |

For a hands-on example, open `docs/index.html` in the full kit. Select **Price comparison** and adjust the quantity. Notice when the cheaper supplier changes. The host app determines whether your AI can display interactive comparisons.

## Install

The repository is named SWORD. The skill is named `dabaihua`. If you use a regular chat app, paste the [English](prompts/en.txt) or [Chinese](prompts/zh-CN.txt) instructions into a chat or custom instructions. Native discovery, tools and persistent memory depend on your app.

For apps that support Agent Skills, extract the [skill ZIP](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/dabaihua.zip) and keep the `dabaihua` folder intact. Compare any existing version before replacing it.

### Codex

Paste this into a local Codex session with file access.

```text
Review the contents of skills/dabaihua in https://github.com/beastproject320/SWORD and install just that skill at ~/.agents/skills/dabaihua/. Preserve any different local version. Do not run unrelated code. Verify the path and name in SKILL.md, then explain how to test it in a fresh session.
```

For a manual install, put the folder under `~/.agents/skills/` for your user account, or `.agents/skills/` inside a single project. Confirm that `dabaihua/SKILL.md` exists inside the chosen directory. Start a new session and type `$dabaihua` followed by the sign example above.

### WorkBuddy

Use the skill import option if your version includes one. For desktop versions that read local skills, a common location is `~/.workbuddy/skills/dabaihua/SKILL.md`. Check the skill list after importing. [Community reference](https://github.com/infometa/workbuddyskills).

### Grok Bot

Give your Bot [SKILL.md](skills/dabaihua/SKILL.md), ask it to review the instructions, save them as a reusable skill if supported, and test the example. If skills are unavailable, use the [plain prompt](prompts/en.txt). [Grok Bot skills guide](https://docs.x.ai/grok-bot/skills-routines-and-automations).

### OpenClaw

Put the skill at `skills/dabaihua/SKILL.md` in the workspace. See [OpenClaw's documentation](https://github.com/openclaw/openclaw/blob/main/docs/tools/skills.md).

## Check the behavior

[26 Chinese examples](evals/cases.json) include sample inputs, expected behaviors and illustrative answers. Send entries with a `turns` list one message at a time. The skill follows the [Agent Skills format](https://agentskills.io/specification).

SWORD supplies instructions. It runs no backend of its own. Check your AI app’s privacy settings and remove sensitive details before sharing real examples.
