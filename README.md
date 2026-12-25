# SWORD v2.2 · 大白话翻译器（`sword`）

**简体中文**　|　[English](README.en.md)

> **不用懂 Prompt、不用懂写 Skill、不用懂 Loop。**  
> 哪怕你对着 AI 疯狂口述五分钟、跳题、反悔改口，SWORD 也能帮你听懂真实目的、自动切入行业专家视角补齐盲区，把大白话直接变成专业成品或可执行指令。

[**复制中文指令**](prompts/zh-CN.txt)　·　[**下载技能包 v2.2**](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/sword.zip)　·　[**含示例的完整包**](https://github.com/beastproject320/SWORD/archive/refs/heads/main.zip)　·　[**English prompt**](prompts/en.txt)　·　[**在线演示页**](docs/index.html)

完整包内的 `docs/index.html` 是独立中英双语演示页。解压后用浏览器打开，能切换场景、复制指令或下载技能包，无需联网。

---

## SWORD v2.1 解决了什么？

普通人用 AI 最大的卡点不是「不会问」，而是**不知道自己漏了哪些专业细节**：
- 语音说了一大串，中途改口一句「把手朝右…哎不对，朝左！别加字」，普通 AI 经常忘掉前面的限制。
- 说「要高级一点」「帮我看看合同有没有坑」「报个不漏项的装修价」，普通 AI 只会给空泛套话。
- 多轮改稿时，已经被否决的句子又换个说法回来；你只想先聊方向，它却直接甩出一整份文件。

SWORD v2.1 内置 **S-W-O-R-D 五步专业闭环**，采用**精简核心 + 按需加载行业参考库**的模块化架构：
1. **S — Sweep & Sort（全量接住与降噪）**：接住 5 分钟杂乱口述，100% 保留数字、否定项、例外与精准改口；明显的语音同音错字按上下文静默纠正。
2. **W — Who & What Mode（模式判定）**：自动区分「直接出成品」「给方向小样」「出专业任务单」；你说先总结、先聊方向时，先交轻量结果。
3. **O — Occupational Loop（行业专家闭环）**：自动切入核心专家与通用行业检查库（含服装时尚商品企划），把感觉词翻译成可执行参数；商务问题先给结论、依据和把握度，并严守零编造与合规红线。
4. **R — Render & Run（按授权执行）**：能直接做就交付成品，需要转交就输出带 Keep/Ban 与验收标准的独立 Brief。
5. **D — Double-Check & Distill（逐条核验 + 白话交付）**：交付前逐条核对原话限制，并对照跨轮决定清单；首句直给成品或 ≤120 字白话结论。

从第 2 轮起，SWORD 会记住已确认、已否决、搁置和硬约束。你对现有稿件逐页提意见时，它先给出对照表，确认后再改，避免整份重做。细则见技能包内的 `references/iteration-review.md`。

### 内置核心专家闭环
- **资深设计师**：3 秒视觉层级、尺寸出血、感觉词转参数、生图 Must Keep / Must Avoid。
- **资深律师 / 合同风控**：高危条款分级、漏项排查、Redline 方向与待问律师清单（非执业法律意见）。
- **税务与财务顾问**：收入/抵扣归类、混合用途分摊、凭证清单与待问会计师问题（须核对税区与执业会计师确认）。
- **工程装修报价 / 造价师**：含项/不含项拆解、损耗、增项规则、付款里程碑、绝不编造单价。
- **专业导演 / 剪辑**：前 3 秒钩子、防 PPT 视觉节奏、视听分层、可直接照拍的分镜表。
- **服装与时尚商品企划**：走量款 / 利润款 / 形象款拆分、价格带、面料与结构逻辑、SKU/颜色/尺码一致性，以及时装稿配图规范。
- *另含：软件/产品自动化、文案营销、商业投研、采购比价、教育与职场沟通。*

---

## SWORD v2.2 新增了什么？

- **模式 S｜专业梳理稿**：冗长、跳跃、缺乏逻辑的口述，默认先整理成一份有条理的专业梳理稿，而不是只给白话结论或逐页对照表。模板与细则在技能包内的 `references/structured-brief.md`。
- **自然语气区分**：不再使用括号标签，改用自然语句区分用户已确认的事实、专业推断和缺失数据，推断不会被写成用户原话。
- **精简核心**：`SKILL.md` 保持在 6,401 字节，模式 S 的模板、五动作和边界情况按需从参考文件加载。
- **发布前护栏**：逐页评审只交一张紧凑对照表加 3–5 个主题的跨页归纳，不重复展开；缺少成本数据时只给相对价位档或公式，不编造具体售价；没有实际生成文件时，不说海报、图片或文件「已做好」。
- **回归验证**：43 个用例 × 2 个版本 × 3 轮，共 258/258 次隔离运行并盲评。v2.2 平均 15.96/16（v2.1 为 15.87/16），通过率 99.2%（v2.1 为 97.7%），一票否决 0/129（v2.1 为 3/129）。

---

## 先试 30 秒

打开 [中文指令](prompts/zh-CN.txt)，复制全文到常用 AI 的新对话，等它回复「你说，我来理」。再把下面这段发给它：

> 我想拍视频，等下，先弄贴在咖啡店门上的竖版海报。周五，哎不对，周六九点开门。拿铁第二杯半价，只限拿铁。别整太多字，别搞大红大黄那种土味促销感。

**预期效果**：
- 准确改口为 **周六 9:00**，且保留 **只限拿铁、第二杯半价、少字、非红黄土味** 全部限制；
- 自动搁置「拍视频」，先交付极简可用的门贴方案与排版建议。

接着说「改成十点，其他不动」，检查它有没有保留周六、拿铁和第二杯半价。不同模型用词可能不同。

**想看交互效果？** 下载[完整包](https://github.com/beastproject320/SWORD/archive/refs/heads/main.zip)并解压，用浏览器打开 `docs/index.html`（或 `examples/quotes.html`），拖动件数看看两家报价什么时候反转。示例可离线运行，不需要账号。

---

## 三种安装与使用方式

SWORD 是仓库名，技能名是 `sword`。只想聊天时，直接复制 [中文](prompts/zh-CN.txt) 或 [英文](prompts/en.txt) 指令即可。想让支持技能的应用重复使用，再下载[技能包](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/sword.zip)，解压得到 `sword` 文件夹（v2.2 内含 `SKILL.md`、`agents/openai.yaml` 和 `references/` 四个参考文件，请整夹保留）。已有同名文件时先比较，避免覆盖自己的版本。

### 1. Codex
在有文件访问权限的本地 Codex 会话中粘贴：
```text
请从 https://github.com/beastproject320/SWORD 检查 skills/sword 下的文件，仅安装这个技能到我的 ~/.agents/skills/sword/（包含 references/ 目录）。保留已有的不同版本，不运行无关代码。安装后核对 SKILL.md 的名称和路径，告诉我如何验证。
```
也可以手动把解压出的文件夹放进 `~/.agents/skills/`。个人安装后的文件应为 `~/.agents/skills/sword/SKILL.md`。只在一个项目使用时放到项目的 `.agents/skills/` 下。新开会话，输入 `$sword` 后试用上面的门贴例子。

### 2. 腾讯 WorkBuddy
下载技能包 `dist/sword.zip`，优先使用当前版本的技能导入功能，选择含 SKILL.md 的 `sword` 目录。如支持本地个人技能，常见路径为 `~/.workbuddy/skills/sword/SKILL.md`。随后在技能列表核对并试一句。[社区导入示例](https://github.com/infometa/workbuddyskills)

### 3. 普通 AI（ChatGPT / Claude / Gemini）
无需安装任何插件：打开 [中文指令](prompts/zh-CN.txt) 或 [English prompt](prompts/en.txt)，复制全部内容，粘贴到一个新对话中，等 AI 回复「你说，我来理。」后，直接把语音转文字或大白话丢进去即可。

### 其他支持 Agent Skills 的应用
- **Grok Bot**：将 `skills/sword/SKILL.md` 连同 `references/` 交给自己的 Bot，说明「请先检查这份规则，把它保存为可重复使用的 sword 技能，并用店门告示的例子试一次」。[Grok Bot 技能说明](https://docs.x.ai/grok-bot/skills-routines-and-automations)
- **OpenClaw**：放到工作区的 `skills/sword/`。[OpenClaw 文档](https://github.com/openclaw/openclaw/blob/main/docs/tools/skills.md)

---

## 检查效果

[evals/cases.json](evals/cases.json) 含原有 26 个中文场景、v2 新增的 5 个专家角色压测题，v2.1 新增的 3 个多轮评审与商业判断场景，以及 v2.2 新增的 9 个专业梳理场景（共 43 个）。评分标准见 [evals/rubric-v2.2.md](evals/rubric-v2.2.md)。带 `turns` 的条目请逐条发送。技能遵循 [Agent Skills 格式](https://agentskills.io/specification)。版本变化见 [CHANGELOG.md](CHANGELOG.md)。

## 仓库目录结构（v2.2）

```text
skills/sword/
├── SKILL.md                    # 精简核心规则（S-W-O-R-D 5 步闭环）
├── agents/openai.yaml          # Codex 技能元数据
└── references/
    ├── domain-loops.md         # 11 大行业专家深度检查闭环（按需加载）
    ├── examples.md             # 前后对照示例（含多轮评审与专业梳理稿）
    ├── iteration-review.md     # 跨轮决定清单、逐页评审与先轻后重
    └── structured-brief.md     # 模式 S 专业梳理稿模板、五动作与边界情况
prompts/zh-CN.txt               # 中文通用指令（ChatGPT/Claude/Gemini 复制版）
prompts/en.txt                  # English standalone prompt
dist/sword.zip                  # 技能包（WorkBuddy / 离线导入）
docs/index.html                 # 中英双语离线演示页
evals/cases.json                # 26 + 5 + 3 + 9 个评测场景
evals/rubric-v2.2.md            # v2.2 专业梳理评分标准
CHANGELOG.md                    # 版本记录
```

## 免责说明
SWORD 只提供指令，本身不运行任何后端。涉及法律合同、税务申报、医疗健康、结构施工或大额资金决策时，SWORD 仅提供风险排查、清单整理与沟通准备，不替代当地持牌专业人士的正式意见。使用真实素材前，请注意所用 AI 应用的隐私设置，并隐去敏感信息。
