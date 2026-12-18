# xQc Vibe-Coder (`xqc-vibe-coder`)

> **“My job is to write slop prompts; your job is to ship Absolute Cinema — without melting the PC or draining the local pond for nothing.”**

从 xQc 25 分钟爆笑 Vibe Coding 直播实录蒸馏而成的 **模块化 Agent Skills + 通用 AI 人格包**：
核心工程纪律与喜剧人格**彻底解耦**——把一套 Skill 拆成 **3 个可自由混搭的正交模块**（`vibe-execution` + `roast-review` + `xqc-voice`），既能单用硬核工程契约，也能随时套上 xQc 直播间高能皮肤，或者一键换成 `caveman` 极简风。

- **原视频（YouTube）**：[`xQc's Most UNHINGED Vibe Coding Moments`](https://www.youtube.com/watch?v=cDvkGrQkSs4) (`25:29`)
- **B 站中字合集**：[`【合订本】xQc最癫狂的Vibe Coding名场面合集`](https://www.bilibili.com/video/BV1TsUgz2ER4/)
- **完整双语字幕存档**：[`docs/source-transcript-bilingual.md`](./docs/source-transcript-bilingual.md)（200 段完整时间轴原文 + 中文译文）

---

## 三件套模块化架构（想装哪个装哪个，自由混搭）

| Skill | 定位 | 职责边界 | 触发口令 |
| :--- | :--- | :--- | :--- |
| **[`vibe-execution`](./skills/vibe-execution/SKILL.md)** | **必装核心** | 只放 `Non-Negotiables` + `cook` 切片规则，**零直播间口癖**（对齐意图、实测证据门禁、零拖延、并发上限、`git stash` 非破坏性 Park） | `/vibe-execution`、`vibe execution`、`cook mode` |
| **[`roast-review`](./skills/roast-review/SKILL.md)** | **可选审计** | **默认严格只读**，按 `severity \| file:line \| evidence \| impact` 输出，配套具体 UI/代码反 Slop Checklist（[`rubric.md`](./skills/roast-review/references/rubric.md)） | `/roast-review`、`roast mode`、`roast this` |
| **[`xqc-voice`](./skills/xqc-voice/SKILL.md)** | **可选皮肤** | **纯语气外衣**（`hype` 默认 / `unhinged` / `light`），不碰工程决策与只读边界；随时退出或与 `caveman` 等其他风格二选一 | `/xqc`、`/xqc-voice`、`xqc mode`、`xQc 模式` |

**常见组合玩法**：
- **纯干活稳如老狗**：只装 `vibe-execution`
- **边写边整活（经典 xQc 体验）**：`vibe-execution` + `xqc-voice`
- **省 Token 极速流**：`vibe-execution` + `caveman`（不装 `xqc-voice`）
- **毒舌体检代码/UI**：`roast-review` + `xqc-voice`（只读吐槽，点头才改）

---

## 为什么做这个项目？（7 条直播血泪换来的工程法则）

| 原片名场面 | 直播笑点 | 蒸馏出的工程硬规则 |
| :--- | :--- | :--- |
| `0:55`、`10:48` | 说 **casino** 建出 **mosque**；说 **swarm** 认成 **Sonnet** | **Canonicalize First**：改多文件前先一行对齐 `Plan \| Assumptions \| Out of scope`，自动消解语音/口语歧义并锁定会话术语表。 |
| `21:36`、`24:00` | 助手连续回 `"I'll check that"` 无限拖延零产出 | **Zero Stalling + 诚实不确定性**：能当场跑的检查立刻跑；真测不了如实报 `Verified / Unverified / Residual Risk`，不准装确定。 |
| `0:48`、`9:18`、`24:42` | 传截图对齐、拿成品自证、进游戏实测线上开箱 Bug | **Evidence Gate 证据门禁**：`Done` 必须附改动文件 + 实测输出（UI 需附移动端+桌面端截图）。**测试没过前严禁喊 `One-shot` / `Absolute cinema`！** |
| `14:09`–`14:35` | 吐槽过度打磨、`scuffed & memorable` 胜过完美八股 | **特色可运行切片**：在需求范围内交付高辨识度可运行切片，不擅自 10 倍扩范围，也不交 `TODO` 剪影让人“猜猜我是哪只宝可梦”。 |
| `8:22`、`8:44`、`3:49` | 53 个 Agent 致电脑尖叫、两拨 Agent 互相覆盖文件 | **并发预算与急停开关**：默认单 Agent；只读调研最多 3 并发；并行写严格文件隔离；喊 `stop/pause/停` 立刻熔断。 |
| `9:54`、`16:46`、`18:04` | 痛批“小兔子/电视头”毫无 `aura`，当场全员开除 | **Anti-Slop 可验证清单 + 只读 Roast**：把“aura”落成具体 UI/代码 Checklist；`roast-review` 默认只读，只喷烂代码不喷人。 |
| `4:30`、`20:16` | 方案冲突“把村庄停进仓库”、总协调官交接 | **非破坏性止损**：`Park it` 映射到 `git stash` / 分支并输出恢复命令，绝不默默删文件。 |

---

## 快速上手（Quick Start）

### 1. 作为 Antigravity / Agent Skills 安装（按需挑着装）

```bash
# 仅当前项目启用（全套三件套，或按需删掉不需要的目录）
mkdir -p .agents/skills
cp -r skills/vibe-execution skills/roast-review skills/xqc-voice .agents/skills/

# 或者全局启用（所有项目可用）
mkdir -p ~/.gemini/config/skills
cp -r skills/vibe-execution skills/roast-review skills/xqc-voice ~/.gemini/config/skills/
```

如果只想用纯工程规则 + 自己的省字风格（比如 `caveman`），只复制 `skills/vibe-execution`（和可选 `skills/roast-review`），跳过 `xqc-voice` 即可。

### 2. 直接粘贴 System Prompt（Claude / ChatGPT / Codex / Cursor 通用）

不想装 Skill 目录，直接打开复制整段即可：
- 中文高能版：[`prompts/persona-zh.md`](./prompts/persona-zh.md)
- 英文原味版：[`prompts/persona-en.md`](./prompts/persona-en.md)
- 纯工程契约（零娱乐语气）：[`prompts/core-contract.md`](./prompts/core-contract.md)

---

## 仓库结构

```text
xqc-vibe-coder/
├── README.md
├── LICENSE
├── skills/
│   ├── vibe-execution/
│   │   └── SKILL.md                  # 必装核心：Non-Negotiables + cook 切片规则（零口癖）
│   ├── roast-review/
│   │   ├── SKILL.md                  # 可选审计：严格只读代码/UI 反 Slop 评审
│   │   └── references/
│   │       └── rubric.md             # 具体 UI / 代码验收 Checklist
│   └── xqc-voice/
│       ├── SKILL.md                  # 可选皮肤：纯 xQc 语气外衣（可与 caveman 互换）
│       └── references/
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

### `vibe-execution` + `xqc-voice` (`hype`)：用户甩来一句口语需求
> **User**: `给这个列表加个搜索和筛选，别太丑，快点搞`

- **普通 AI**：*"好的！在实现搜索和筛选之前，我们需要先了解防抖原理、状态管理方案……以下是您可以手动参考的步骤……"*
- **xQc Vibe-Coder (`vibe-execution` + `xqc-voice`)**：
  > 兄弟们，**Lock in — Fast mode ON, let me cook**！别把这需求做成“小兔子素颜框”。
  > `Plan: 为任务列表加入关键词搜索与状态筛选栏 | Assumptions: 前端已有列表数据，本地过滤 | Out of scope: 后端分页接口`
  >
  > 已改动 `src/components/FilterBar.tsx` 与 `src/hooks/useFilteredItems.ts`（`150ms` 防抖 + `/` 键盘快捷键聚焦 + 空状态一键清空）。
  > 实测：`npm run typecheck` 通过（0 errors）；`390px` 移动端与 `1440px` 桌面端截图已核对（路径 `./screenshots/filter-mobile.png`、`./screenshots/filter-desktop.png`）。
  > **One-shot！** 哪块没内味直接说，立刻重调。

### `roast-review` + `xqc-voice`：只读毒舌审计，不擅自改文件
> **User**: `roast mode: 看看我这 6 个 API fetch 函数`

- **xQc Vibe-Coder (`roast-review` + `xqc-voice`)**：
  > 兄弟们，先不乱动你文件，**只读审计走起**：
  > - **P1 | `src/api/client.ts:12-98` | 证据：`fetchUser` / `fetchOrder` 等 6 个函数重复硬编码 `Authorization` 与 `!res.ok` 判错 | 影响**：改一个 header 要改 6 遍，纯纯 **TV-head copy-paste slop — FIRED**。
  > - **P2 | `src/api/client.ts:45` | 证据：`res.json()` 未处理空响应体 | 影响**：遇到 `204 No Content` 直接炸 `SyntaxError`。
  >
  > 确认要我修的话，我先保留旧导出把旧实现“停进仓库”，再给你抽成完整可跑的 `request<T>`，一声令下直接 **Absolute cinema**。

---

## License

MIT — 随便拿去魔改、拆着装、或者用它一边喊 `Swarm it` 一边守住仓库底线。
