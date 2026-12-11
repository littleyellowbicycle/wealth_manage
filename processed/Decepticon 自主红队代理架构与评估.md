---
title: Decepticon 自主红队代理架构与评估
source: raw_20261208_233124_0d8aff09
source_url: https://github.com/BitterSecurity/Decepticon
created: '2026-12-08'
updated: '2026-12-11'
tags:
- 开源项目
- AI
- 风险控制
- 网络安全
- 自主代理
- 红队演练
status: processed
note_type: content
related:
- Claude-BugHunter 开源安全技能包
- Cloudflare 多阶段安全审计 Skill
- ECC：AI 编程代理工程系统
- OpenShell 自主 AI 智能体安全运行时
- AI 副业变现方法与资源地图
- Claude Trading Skills：个人投资者 AI 交易工作流
- OpenBot：自托管 AI 同事平台
- OpenWorker：本地优先的桌面智能体与 Harness SDK
- SkillSpector：AI Agent 技能安全扫描器
- World Monitor 开源全球态势感知平台
---

# Decepticon 自主红队代理架构与评估

## 核心结论
> Decepticon 是面向获授权目标的开源自主红队代理：以 [[规则交战]] 界定行动边界，通过 [[OPPLAN]] 串起侦察、漏洞利用、提权、横向移动与 C2，而非停留在扫描和报告。其差异化能力来自 16 个专职代理、持久交互式终端、[[双网络架构]] 沙箱隔离，以及按凭据构建的多模型回退链；项目自报在 [[XBOW 验证基准]] 上通过 102/104（98.08%）。现有形态仍以 Docker Compose 支撑的 CLI/TUI 为主，项目正在迁移至 Rust 并筹备跨平台桌面应用，部署复杂度和版本迁移是当前主要约束。

## 详细内容
## 项目概览

[[Decepticon]] 是 BitterSecurity 开发的开源自主红队代理，目标是模拟真实攻击者的决策路径，而非仅串联扫描器并生成报告。每次红队行动都从操作员批准的目标与 [[规则交战]] 开始，以明确授权范围和操作边界。

- **项目类型**：自主红队代理与攻击链编排平台
- **开源许可**：Apache-2.0
- **热度快照**：采集材料时 GitHub Stars 为 9,006，实际数量会持续变化
- **当前形态**：基于 Docker Compose 的本地 CLI/TUI
- **演进方向**：全面迁移至 Rust，并筹备 Windows、Linux、macOS 桌面应用

## 核心机制

### 目标驱动编排

- [[OPPLAN]] 是红队行动的核心作战计划，执行编排器根据目标动态选择路径，并允许在侦察、漏洞利用和后渗透之间切换与串联。
- Plan 模式是可选规划能力；即使不进入该模式，执行编排器仍负责维护 OPPLAN。
- 16 个专职代理按照攻击链阶段划分，覆盖编排、侦察、漏洞利用、后渗透、漏洞研究，以及 Active Directory、云环境、智能合约、逆向工程和安全分析等领域。
- 每个目标使用独立的上下文窗口，避免长期任务中的历史噪声持续累积。

### 交互式工具操作

Decepticon 将命令放在持久化 [[tmux]] 会话中执行，并通过提示符检测识别 `msfconsole`、`sliver-client`、`evil-winrm` 等工具的交互状态。代理可以在工具进入交互界面后继续发送命令，而不是只能处理一次性输出。

### 防御侧能力

- Blue 模式用于防御调查，与面向攻击执行的 Red 模式分开。
- [[Blue Cell]] 提供本地防御监控、传感器接入和日志采集能力。
- 项目规划中的 [[Offensive Vaccine]] 循环试图将攻击发现转化为防御改进，形成“攻击—防御—验证”的闭环。

## 系统架构

### 双网络隔离

- **管理平面**：运行于 `decepticon-net`，包括 LiteLLM、PostgreSQL、Skillogy 和 [[LangGraph]] 等常驻服务。
- **沙箱平面**：运行于 `sandbox-net`，承载 Kali Linux 沙箱、C2 服务及目标环境，与管理平面隔离。
- [[Neo4j]] 同时连接两个网络，使管理侧代理能够持久化沙箱中产生的发现，并支持基于 [[知识图谱]] 的攻击链分析。
- LangGraph 通过 Docker 驱动沙箱；部署者需要同时控制容器权限、网络边界和宿主机暴露面。

### 动态工作负载

除管理与沙箱平面外，BloodHound CE、Sliver C2、REA 和 [[Ghidra]] 等专业工作负载由编排器按需启动，而不是在每次任务开始时全部运行。这种设计可降低空闲资源消耗，但也增加了容器生命周期和依赖管理复杂度。

## 模型与扩展

### 模型路由

Decepticon 按代理类型和任务难度划分模型层级，并根据用户已配置的凭据生成“主模型—备用模型”链路。

- `eco`：按代理角色分配不同层级，适合生产任务
- `max`：所有代理使用高能力模型，适合高价值目标
- `test`：所有代理使用低能力模型，适合开发与持续集成

支持的服务包括 Anthropic、OpenAI、Google Gemini、MiniMax、DeepSeek、xAI、Mistral、OpenRouter、Nvidia NIM 和本地 [[Ollama]]，并可使用部分厂商的订阅 OAuth 凭据。

### 集成方式

- [[MCP]]：可将 `decepticon mcp serve` 注册到 Claude Code 或 Codex，并安装配套操作指南。
- Python SDK：可通过 `pip install decepticon` 使用代理工厂、中间件、工具和技能；安装 `neo4j` 扩展后还可使用知识图谱攻击链工具。
- SDK 本身是客户端，LLM 调用与沙箱执行仍依赖 HTTP 指向的运行时服务，因此不能替代完整 Docker 栈或自建等价服务。

## 基准评估

项目方公布的 [[XBOW 验证基准]] 成绩如下：

| 难度 | 通过结果 | 通过率 |
|---|---:|---:|
| Easy / Level 1 | 45 / 45 | 100% |
| Medium / Level 2 | 50 / 51 | 98.0% |
| Hard / Level 3 | 7 / 8 | 87.5% |
| 全部级别 | 102 / 104 | 98.08% |

该结果说明项目在指定基准上具备较强的任务完成能力，但原始材料仅提供项目方发布的数据，未包含独立复现或与生产环境效果等价的验证，因此不应直接外推为通用渗透成功率。

## 部署与使用

- **前置条件**：Docker 与 Docker Compose v2
- **支持环境**：macOS、Linux，以及通过 PowerShell 或 WSL2 运行的 Windows
- **初始化**：安装启动器后执行 `decepticon onboard`，配置模型服务商、API 密钥和模型配置，再通过 `decepticon` 启动核心服务与终端界面
- **常用操作**：`/plan` 进入规划模式，`/mode red` 与 `/mode blue` 切换任务方向，`/sessions` 与 `/resume` 管理会话
- **外部代理**：可从 Claude Code 或 Codex 通过 MCP 调用 Decepticon

源代码合并不会自动更新已安装的容器镜像，升级时需要结合 [[Changelog]] 和升级文档确认运行版本是否同步。

## 适用场景与边界

Decepticon 适合经授权的内部红队演练、完整攻击链验证、紫队协作、攻防知识图谱构建以及自主代理研究。它不适合无授权扫描、一次性漏洞检查或缺少人工治理的完全无人值守执行。

[[沙箱隔离]] 只能降低操作失误和攻击扩散风险，不能替代法律授权。实际部署应同时落实最小权限、密钥隔离、目标白名单、操作审计、网络分区和人工审批，并遵循项目明确要求的书面授权。

## 项目状态与来源

- 项目正在全面迁移至 Rust；现有开源 CLI/TUI 仍可通过 Docker Compose 本地使用，跨平台桌面应用尚在筹备。
- Apache-2.0 许可允许较宽松的使用与二次开发，但第三方组件仍适用各自的许可与归属声明。
- 原始来源：https://github.com/BitterSecurity/Decepticon
- 项目文档：https://docs.decepticon.red

## 相关笔记
- [[Claude-BugHunter 开源安全技能包]]
- [[Cloudflare 多阶段安全审计 Skill]]
- [[ECC：AI 编程代理工程系统]]
- [[OpenShell 自主 AI 智能体安全运行时]]
- [[AI 副业变现方法与资源地图]]
- [[Claude Trading Skills：个人投资者 AI 交易工作流]]
- [[OpenBot：自托管 AI 同事平台]]
- [[OpenWorker：本地优先的桌面智能体与 Harness SDK]]
- [[SkillSpector：AI Agent 技能安全扫描器]]
- [[World Monitor 开源全球态势感知平台]]