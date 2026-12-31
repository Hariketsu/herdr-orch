# herdr-orch

[![GitHub release](https://img.shields.io/github/v/release/Hariketsu/herdr-orch)](https://github.com/Hariketsu/herdr-orch/releases)
[![Last commit](https://img.shields.io/github/last-commit/Hariketsu/herdr-orch)](https://github.com/Hariketsu/herdr-orch/commits/main)
[![Built on herdr-core](https://img.shields.io/badge/built_on-herdr--core-181717)](https://github.com/herdrdev/herdr-core)
[![Workers](https://img.shields.io/badge/workers-Codex_%7C_Claude_Code_%7C_Antigravity_%7C_Pi-2563eb)](#cli-底座harness)
[![License](https://img.shields.io/github/license/Hariketsu/herdr-orch)](LICENSE)

[English](README.md) | 简体中文

基于 [`herdr-core`](https://github.com/herdrdev/herdr-core)（`hc`）的多 Agent 编排技能，用于在主会话里调度 Codex、Claude Code、Antigravity CLI 和 Pi 等外部编码 Worker。`herdr-core` 负责终端操控本身，`herdr-orch` 负责拆活分工、worktree 与沙箱隔离，以及合并前的独立验收。

- **判断留在主控**：把边界清晰的模块实现、反向 TDD 红灯测试、代码/日志拆解、多文件变基和独立代码审查派给 Worker；小改动、顶层架构、视觉方向和对外文案留在主会话自己做。
- **简报以事实为据**：派活前先查清源码与上游现状，未核实处如实标出，上游产出直接传 commit hash、diff 或报告路径而非二手转述，并留好 `blocked` 退出通道，避免 Worker 为了跑绿而削弱测试。
- **严格隔离工作区**：审查和拆解走只读边界；编码与变基一律在独立 `git worktree` 分支里做。推送分支与外部写操作始终归主控。
- **自己读真实 diff 验收**：不轻信口头汇报，也不凭 `--stat` 与测试绿灯直接放行；并行开发配一名共享跨片验收者（验收只报问题、作者负责改），主控通读核心改动并复跑全量门禁，返工或审查最多两轮。

![herdr-orch 在 Herdr App 中以子代理树调度 Codex、Pi 与 Opus 协作](docs/media/herdr-orch-demo.webp)

*主控（`gemini-4-neon`）在 Herdr 左侧 Agent 树中动态拉起 `codex-tax`（独立 worktree）、`pi-callsites` 与 `opus-review`（只读审查），结合实时 diff 定位缺陷并亲自跑通最终测试门禁。*

## 职责与隔离边界

| 角色 | 隔离边界 | 负责范围 |
| --- | --- | --- |
| **主控（Coordinator）** | 主工作区 | 源码与上游核实、契约锁定、编写简报、通读真实 diff、全量门禁、推送与对外文案 |
| **编码 Worker** | 独立 `git worktree` | 边界清晰的功能/算法模块、反向 TDD 红灯测试、多文件变基与冲突解决 |
| **只读 Worker** | 只读沙箱 / 工具白名单 | 大仓或长日志初筛、调用点梳理、清单核验、跨厂商独立代码审查 |

## CLI 底座（Harness）

模型能力与 Worker CLI（Harness）沿双轴解耦维护。派活前各读一份**对应模型卡 + 对应 Harness 卡**即可：

| Harness | 适用场景 | 隔离机制 | 卡片 |
| --- | --- | --- | --- |
| **Claude Code (`claude`)** | 原生交互式 Claude CLI；仅经本地桩验证，尚未实测真实模型 | 人工审批、工具裁剪，无 OS 级隔离 | [claude-code.md](references/harnesses/claude-code.md) |
| **Pi (`pi`)** | 接入任意已配置的供应商与模型，零弹窗秒启动，适合并行 `git worktree` 编码提交或工具级只读裁剪 | 工具白名单/黑名单（`--tools` / `--exclude-tools`），无 OS 级沙箱 | [pi.md](references/harnesses/pi.md) |
| **Codex (`codex`)** | 需要 OS 强制只读隔离的审查，或 Codex 独占的 `persistent` 长程档位 | OS 级 Seatbelt / Landlock（`-s read-only` / `-s workspace-write`） | [codex.md](references/harnesses/codex.md) |
| **Antigravity (`agy`)** | 调度 Antigravity 托管模型，带原生文件工具 | 会话级 `--settings` `deny`（只读仅属软约束）或 `--sandbox` | [agy.md](references/harnesses/agy.md) |

## 模型卡

每张模型卡聚焦模型本身的能力边界、常见失误、思考档位、简报护栏与验收要点：

| 模型 | 适合做的事 | 默认档位 | 需要注意的坑 | 模型卡 |
| --- | --- | --- | --- | --- |
| `gpt-6.3-astra` | 高难度工程实现、并行 worktree 编码、带截图自检的 UI/3D、低噪音审查、有明确终点的长程攻坚 | `medium`（卡壳升 `high`） | 不给明确标杆容易止步于 v1；遇阻易悄悄简化问题；从零搭架子的开放式判断弱于 Opus / Neon | [gpt-6.3-astra.md](references/models/gpt-6.3-astra.md) |
| `gpt-6.2-sol` | 跨仓静态核对、反向 TDD 红灯测试、多文件 rebase、严苛抓虫审查 | `medium` / `high` | 顺手越界重构、把单次测试假设写死进实现、对外表达生硬 | [gpt-6.2-sol.md](references/models/gpt-6.2-sol.md) |
| `claude-opus-5-5` | 关键节点的跨厂商独立审查与架构把关 | `medium` | 适合高价值把关，不当日常批量编码主力 | [claude-opus-5-5.md](references/models/claude-opus-5-5.md) |
| `gemini-4-neon` | 可维护的模块抽象、1M 长上下文跨仓整合分析、并行功能开发 | `high` | 偶发遗留测试桩或假实现；面向用户的界面/文档易带工程师腔；`xhigh` 边际收益低 | [gemini-4-neon.md](references/models/gemini-4-neon.md) |
| `gemini-helium` | 1M 高效并行代码/日志审查、聚焦 Code Review、边界清晰的多文件实现 | `high`（初筛用 `medium`） | 低于 `high` 易漏边界条件；缺可执行校验易过早报完成；超长会话易漂移 | [gemini-helium.md](references/models/gemini-helium.md) |
| `deepseek-v4.1-flash` | 1M 并行代码/产物拆解、清单核验、聚焦 diff 审查、有可执行门禁的定界编码 | `high` | 范围不清时易越界扫盘；复杂架构判断弱于旗舰模型；深层归纳偶有漏判或细节失实 | [deepseek-v4.1-flash.md](references/models/deepseek-v4.1-flash.md) |

## 前置条件

| 依赖 | 已验证版本 |
| --- | --- |
| [`herdr-core`](https://github.com/herdrdev/herdr-core)（`hc`）及其 `herdr-core` 技能 | `0.1.23` |
| [Herdr App](https://github.com/herdrdev/herdr-app)（可选，用于实时子代理树与 diff 视图） | `0.1.21` |
| Worker CLI（按需安装任意组合） | `codex` `0.177.4`、`agy` `1.5.31`、`pi` `1.10.0`；`claude` `2.1.358`（仅本地桩验证） |

## 安装

```sh
npx skills add Hariketsu/herdr-orch
```

或从本地目录安装：

```sh
npx skills add /path/to/herdr-orch
```

## 使用

在主控会话里直接输入 `/herdr-orch`，或者直接说明想派哪个 Worker：

```text
# 独立 worktree 反向 TDD + 跨厂商只读审查
/herdr-orch 建一个独立 worktree 修重试策略，先派 Codex 写边界红灯测试，
实现跑绿后再派 Opus 做一轮只读审查，最后把 diff 汇总给我。

# 不动工作区的并行只读拆解与日志初筛
/herdr-orch 派只读 Pi 列出 computeTotal() 的所有调用点，同时派 Helium
汇总这份 CI 失败日志。

# 独立 worktree 多文件变基与全量验收
/herdr-orch 在 worktree 里派 Codex 把 feature/eu-vat rebase 到 main，
冲突解决后你通读 diff 并跑完整个测试套件再汇报。
```

<details>
<summary>目录结构</summary>

```text
herdr-orch/
├── SKILL.md                           # 核心编排流程与路由
├── references/
│   ├── harnesses/                     # Worker CLI 启动、隔离与工具约束
│   │   ├── agy.md
│   │   ├── claude-code.md
│   │   ├── codex.md
│   │   └── pi.md
│   └── models/                        # 模型画像、简报护栏与验收要点
│       ├── claude-opus-5-5.md
│       ├── deepseek-v4.1-flash.md
│       ├── gemini-4-neon.md
│       ├── gemini-helium.md
│       ├── gpt-6.2-sol.md
│       └── gpt-6.3-astra.md
├── docs/media/herdr-orch-demo.webp    # README 宣传动图
├── CONTRIBUTING.md
├── CONTRIBUTING.zh-CN.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

</details>

## 参与贡献

这里的每一条护栏都来自真实的多 Worker 会话和本机 CLI 实测。复盘提示词、模型卡与 Harness 卡规范以及 `[Model Co-build]` 共建流程见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。

持续共建中的模型卡：
- [`gpt-6.3-astra`（#10）](https://github.com/Hariketsu/herdr-orch/issues/10)
- [`deepseek-v4-pro`（#9）](https://github.com/Hariketsu/herdr-orch/issues/9)
