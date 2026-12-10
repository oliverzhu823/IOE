# IOE (Intelligent Output Engineering)

**把 ChatGPT 网页版的 Information Design（信息设计）与 Generative UI（生成式界面），带入 Claude Code、Cursor、Codex 和任意 AI Agent。**

[English](README.md) | 简体中文

---

用过 ChatGPT 网页版的人大多有同感：它的输出读起来格外顺眼、好做决策，而大多数命令行 Agent、Coding Agent 和工作流返回的仍然是一大坨纯文本。

这不只是模型能力的差异，背后核心是两项能力的协同：
1. **Information Design（信息设计）**——先判断用户要做什么，再决定结论怎么前置、对比维度怎么组织，以及如何严格区分「实测事实、推断、假设与未知」。
2. **Generative UI（生成式界面）**——按客户端能力选择最低复杂度却最省操作的呈现形式（对比表、Mermaid 图、确定性情景计算器或单文件交互式 HTML 报告），并在不支持交互时优雅降级为可读文本。

**IOE** 将这两项能力封装成了一套遵循 [Agent Skills](https://agentskills.io) 规范的轻量技能包：核心 `SKILL.md` 仅 51 行，其余 5 份工程参考按任务按需加载，不浪费上下文预算。

<p align="center">
  <a href="https://oliverzhu823.github.io/IOE/demos/meeting-action-hub/zh-CN.html">
    <img src="assets/demo-meeting-zh.gif" alt="IOE Demo — 会议纪要与行动项工作台" width="100%" />
  </a>
  <br />
  <sub><b>示例 1 · 会议纪要与行动项工作台</b> — 一份结构化转写驱动多视图切换、点击证据回跳发言时间戳与 Markdown 导出（<a href="https://oliverzhu823.github.io/IOE/demos/meeting-action-hub/zh-CN.html">在线体验 →</a>）</sub>
</p>

<p align="center">
  <a href="https://oliverzhu823.github.io/IOE/demos/decision-calculator/zh-CN.html">
    <img src="assets/demo-calculator-zh.gif" alt="IOE Demo — AI 模型路由与月成本测算器" width="100%" />
  </a>
  <br />
  <sub><b>示例 2 · AI 模型路由与月成本测算器</b> — 纯前端确定性参数测算，实时调参不重复消耗大模型 Token（<a href="https://oliverzhu823.github.io/IOE/demos/decision-calculator/zh-CN.html">在线体验 →</a>）</sub>
</p>

---

## 效果对比（中英双语 Demo）

| Demo | 实用场景 | 在线体验 / 查看 |
| --- | --- | --- |
| **Information Design（前后对比）** | 4 个高频日常场景：技术选型、Bug 诚实验收、老板经营周报、PR 代码审查。 | [简体中文 →](demos/information-design-compare.zh-CN.md) · [English →](demos/information-design-compare.md) |
| **Generative UI · 网站诊断决策报告** | 由内嵌 Domain JSON 渲染的三层决策报告，支持严重度/角色筛选、确定性 ROI 滑块、本地清单与 PDF 打印。 | [在线中文版 →](https://oliverzhu823.github.io/IOE/demos/generative-ui-report/zh-CN.html) · [English →](https://oliverzhu823.github.io/IOE/demos/generative-ui-report/) |
| **Generative UI · 会议纪要工作台** | 一份结构化转写驱动行动项/决策/已撤回多视图切换、点击证据定位发言时间戳、空负责人保持 `null` 与一键复制 Markdown。 | [在线中文版 →](https://oliverzhu823.github.io/IOE/demos/meeting-action-hub/zh-CN.html) · [English →](https://oliverzhu823.github.io/IOE/demos/meeting-action-hub/) |
| **Generative UI · 模型路由成本测算器** | 纯前端确定性参数测算器，实时对比全量轻量、混合路由与全量旗舰月度 API 支出，调参无需再调模型。 | [在线中文版 →](https://oliverzhu823.github.io/IOE/demos/decision-calculator/zh-CN.html) · [English →](https://oliverzhu823.github.io/IOE/demos/decision-calculator/) |

---

## 快速安装

### 1. 通过 `skills.sh` 一行安装（推荐）

支持 **Claude Code、Cursor、Codex、Antigravity、Pi** 等 70+ Agent 工具：

```bash
npx skills add oliverzhu823/IOE
```

### 2. Claude Code 插件安装

```bash
/plugin marketplace add oliverzhu823/IOE
/plugin install intelligent-output@ioe
```

### 3. 手动复制

将 `skills/intelligent-output/`（英文版，现代大模型对中英文对话均直接生效）或 `i18n/zh-CN/skills/intelligent-output/`（完整中文版）复制到你的 Agent 技能目录（如 `.agents/skills/intelligent-output/` 或 `~/.claude/skills/intelligent-output/`）。

---

## 工作原理

```mermaid
flowchart LR
  U[用户任务 + 上下文] --> ID[Information Design<br/>锁结论、定证据、选表达]
  ID --> G{客户端是否支持<br/>富交互?}
  G -- 支持 --> UI[Generative UI<br/>Domain JSON -> 交互 HTML / 组件]
  G -- 不支持 --> TXT[结构化文本<br/>对比表、Mermaid、带状态清单]
  UI --> V[诚实验收<br/>区分实测 / 测算 / 未知]
  TXT --> V
```

### 渐进披露结构（按需加载）

默认只加载 51 行主文件，涉及更深的产品或工程任务时才按需读取对应参考文档：

| 文件 | 适用场景 |
| --- | --- |
| [`i18n/zh-CN/skills/intelligent-output/SKILL.md`](i18n/zh-CN/skills/intelligent-output/SKILL.md) | 日常输出优化、方案对比、诚实任务汇报与验收（英文主版见 `skills/intelligent-output/SKILL.md`） |
| [`references/website-audit.md`](i18n/zh-CN/skills/intelligent-output/references/website-audit.md) | 老板/客户决策报告、网站诊断三层架构、Domain JSON 与单页交互 HTML |
| [`references/ui-engineering.md`](i18n/zh-CN/skills/intelligent-output/references/ui-engineering.md) | Generative UI 与 Schema-driven UI（数据与界面分离、校验、安全渲染与跨端降级） |
| [`references/conversational-ux.md`](i18n/zh-CN/skills/intelligent-output/references/conversational-ux.md) | 多轮澄清、审批、取消、断点续跑与成果局部迭代 |
| [`references/context-engineering.md`](i18n/zh-CN/skills/intelligent-output/references/context-engineering.md) | 跨轮次与多 Agent 上下文组装、检索、压缩与权限隔离 |
| [`references/prompt-engineering.md`](i18n/zh-CN/skills/intelligent-output/references/prompt-engineering.md) | 任务合同、工具描述、版本管理与分层评测 |

---

## 60 秒上手试玩

安装后，直接对你的 Agent 试试这 3 句话（可用 `/intelligent-output` 显式触发，或自动命中）：

1. **方案决策对比**：
   > 「我们 SaaS 目前 4 万月活、Supabase 账单 $380/月、2 名全栈，评估一下要不要迁移到 Fly.io 自建 Postgres。」
2. **单文件交互式报告**：
   > 「帮我把这份产品诊断数据做成一份单文件交互式 HTML 决策报告，支持按 P0/P1/P2 筛选，并带一个转化率提升的情景测算滑块。」
3. **诚实任务验收汇报**：
   > 「汇报一下刚才的 Bug 修复，区分已实测通过项和未跑的测试，并列出上线前还必须确认的事。」

---

## 仓库目录

```text
IOE/
├── README.md                              # 英文主文档
├── README.zh-CN.md                        # 中文文档
├── assets/                                # README 首屏动态 GIF 预览图
├── LICENSE                                # MIT 协议
├── .claude-plugin/marketplace.json        # Claude Code 插件清单
├── skills/intelligent-output/             # 默认安装技能（英文主版）
│   ├── SKILL.md
│   └── references/
├── i18n/zh-CN/skills/intelligent-output/  # 完整中文镜像版
└── demos/
    ├── information-design-compare.md          # 4 场景前后对比（英文）
    ├── information-design-compare.zh-CN.md    # 4 场景前后对比（中文）
    ├── generative-ui-report/                  # 网站诊断交互报告（中 + 英）
    ├── meeting-action-hub/                    # 会议纪要与行动项工作台（中 + 英）
    └── decision-calculator/                   # AI 模型路由成本测算器（中 + 英）
```

## 开源协议

[MIT](LICENSE)
