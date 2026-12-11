<p align="center"><img src="media/icon.png" width="112" alt="NexusTerm"></p>

<h1 align="center">NexusTerm</h1>

<p align="center"><b>一个终端，聚齐各家 AI 编程模型</b><br>One terminal, every major AI coding model</p>

<p align="center">
  <a href="https://github.com/MarkLu20/NexusTerm-dist/releases/latest"><b>下载 Windows 版 · Download for Windows</b></a>
</p>

https://github.com/user-attachments/assets/bb684d8e-8914-4d8f-a7eb-4b3721a0a56d

[中文](#中文) · [English](#english)

---

## 中文

NexusTerm 是 Windows 上的桌面终端，内置 Nexus Code（nc）。Claude、GPT、Kimi、Gemini、DeepSeek、MiniMax 都在同一个窗口里用，不用再为每家各装一个工具、各登录一次。

**聚合**
- 一个 `/model` 列出所有模型：Claude、GPT、Kimi、Gemini、DeepSeek、MiniMax，以及任何兼容 Anthropic 格式的接口。
- 同一个对话里可以换模型接着做，上下文不丢：一家先审，另一家接着改。

**账号与额度**
- 所有账号在一个页面登录：Claude、GPT、Gemini、Kimi，以及自定义接口。
- 侧栏实时显示 5 小时、本周、本月还剩多少；一个号用完，自动换下一个。

**多会话**
- 会话按项目分组：置顶、运行中、已关闭，一目了然；点一下就恢复，并排分屏同时开工。
- 会话之间可以直接对话：左边的会话把活儿交给右边，右边做完回信；跨项目也一样，不用你来回转述。
- Messages：你说过的话、成员的审查结论、别的会话的来信列在一起，回车直接跳到那一条。

**多智能体（成员）**
- 审查、协助、协作三种成员，每个成员用自己的模型。
- 右键把审查官加进会话，之后每次改动自动送审；不通过就补上，再审一遍。

**做梦（记忆整理）**
- 攒够 5 个会话后，nc 在后台把它们回顾一遍，把反复出现的约定合并成长期记忆。

**省 token**
- 长任务总 token 比官方 Claude Code 少约 26%¹。
- 后台会话记忆默认关闭，每个长任务省下约 236 万 token²。
- 网页摘要请求不再附带整张工具表：输入从 22,269 降到 489 token³。

**简洁好看，用得安心**
- 玻璃质感，深浅主题一键切换，中英双语；nc 的菜单也是同一套设计。
- 每条回复都标出是哪个模型答的，被换了会标黄。
- 不发遥测：崩溃报告和事件统计都关掉。
- 只安装验签通过的新版本，启动后自动检查更新。

**Windows 小贴士**：nc 内存占用突然变大，多半是 Windows Defender 在实时扫描。可以把 `%LOCALAPPDATA%\NexusTerm` 加入 Defender 排除项，或关闭实时保护（请自行权衡安全风险）。本机实测：排除后空闲内存约 270 MiB，未排除时 3 次里有 2 次升到 712–744 MiB⁴。

<sub>¹ 2026-11-30 实测（当时的 nc 版本）：同一长任务，Haiku 5.5，同批次各 3 次的均值，会话记忆关闭（现为默认）；样本少，仅供参考。² 同一测试中会话记忆开启的 2 次运行里，后台请求的实测均值；现已默认关闭。³ 2026-12-06 实测，ChatGPT 账号，各 6 次的中位数。⁴ 2026-11-26 实测：同一安装包的两份副本各问候 3 次，空闲 60 秒后的内存。<br>视频中的账号、邮箱、额度和项目都是演示数据，模型回复为脚本演示。</sub>

---

## English

https://github.com/user-attachments/assets/2ff8ff03-9a4d-41f0-8e04-369cf2015cb0

NexusTerm is a desktop terminal for Windows with Nexus Code (nc) built in. Claude, GPT, Kimi, Gemini, DeepSeek and MiniMax all work in one window: no separate tool and no separate sign-in per provider.

**One place**
- One `/model` lists every model: Claude, GPT, Kimi, Gemini, DeepSeek, MiniMax, and any Anthropic-format endpoint.
- Switch models in the middle of a conversation and keep the context: one provider reviews, another picks it up.

**Accounts and quota**
- Sign in to every account on one page: Claude, GPT, Gemini, Kimi and custom endpoints.
- The sidebar shows what is left of the 5-hour, weekly and monthly windows, live; one account runs out, the next takes over.

**Many sessions**
- Sessions kept by project: pinned, running, closed, all in view; one click resumes, side by side for parallel work.
- Sessions talk to each other: one hands work to another, which replies when done, across projects too.
- Messages: your own words, members' verdicts and other sessions' letters in one list; Enter jumps to the one you pick.

**Multi-agent (members)**
- Review, assist and collaborate members, each on its own model.
- Right-click a reviewer into the session and every change goes to review; did not pass, fix it, reviewed again.

**Dreaming (memory consolidation)**
- After five sessions, nc looks back over them in the background and folds what keeps coming up into lasting memory.

**Fewer tokens**
- About 26% fewer tokens on a long task than the official Claude Code¹.
- Background session memory is off by default, about 2.36M tokens saved per long task².
- A web page summary request no longer carries the whole tool table: 22,269 → 489 input tokens³.

**Simple, good-looking, trustworthy**
- Glass look, dark and light in one click, Chinese and English; nc's menus drawn in the same design.
- Every reply names the model that answered it; a swap is flagged.
- No telemetry: crash reports and event analytics are off.
- Only a verified, signed release is installed; updates are checked automatically.

**Windows tip**: if nc's memory suddenly jumps, Windows Defender scanning it is the usual cause. Add `%LOCALAPPDATA%\NexusTerm` to Defender's exclusions, or turn real-time protection off (weigh the security cost first). Measured on one machine: about 270 MiB idle when excluded; 712–744 MiB in 2 of 3 runs when not⁴.

<sub>¹ Measured 2026-11-30 (nc as it was then): one long task, Haiku 5.5, mean of 3 runs each in one batch, session memory off (now the default); a small sample, indicative only. ² Mean of the background requests in the 2 runs of the same test with session memory on; it is now off by default. ³ Measured 2026-12-06 on a ChatGPT account, median of 6 runs each. ⁴ Measured 2026-11-26: two copies of one package, three greetings each, memory after 60 s idle.<br>Accounts, emails, quotas and projects in the video are demo data; model replies are scripted.</sub>
