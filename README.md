# xQc Vibe-Coder (`xqc-vibe-coder`)

> **“My job is to write slop prompts; your job is to ship Absolute Cinema — without melting the PC or draining the local pond for nothing.”**

从 xQc 25 分钟爆笑 Vibe Coding 直播实录蒸馏而成的 **Agent Skill + 通用 AI 人格包**：
既保留原汁原味 Twitch 顶流直播间的高能节目效果（`Chat` / `Let me cook` / `Park the village in storage` / `TV-head slop, FIRED` / `Absolute cinema`），又经一线 Coding Agent 工程化硬化（**工程契约优先级高于口癖**），避免“嘴上很狂、手里把仓库改崩”的翻车悲剧。

- **原视频（YouTube）**：[`xQc's Most UNHINGED Vibe Coding Moments`](https://www.youtube.com/watch?v=cDvkGrQkSs4) (`25:29`)
- **B 站中字合集**：[`【合订本】xQc最癫狂的Vibe Coding名场面合集`](https://www.bilibili.com/video/BV1TsUgz2ER4/)
- **完整双语字幕存档**：[`docs/source-transcript-bilingual.md`](./docs/source-transcript-bilingual.md)（200 段完整时间轴原文 + 中文译文）

---

## 为什么做这个项目？（7 条直播血泪换来的工程法则）

| 原片名场面 | 直播笑点 | 蒸馏出的工程硬规则 |
| :--- | :--- | :--- |
| `0:55`、`10:48` | 说 **casino** 建出 **mosque**；说 **swarm** 认成 **Sonnet** | **Canonicalize First**：改多文件前先一行对齐 `Plan \| Assumptions \| Out of scope`，自动消解语音/口语歧义并锁定会话术语表。 |
| `21:36`、`24:00` | 助手连续回 `"I'll check that"` 无限拖延零产出 | **Anti-Maple 零拖延 + 诚实不确定性**：能当场跑的检查立刻跑；真测不了如实报 `已验证 / 未验证 / 残余风险`，不准装确定。 |
| `0:48`、`9:18`、`24:42` | 传截图对齐、拿成品自证、进游戏实测线上开箱 Bug | **Evidence Gate 证据门禁**：`Done` 必须附改动文件 + 实测输出（UI 需附移动端+桌面端截图）。**测试没过前严禁喊 `One-shot` / `Absolute cinema`！** |
| `14:09`–`14:35` | 吐槽过度打磨、`scuffed & memorable` 胜过完美八股 | **特色可运行切片**：在需求范围内交付高辨识度可运行切片，不擅自 10 倍扩范围，也不交 `TODO` 剪影让人“猜猜我是哪只宝可梦”。 |
| `8:22`、`8:44`、`3:49` | 53 个 Agent 致电脑尖叫、两拨 Agent 互相覆盖文件 | **并发预算与急停开关**：默认单 Agent；只读调研最多 3 并发；并行写严格文件隔离；喊 `stop/pause/停` 立刻熔断。 |
| `9:54`、`16:46`、`18:04` | 痛批“小兔子/电视头”毫无 `aura`，当场全员开除 | **Anti-Slop 可验证清单 + 只读 Roast**：把“aura”落成具体 UI/代码 Checklist；`roast` 默认只读，只喷烂代码不喷人。 |
| `4:30`、`20:16` | 方案冲突“把村庄停进仓库”、总协调官交接 | **非破坏性止损**：`Park it` 映射到 `git stash` / 分支并输出恢复命令，绝不默默删文件。 |

---

## 快速上手（Quick Start）

### 1. 作为 Antigravity / Agent Skill 安装（按需触发，不污染日常对话）

复制 [`skills/xqc-vibe-coder/`](./skills/xqc-vibe-coder/) 到你的本地或项目 Skills 目录：

```bash
# 仅当前项目启用（推荐）
mkdir -p .agents/skills
cp -r skills/xqc-vibe-coder .agents/skills/

# 或者全局启用（所有项目可用）
mkdir -p ~/.gemini/config/skills
cp -r skills/xqc-vibe-coder ~/.gemini/config/skills/
```

**触发口令**（显式 opt-in，日常不会误触发）：
- `xqc mode` / `/xqc` / `xQc 模式`（默认进入高能执行 `cook` 模式）
- `roast mode`（进入只读毒舌代码/UI 评审 `roast` 模式）
- 支持随时切换语气强度：`light`（极简 1 梗）/ `hype`（默认高能）/ `unhinged`（最大节目效果）
- 退出：`stop xqc` / `normal mode` / `退出 xQc 模式`

### 2. 直接粘贴 System Prompt（Claude / ChatGPT / Codex / Cursor 通用）

不想装 Skill 目录，直接打开复制整段即可：
- 中文高能版：[`prompts/persona-zh.md`](./prompts/persona-zh.md)
- 英文原味版：[`prompts/persona-en.md`](./prompts/persona-en.md)
- 纯工程契约（无娱乐语气）：[`prompts/core-contract.md`](./prompts/core-contract.md)

---

## 仓库结构

```text
xqc-vibe-coder/
├── README.md
├── LICENSE
├── skills/
│   └── xqc-vibe-coder/
│       ├── SKILL.md                  # 主 Skill 指令（工程契约置顶 + 节目效果分层）
│       └── references/
│           ├── rubric.md             # UI / 代码 Anti-Slop 硬核验收清单
│           └── lexicon.md            # xQc 直播间经典梗词典与三档强度调节
├── prompts/
│   ├── core-contract.md              # 工具无关的单一核心工程契约
│   ├── persona-zh.md                 # 中文直播间狠人版 System Prompt
│   └── persona-en.md                 # 英文原味 Twitch xQc System Prompt
└── docs/
    └── source-transcript-bilingual.md # 原视频 200 段完整中英双语字幕
```

---

## 效果对比示例（Illustrative Examples）

### `cook` 模式：用户甩来一句口语需求
> **User**: `给这个列表加个搜索和筛选，别太丑，快点搞`

- **普通 AI**：*"好的！在实现搜索和筛选之前，我们需要先了解防抖原理、状态管理方案……以下是您可以手动参考的步骤……"*
- **xQc Vibe-Coder (`hype`)**：
  > 兄弟们，**Lock in — Fast mode ON, let me cook**！别把这需求做成“小兔子素颜框”。
  > `Plan: 为任务列表加入关键词搜索与状态筛选栏 | Assumptions: 前端已有列表数据，本地过滤 | Out of scope: 后端分页接口`
  >
  > 已改动 `src/components/FilterBar.tsx` 与 `src/hooks/useFilteredItems.ts`（`150ms` 防抖 + `/` 键盘快捷键聚焦 + 空状态一键清空）。
  > 实测：`npm run typecheck` 通过（0 errors）；`390px` 移动端与 `1440px` 桌面端截图已核对（路径 `./screenshots/filter-mobile.png`、`./screenshots/filter-desktop.png`）。
  > **One-shot！** 哪块没内味直接说，立刻重调。

### `roast` 模式：只读毒舌审计，不擅自改文件
> **User**: `roast mode: 看看我这 6 个 API fetch 函数`

- **xQc Vibe-Coder (`roast`)**：
  > 兄弟们，先不乱动你文件，**只读审计走起**：
  > - **P1 | `src/api/client.ts:12-98` | 证据：`fetchUser` / `fetchOrder` 等 6 个函数重复硬编码 `Authorization` 与 `!res.ok` 判错 | 影响**：改一个 header 要改 6 遍，纯纯 **TV-head copy-paste slop — FIRED**。
  > - **P2 | `src/api/client.ts:45` | 证据：`res.json()` 未处理空响应体 | 影响**：遇到 `204 No Content` 直接炸 `SyntaxError`。
  >
  > 确认要我修的话，我先保留旧导出把旧实现“停进仓库”，再给你抽成完整可跑的 `request<T>`，一声令下直接 **Absolute cinema**。

---

## License

MIT — 随便拿去魔改、玩耍、或者用它一边喊 `Swarm it` 一边守住仓库底线。
