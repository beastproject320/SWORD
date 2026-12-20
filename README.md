# SWORD · 大白话翻译器

**简体中文**　|　[English](README.en.md)

**想到哪儿就说到哪儿。** 你负责讲想法，SWORD 帮 AI 分清重点、听懂改口，先交付一版能直接用的结果。

[**复制中文指令**](prompts/zh-CN.txt)　·　[**下载技能包**](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/dabaihua.zip)　·　[**含示例的完整包**](https://github.com/beastproject320/SWORD/archive/refs/heads/main.zip)　·　[**English prompt**](prompts/en.txt)

完整包内的 `docs/index.html` 是独立中英双语演示页。解压后用浏览器打开，能切换场景、复制指令或下载技能包，无需联网。

## 先试 30 秒

打开 [中文指令](prompts/zh-CN.txt)，复制全文到常用 AI 的新对话，等它回复“你说，我来理”。再把下面这段发给它。

> 我想拍视频，等下，先弄贴在店门上的。周五，哎不对，周六。九点开门。第二杯半价，只限拿铁。别整太多字。

**参考结果**

> 周六九点，开门见！  
> 拿铁第二杯半价

接着说“改成十点，其他不动”。检查它有没有保留周六、拿铁和第二杯半价。不同模型用词可能不同。

## 同一件事，换个读者

“顾客点两下就重复下单，这个怎么改？”

| 交给谁 | SWORD 的参考回答 |
| --- | --- |
| 给店主讲清效果 | 顾客连按两次，店里也只收到一张订单。 |
| 给开发写验收条件 | 同一提交并发或超时重试都只创建一单并返回同一订单号。主动再下单应生成新订单。 |

**想看交互效果？** 下载[完整包](https://github.com/beastproject320/SWORD/archive/refs/heads/main.zip)并解压，用浏览器打开 `examples/quotes.html`，拖动件数看看两家报价什么时候反转。示例可离线运行，不需要账号。实际回答能否显示交互图取决于使用的应用。

## 怎么安装

SWORD 是仓库名，技能名是 `dabaihua`。只想聊天时，直接复制 [中文](prompts/zh-CN.txt) 或 [英文](prompts/en.txt) 指令即可。想让支持技能的应用重复使用，再下载[技能包](https://github.com/beastproject320/SWORD/raw/refs/heads/main/dist/dabaihua.zip)，解压得到 `dabaihua` 文件夹。已有同名文件时先比较，避免覆盖自己的版本。

### Codex

在有文件访问权限的本地 Codex 会话中粘贴以下内容。

```text
请从 https://github.com/beastproject320/SWORD 检查 skills/dabaihua 下的文件，仅安装这个技能到我的 ~/.agents/skills/dabaihua/。保留已有的不同版本，不运行无关代码。安装后核对 SKILL.md 的名称和路径，告诉我如何验证。
```

也可以手动把解压出的文件夹放进 `~/.agents/skills/`。个人安装后的文件应为 `~/.agents/skills/dabaihua/SKILL.md`。只在一个项目使用时放到项目的 `.agents/skills/` 下。新开会话，输入 `$dabaihua` 后试用上面的门贴例子。

### 腾讯 WorkBuddy

优先使用当前版本的技能导入功能，选择含 SKILL.md 的 dabaihua 目录。如支持本地个人技能，常见路径为 ~/.workbuddy/skills/dabaihua/SKILL.md。随后在技能列表核对并试一句。不同版本和团队权限可能不同。[社区导入示例](https://github.com/infometa/workbuddyskills)

### Grok Bot

将 skills/dabaihua/SKILL.md 交给自己的 Bot，说明“请先检查这份规则，把它保存为可重复使用的 dabaihua 技能，并用店门告示的例子试一次”。若该版本仅接受技能正文，使用 [通用指令](prompts/zh-CN.txt)。是否能长期保存取决于 Bot 版本和权限。[Grok Bot 技能说明](https://docs.x.ai/grok-bot/skills-routines-and-automations)

### 其他聊天模型

把 [中文指令](prompts/zh-CN.txt) 或 [English instructions](prompts/en.txt) 粘贴到新对话或自定义指令。支持指令的聊天模型可按此试用。是否能自动触发、访问工具、展示交互或跨会话记住规则由应用决定。

OpenClaw 可使用工作区的 skills/dabaihua/SKILL.md。具体以 [OpenClaw 文档](https://github.com/openclaw/openclaw/blob/main/docs/tools/skills.md) 为准。

## 验证效果

[26 组口语案例](evals/cases.json) 提供输入、检查点和参考答案。带有 `turns` 的案例按顺序发送。格式参考 [Agent Skills](https://agentskills.io/specification)。

本项目只提供指令、示例和检查材料。没有后台服务。注意所用应用的数据处理政策，避免将客户资料上传到不合适的环境。
