# AI Agent 技能目录｜AI Agent Skills Directory

A directory of practical agent skills for research, writing, product planning, and task orchestration. Install standalone skills with `npx skills`, or use the AgentOps Playbook for the complete workspace.

这套 skill 是我平时拿来干活的：查资料、做选择、写东西、做产品，再把长任务和多台电脑安排起来。原来给一个具体问题写的招数，也可以拿去解决别的同类问题，各仓 README 里都有具体用法。

独立发布的 skill 各有一个仓库，仓库根目录就是 `SKILL.md`（turn-guard 例外：它是一组粘进 `settings.json` 的配置）。这里不放任何 skill 正文，只列出我还在维护的那些，挑你要的装。

## 从任务选入口

- 想改一段文字，可以用 [de-ai-taste](https://github.com/ruodou233/de-ai-taste) 先标出原句，再决定怎么改。
- 想买一件不熟悉的设备，可以先让 [community-buzz](https://github.com/ruodou233/community-buzz) 找到真实使用者的反馈，再把原始链接、预算和硬条件交给 [smart-buyer](https://github.com/ruodou233/smart-buyer) 比较候选。
- 搭建[完整 AgentOps 工作台](https://github.com/ruodou233/agentops-playbook)，接入共享偏好、跨客户端派工、会审、日审和交付检查。[工作台技能目录](https://github.com/ruodou233/agentops-playbook/tree/main/skills)列出了随仓提供的入口和依赖。

## 安装

以下命令需要 Node.js 22.20 或更高版本。斜杠后填 GitHub 仓库名。例如安装 `handoff` 后，用 `/jiaojie` 调用。`turn-guard` 按仓库说明配置。

```bash
npx skills add ruodou233/<仓库名> -g
```

用的是 [vercel-labs/skills](https://github.com/vercel-labs/skills)（`npx skills`）：

- `-g` 是装到用户目录，所有项目都能用；不加就只装进当前项目。
- 它会识别你电脑上装了哪些 Agent，让你选装到哪几个。Claude Code 装在 `~/.claude/skills/`，Codex 装在 `~/.agents/skills/`。只装给其中一个，加 `-a claude-code` 或 `-a codex`；不想被提问，再加 `-y`。
- 先看看仓库里有什么、不安装：`npx skills add ruodou233/<仓库名> --list`。
- 更新：`npx skills update`（全部更新）；只想检查有没有新版：`npx skills check`。想固定在某个 tag，写成 `ruodou233/<仓库名>@<tag>`。
- 命令行工具默认收集匿名使用数据。`DISABLE_TELEMETRY=1` 同时关闭遥测和安全审计请求，详见[工具说明](https://github.com/vercel-labs/skills#telemetry)。

不用 Node 也行：`git clone https://github.com/ruodou233/<仓库名>.git ~/.claude/skills/<skill 名>`（Codex 放 `~/.agents/skills/`）；`<skill 名>` 取仓库里 `SKILL.md` 的 `name`，多数与仓库名一致，`claude-cache-keepalive` 是 `cache-keepalive`，`sound-skill` 是 `sound`，`handoff` 是 `jiaojie`。

按需装，别一次全装：每个装上的 skill 都会占一点上下文。

## Skill 目录

### 调研和选型

| Skill | 介绍 | 安装 |
|---|---|---|
| [domain-explorer](https://github.com/ruodou233/domain-explorer) | 速通陌生领域：沿历史、竞争路线、专家争议和实践经验四条线研究，帮你看懂来龙去脉和该往哪学。<br>Get up to speed on a new topic through its history, competing approaches, expert debates, and practical experience. | `npx skills add ruodou233/domain-explorer -g` |
| [smart-buyer](https://github.com/ruodou233/smart-buyer) | AI 推荐了一堆，到底该选哪个还是没弄明白？聪明买手帮你把商品、软件、服务和技术方案研究明白再选。<br>Research and compare products, software, services, and technical options using buying criteria, verified costs, and real user feedback. | `npx skills add ruodou233/smart-buyer -g` |
| [community-buzz](https://github.com/ruodou233/community-buzz) | 最近大家在说什么？给一个话题、产品、人物或事件，跨中英文社区看热度怎么变、在争什么，附原帖和计数。<br>See what communities are saying lately about a topic, product, person, or event, with trend, key threads, and debates. | `npx skills add ruodou233/community-buzz -g` |
| [wisdom-roundtable](https://github.com/ruodou233/wisdom-roundtable) | 大事拿不定？按你的问题现排一桌：承担后果的人、内行、外部视角、事前验尸，各自独立看完再把分歧和盲区摆出来。<br>Seat a table for your decision: stakeholders, insiders, outside view, and pre-mortem analyze independently, then disagreements and blind spots surface. | `npx skills add ruodou233/wisdom-roundtable -g` |

### 把想法做出来

| Skill | 介绍 | 安装 |
|---|---|---|
| [improve-product-plan](https://github.com/ruodou233/improve-product-plan) | 把应用、个人工具、自动化或游戏想法问明白，定好第一版与验收场景，写成能交给开发的 SPEC.md。<br>Plan product requirements and MVP scope, then produce a development spec with milestones and acceptance criteria. | `npx skills add ruodou233/improve-product-plan -g` |
| [cross-review](https://github.com/ruodou233/cross-review) | AI 的活总差一点，总要你擦屁股，总打丑补丁？让另一家 AI 挑刺复查，自己把活干完整，不用你一直兜底。<br>An agent skill for independent code and design reviews across AI providers, checking correctness, complexity, and better approaches. | `npx skills add ruodou233/cross-review -g` |
| [craft-frontend-ppt](https://github.com/ruodou233/craft-frontend-ppt) | 让网页成为舞台：把讲稿做成在浏览器里讲的演讲，零依赖翻页底座、按内容选择动效、离线演讲者窗与排练计时。<br>Web talks in the browser: zero-dependency slide stage, optional motion, offline presenter window and rehearsal timing. | `npx skills add ruodou233/craft-frontend-ppt -g` |

### 处理资料和写作

| Skill | 介绍 | 安装 |
|---|---|---|
| [audio-transcribe](https://github.com/ruodou233/audio-transcribe) | 把普通话录音、播客、会议和视频转成文字稿或字幕，支持说话人、时间戳及已有自动稿核验。<br>Transcribe Mandarin recordings, podcasts, meetings, and videos with speaker labels, timestamps, subtitles, and transcript review. | `npx skills add ruodou233/audio-transcribe -g` |
| [de-ai-taste](https://github.com/ruodou233/de-ai-taste) | AI 写的中文一眼就能看出来？逐条找出 AI 味、给出具体修改建议，让文章、讲稿和文案读起来像你写的。<br>Review AI-written Chinese and suggest edits to remove formulaic phrasing while preserving the author's voice. | `npx skills add ruodou233/de-ai-taste -g` |
| [sound-skill](https://github.com/ruodou233/sound-skill) | 免费开源的视频声音 skill：多源音效检索、离线 BGM 合成、人声清理与闪避混音、两遍响度归一 | `npx skills add ruodou233/sound-skill -g` |

### 把大活交给 AI

| Skill | 介绍 | 安装 |
|---|---|---|
| [agent-orchestration](https://github.com/ruodou233/agent-orchestration) | 复杂任务跑到半夜，你不可能一直盯着。让 Agent 分工跑长任务和批量工作，你只管第二天早上收结果。<br>Coordinate AI agents for long-running tasks, parallel work, and overnight workflows. | `npx skills add ruodou233/agent-orchestration -g` |
| [connect-computers](https://github.com/ruodou233/connect-computers) | 把多台电脑连成一个工作网络，共用算力、调用远端 Agent，离开电脑也能接着干。<br>Set up SSH, VPN, remote desktop access, and remote AI agents across your computers for work at home and on the go. | `npx skills add ruodou233/connect-computers -g` |
| [handoff](https://github.com/ruodou233/handoff) | 对话越聊越长，压缩一次忘一点？`/jiaojie` 把任务写成只含最终方案的文件，复杂交接可先冷读补缺，你改定后，全新会话接着做。<br>Hand off an in-progress task to a fresh agent session: one status file with only the final plan, with an optional independent read for gaps, approved by you. | `npx skills add ruodou233/handoff -g` |
| [work-to-skill](https://github.com/ruodou233/work-to-skill) | 同一类活教了 AI 三遍？刚干完就让 AI 把最终做法存成 skill，留下实测参数和例外，拿不准时再请新会话试读。<br>Turn the work you just finished with an AI into a reusable skill: keep tested steps, parameters and exceptions. | `npx skills add ruodou233/work-to-skill -g` |
| [upgrade-audit](https://github.com/ruodou233/upgrade-audit) | 把对话里的偏好和踩坑经验沉淀下来，定期检查记忆与 skill，更新过时内容、清理冗余，少教 AI 几遍。<br>Review conversation history, agent memory, and skills to identify reusable lessons and propose updates to outdated instructions. | `npx skills add ruodou233/upgrade-audit -g` |
| [web-access](https://github.com/ruodou233/web-access) | 给 Agent 补上联网策略、浏览器操作和站点经验，用来查资料、读网页、找旧链接和处理网页任务。（基于 [eze-is/web-access](https://github.com/eze-is/web-access)）<br>An agent skill for web research and browser automation, including logged-in pages, dynamic content, and browser history search. | `npx skills add ruodou233/web-access -g` |
| [turn-guard](https://github.com/ruodou233/turn-guard) | Agent 老忘流程？用 Claude Code 自带的 prompt hook、`background_tasks`、`StopFailure` 和 `/goal`，把送审、收尾、报错提醒带回对话，几段配置直接粘贴。<br>Copy-paste recipes for Claude Code's built-in hooks and `/goal`. | 配置配方，按仓库 README 粘进 `settings.json` |

### 额度花在值得的地方

| Skill | 介绍 | 安装 |
|---|---|---|
| [free-token-eggs](https://github.com/ruodou233/free-token-eggs) | 免费额度找半天、领一圈，模型还不好用？帮你挑值得领的免费 AI token——太蠢的大模型不收录，吃点好的。<br>Find worthwhile free LLM API credits and AI trials, with eligibility, expiry dates, and claim links checked. | `npx skills add ruodou233/free-token-eggs -g` |
| [codex-reset-watch](https://github.com/ruodou233/codex-reset-watch) | Codex 额度哨兵：看剩余额度、消耗速度和重置信号，告诉你现在能不能猛猛蹬。<br>Track Codex usage limits, spending pace, and reset signals to plan your next tasks. | `npx skills add ruodou233/codex-reset-watch -g` |
| [claude-cache-keepalive](https://github.com/ruodou233/claude-cache-keepalive) | 缓存命中可以节省 90% token。保温值不值？先查缓存寿命、再算账、最后挑现成工具。<br>Decide whether prompt-cache keepalive pays off: check your TTL, do the math, then pick an existing tool. | `npx skills add ruodou233/claude-cache-keepalive -g` |
| [workbuddy-prompt-slim](https://github.com/ruodou233/workbuddy-prompt-slim) | 给 WorkBuddy 的内置提示词做精简，升级后比对差异再重放<br>Slim down WorkBuddy's built-in prompts and review changes before replay | `npx skills add ruodou233/workbuddy-prompt-slim -g` |

### 每天替你盯着

| Skill | 介绍 | 安装 |
|---|---|---|
| [polymarket-anomaly-watch](https://github.com/ruodou233/polymarket-anomaly-watch) | 每天醒来就有一份科技情报——市场异动、GitHub 热榜、App Store 榜单，AI 替你盯着。<br>Monitor Polymarket anomalies, GitHub trends, and App Store rankings for a daily tech briefing. | `npx skills add ruodou233/polymarket-anomaly-watch -g` |
| [zhangfen-daily](https://github.com/ruodou233/zhangfen-daily) | 涨粉榜日报：B站、抖音、小红书、快手、YouTube、X 涨粉榜与视频号热度榜作者的作品数据、文案（字幕/口播转写/正文）和热评，无头 Chrome 后台采集。<br>Daily creator-growth digest across 7 platforms. | `npx skills add ruodou233/zhangfen-daily -g` |

### 在 Mac 上把游戏玩起来

| Skill | 介绍 | 安装 |
|---|---|---|
| [mac-game-library-advisor](https://github.com/ruodou233/mac-game-library-advisor) | Mac 想玩 Windows 游戏，先别急着装兼容层：把 Steam 库过一遍，哪些原生能跑、哪些兼容层跑得动、哪些卡在反作弊，一次说清。<br>Sort a Steam library into what runs natively on a Mac, what works under a compatibility layer, and what anti-cheat blocks — then get similar-game picks. | `npx skills add ruodou233/mac-game-library-advisor -g` |


## 以前的一键安装脚本和套餐 tag

这个仓库以前是"全家桶"：用 git submodule 把各 skill 收进来，`install.sh` 按 `catalog.yml` 一键链接到 `~/.claude/skills/` 和 `~/.codex/skills/`，再按日期打套餐 tag。这些已经停用：`npx skills` 能直接从单仓安装和更新，不用再维护一份聚合层。

- 旧 tag 仍可检出：`git checkout v2026.08.31.4`（最后一个套餐），再 `git submodule update --init` 就是当时的版本组合。
- 以前用 `install.sh` 装过的：直接 `git pull` 不会删掉已经下载的 skill 目录，现有链接照常能用，只是之后不会再跟着更新。想继续收到更新，用上面的 `npx skills add` 重新装一遍，再删掉旧链接和旧 clone。

## 反馈与作者

各 skill 的问题去对应单仓提 issue / PR。也可以通过小红书「错误乱码」、微信公众号「能工智人错误乱码」、B站「若逗道人」找到作者。更多项目见[作者主页](https://github.com/ruodou233)。

## License

MIT（各 skill 以其仓库自带的 LICENSE 为准）
