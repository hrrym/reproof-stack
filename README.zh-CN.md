# Reproof Stack

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [한국어](README.ko.md)

> 绝不删减必要的证明，也绝不重复构建相同的证明。

**Reproof Stack** 是一个面向高成本证明工作的 Agent Skill 决策规范，适用于耗时较长的测试、全量校验、验收运行、独立审计与重新验证场景。

受 [pstack-claude](https://github.com/michael-denyer/pstack-claude) 启发的“验证优先（verification-first）”工作流可以确保智能体以真实证据而非猜测来验证结果。但在团队真正落地严格验证后，紧接着遇到的瓶颈往往是 **重复证明成本爆炸**：几分钟的证据修复触发长达数小时的全量重跑，或多个并行 worker 反复执行相同的公共校验。

Reproof Stack 正是为了解决这一问题而设计——在不削弱任何证明强度、不绕过任何契约与权限边界的前提下，理清真正需要重跑的范围。

## 核心特性

- **分析与授权严格分离**：仅产出结构化分析，不授予任何跳过测试、复用证据、绕过门禁或放宽新鲜度/独立性要求的权限。即使技术上可复用，只要当前契约仍要求执行，结论就是 `RUN_AS_REQUIRED`，并将优化建议记录在 `FOLLOWUP` 中。
- **区分四个常被混淆的概念**：
  - **Computation reuse（计算复用）** — 对输入完全一致的纯计算避免重复计算。
  - **Evidence reuse（证据复用）** — 引用既有有效产物而非重新生成。
  - **Execution provenance（执行溯源）** — 证明是谁、在何种输入与环境下执行并正常结束（字节或哈希一致并不等于发生过独立执行）。
  - **Result ingestion（结果接入）** — 将执行本身与解析、传输、收集脚本故障分开诊断。
- **双工作模式**：
  - **运行时决策**（`RUN` / `SCOPED_RUN` / `REUSE_CANDIDATE` / `RUN_AS_REQUIRED` / `HOLD`）：在启动或重跑高成本验证之前执行。
  - **设计时审查**（*Before a requirement becomes binding*）：在起草或收紧高成本证明要求前，核查 `GOAL_SERVED`、`PROOF_PROPERTY_PRESERVED`、`WHY_NARROWER_PROOF_IS_INSUFFICIENT` 与 `INVALIDATION_EFFECT`。
- **默认安全收敛（Fail-closed）**：未知依赖视为 dirty；未知契约视为未建立跳过、缩范围或复用权限。
- **不对轻量检查增加负担**：如果分析成本高于检查本身（例如快速的本地校验），则不启用本技能。

## 安装

`reproof-stack` 是一个零依赖的纯技能包（`skills/reproof-stack/SKILL.md` + `references/examples.md`），并内置主流智能体运行时的原生插件清单。

### Agent Skills CLI（跨平台）

```bash
npx skills add hrrym/reproof-stack
```

### Claude Code

```text
/plugin marketplace add hrrym/reproof-stack
/plugin install reproof-stack@reproof-stack
```

### Codex

通过本仓库的 `.agents/plugins/marketplace.json` / `.codex-plugin/plugin.json` 安装，或将 `skills/reproof-stack/` 复制到 Codex 技能目录（`~/.codex/skills/reproof-stack` 或 `.agents/skills/reproof-stack`）。

### Antigravity

通过插件清单（`.antigravity-plugin/plugin.json`）安装，或将 `skills/reproof-stack/` 复制到工作区 `.agents/skills/reproof-stack` 或全局技能目录。

### GitHub Copilot / Cursor / 其他运行时

将 `skills/reproof-stack/` 复制或软链接至对应工具的技能目录（例如 `.agents/skills/reproof-stack` 或 `.cursor/skills/reproof-stack`）。

## 仓库结构

```text
reproof-stack/
├── .agents/plugins/marketplace.json   # Codex 插件市场清单
├── .antigravity-plugin/plugin.json    # Antigravity 插件清单
├── .claude-plugin/
│   ├── marketplace.json               # Claude Code 市场清单
│   └── plugin.json                    # Claude Code 插件清单
├── .codex-plugin/plugin.json          # Codex 插件清单
├── .github/plugin/plugin.json         # GitHub Copilot 插件清单
├── skills/
│   └── reproof-stack/
│       ├── SKILL.md                   # 技能说明正文
│       └── references/
│           └── examples.md            # 6 个通用实战案例
├── LICENSE
└── README.md
```

## 致谢

灵感源自 [pstack-claude](https://github.com/michael-denyer/pstack-claude)（以及 Lauren Tan 提出的原版 `pstack`）中的验证优先工作流规范。

## 许可证

[MIT](LICENSE)
