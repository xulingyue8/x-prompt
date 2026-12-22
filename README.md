# x-prompt

**把模糊需求变成可直接落地的高标准提示词。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

`x-prompt` 是一个遵循 [Agent Skills 开放规范](https://agentskills.io/specification) 的 Agent Skill，专门解决「用户说不清楚 → AI 做出来不满意」的问题。

它会把零散、模糊的需求，整理成结构完整、目标清晰、带防跑偏机制的提示词，让主流 AI 工具更容易一次产出接近可用的成品。**一份 `SKILL.md` 可供多个 AI Agent 共用**，不同 Agent 只是读取的目录不一样。

![x-prompt 效果预览](assets/preview.svg)

---

## 核心能力

- **高目标导向**：拒绝小修小补，直接面向完整、可交付的结果
- **先对齐再执行**：要求 AI 先用大白话复述目标，确认后再动手
- **可勾选澄清**：关键信息优先用选项确认，而不是让用户纯打字
- **零占位符**：最终提示词完整可直接复制使用
- **品味与审美**：对视觉、课件、游戏、设计类任务强制要求现代、干净、专业完成度
- **证据与纠错**：要求关键结论有依据；同一错误出现两次必须建立检查清单
- **多场景支持**：开发、游戏、写作、教育、产品、设计、营销等 15 个场景
- **自我扩展**：遇到未知场景可提议新模板，经确认后加入

---

## 支持的场景

| 场景 | 适用情况 |
|------|----------|
| Development | 写代码、做网站、工具、API、全栈 |
| Game Development | 游戏、小游戏、原型、玩法验证 |
| Writing | 文章、报告、文案、润色 |
| Analysis / Research | 分析、调研、总结、评估 |
| Design | UI、海报、视觉、交互 |
| Marketing | 推广、广告、落地页、社媒 |
| Education | 课件、教案、培训、讲解 |
| Product / PRD | 需求文档、用户故事、功能规格 |
| Legal | 合同、协议、条款 |
| Translation | 翻译、本地化 |
| Customer Service | 客服话术、回复脚本 |
| Resume / Job | 简历、面试、求职信 |
| Meeting Notes | 会议纪要、总结 |
| Creative | 头脑风暴、创意方案 |
| General | 其他无法明确归类的任务 |

---

## 安装

### 通用原理

把本仓库里的 **`x-prompt` 整个文件夹**（必须包含 `SKILL.md`，不能只复制单个文件）放到你所用 Agent 的 skills 目录即可。下面按 Agent 给出具体路径。

### 方式一：WorkBuddy（推荐，界面导入）

1. 点击本仓库 `Code` → `Download ZIP`（**无需解压**）。
2. 打开 WorkBuddy，进入左侧「**专家·技能·连接器 → 技能**」。
3. 点击「**添加技能 → 上传技能**」，选中 ZIP，导入后**新建会话**即可生效。

也可以手动放目录：用户级 `~/.workbuddy/skills/x-prompt`（Windows：`%USERPROFILE%\.workbuddy\skills\x-prompt`），项目级 `<项目目录>/.workbuddy/skills/x-prompt`（团队共用）。

### 方式二：其他 AI Agent（按目录安装）

`~` 表示用户主目录；Windows 下对应 `%USERPROFILE%`。项目级目录适合随仓库提交给团队共用，个人级目录对所有项目生效。

| AI Agent | 项目级目录 | 个人级目录 |
|----------|------------|------------|
| **Claude Code** | `.claude/skills/` | `~/.claude/skills/` |
| **OpenAI Codex** | `.agents/skills/` | `~/.agents/skills/` |
| **Cursor** | `.agents/skills/` 或 `.cursor/skills/` | `~/.agents/skills/` 或 `~/.cursor/skills/` |
| **GitHub Copilot** | `.github/skills/`、`.agents/skills/`、`.claude/skills/` | `~/.copilot/skills/`、`~/.agents/skills/` |
| **Gemini CLI** | `.gemini/skills/` 或 `.agents/skills/` | `~/.gemini/skills/` 或 `~/.agents/skills/` |
| **Antigravity CLI** | `.agents/skills/` | `~/.gemini/config/skills/` |
| **OpenCode** | `.opencode/skills/` 或 `.agents/skills/` | `~/.config/opencode/skills/` |
| **Windsurf** | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |

**Claude Code 示例：**

```bash
git clone https://github.com/xulingyue8/x-prompt.git ~/.claude/skills/x-prompt
```

**OpenAI Codex / Cursor / Copilot 等共用 `.agents/skills/` 的 Agent：**

```bash
mkdir -p .agents/skills
git clone https://github.com/xulingyue8/x-prompt.git .agents/skills/x-prompt
```

> `.agents/skills/` 是目前覆盖面最广的共享目录；但 **Claude Code 只读 `.claude/skills/`**，不会读 `.agents/skills/`。

### 方式三：Claude 网页版 / 桌面版（ZIP 上传）

在 Settings → Capabilities 中开启 code execution 与文件创建后，进入 **Customize → Skills → `+` → Create skill → Upload a skill**，选择打包好的 `x-prompt.zip`（压缩包内文件夹名须为 `x-prompt`，与 `SKILL.md` 中的 `name` 一致），并确认开关已打开。

### 方式四：一条命令自动安装（社区跨 Agent 安装器）

若本机已安装 Node.js，可用社区 `skills` CLI 自动识别并写入各 Agent 的目录：

```bash
npx skills add xulingyue8/x-prompt
```

建议执行前先浏览 `SKILL.md` 源码，确认内容与权限符合预期。

### 同时在多个 Agent 里共用一份

可以把唯一一份放在 `.agents/skills/x-prompt`，再给其他 Agent 建软链接，避免改一次要复制多份：

```bash
# macOS / Linux
ln -s ../../.agents/skills/x-prompt .claude/skills/x-prompt
```
```cmd
:: Windows（在项目根目录执行）
mklink /J .claude\skills\x-prompt .agents\skills\x-prompt
```

---

## 使用方式

### 自动触发

直接说出模糊需求，例如：

- 「我想做一个课件，帮我把需求整理成完整提示词」
- 「想开发一个游戏，先用选项问我关键问题」
- 「完善一下这个提示词，别让它跑偏」
- 「把这段需求写清楚，要能直接交给 AI 执行」

Skill 会自动识别场景，在信息不足时用可勾选选项向你确认，然后输出完整、可直接使用的提示词。

### 显式点名调用

不同 Agent 的动作识别略有差异，若没有自动触发，可直接点名：

| Agent | 调用方式 |
|-------|----------|
| Claude Code / Cursor | `/x-prompt 我想做一个课件` |
| OpenAI Codex | `$x-prompt 我想做一个课件` |
| 其他 Agent | 「用 x-prompt 帮我把需求整理成提示词：我想做一个课件」 |

### 装了不生效？

1. **新建会话**：多数 Agent 需要新开会话才会加载新装技能（Claude Code 若在会话中新建 skills 目录，可执行 `/reload-skills`）。
2. **确认目录层级**：`SKILL.md` 必须位于 `.../skills/x-prompt/SKILL.md`，不能嵌套多一层或只放单个文件。
3. **说出触发词**：例如「完善提示词」「把需求写清楚」「整理需求」。
4. **显式点名**：按上表用 `/x-prompt` 或 `$x-prompt` 调用。

---

## 权限与数据

**纯文本规则，无脚本、不联网、不读取本地文件、不向第三方发送数据。** 不索要 API Key、密码等敏感凭证；输入中若含真实密钥或隐私信息，会在输出前自动脱敏。详见 `SKILL.md` 的「安全与信息加固」章节。

---

## 示例

### 示例 1：模糊需求 → 游戏开发提示词

**用户输入：**
> 我想开发一个游戏

**Skill 行为：**
先给出 4 个可勾选选项（游戏类型 / 平台技术 / 视觉风格 / 交付范围），点选后输出一份零占位符提示词：单文件 HTML5 Canvas、像素风街机、5 档难度、9 条验收用例，以及明确的「不做」清单。完整实测见 [`examples/game.md`](./examples/game.md)。

### 示例 2：教育课件

**用户输入：**
> 我想生成一个课件

**经过确认后输出：**
包含教学目标、受众、结构、风格、验收标准，以及「先对齐再动手」「品味与审美」「零占位符」等执行守则的完整提示词。

三篇**完整前后对比**（原始输入 → 可勾选选项确认 → 零占位符的完整提示词）见 [`examples/game.md`](./examples/game.md)、[`examples/education.md`](./examples/education.md) 与 [`examples/development.md`](./examples/development.md)。

---

## 设计原则

1. **自包含**：生成的提示词不依赖额外解释，可直接复制给其他 AI
2. **可执行**：覆盖目标 → 约束 → 细节 → 验收完整链路
3. **防跑偏**：强制先复述目标并确认
4. **高完成度**：视觉与产品类任务明确要求审美与专业感
5. **可进化**：支持未知场景提案与人工确认后扩展

---

## 目录结构

```
x-prompt/
├── SKILL.md          # 核心流程、执行守则与场景模板索引（约 160 行）
├── README.md         # 说明文档
├── LICENSE           # MIT 许可证
├── templates/        # 15 个场景模板，按需读取
├── examples/         # 完整前后对比示例
│   ├── development.md
│   ├── education.md
│   └── game.md
├── assets/           # 效果预览图
│   └── preview.svg
└── tests/            # 最小回归测试用例
    └── cases.md
```

主文件只保留核心流程与场景索引，15 个模板拆分到 `templates/` 按需加载，减少触发时的上下文占用；未知场景只输出模板提案，不自动改写已安装的 skill 文件。修改后可按 `tests/cases.md` 逐条回归验证。

---

## 贡献

欢迎提交 Issue 和 Pull Request。

如果你有新的高频场景，可以直接在使用中触发「未知场景」流程，确认后即可扩展。

---

## License

MIT License © 2026
