---
title: OpenWorker：本地优先的桌面智能体与 Harness SDK
source: raw_20261204_233137_c8107f57
source_url: https://github.com/andrewyng/openworker
created: '2026-12-04'
updated: '2026-12-26'
tags:
- 开源项目
- AI
- 风险控制
- 智能体框架
- 本地优先
status: processed
note_type: content
related:
- NVIDIA NOCA：隔离式计算机使用智能体实验框架
- OpenShell 自主 AI 智能体安全运行时
- 闲鱼 AI 智能监控系统
- AI 副业变现方法与资源地图
- Claude Trading Skills：个人投资者 AI 交易工作流
- Claude-BugHunter 开源安全技能包
- Cloudflare 多阶段安全审计 Skill
- Decepticon 自主红队代理架构与评估
- ECC：AI 编程代理工程系统
- HexStrike AI：MCP 驱动的渗透测试自动化平台
---

# OpenWorker：本地优先的桌面智能体与 Harness SDK

## 核心结论
> OpenWorker 将本地优先的桌面 AI 助手与可嵌入的 Harness SDK 组合在一起，可执行研究、写作、代码审查、跨工具协作和定时自动化。其差异化重点不是单纯对话，而是把模型选择、[[工具调用]]、[[人工审批]]、[[审计日志]]与[[沙箱隔离]]纳入同一治理框架。项目仍处于开放测试期，适合尝鲜和二次开发，正式采用前需评估平台签名、安全边界及集成稳定性。

## 详细内容
## 项目定位

[OpenWorker](https://github.com/andrewyng/openworker) 是一个面向日常工作与智能体应用开发的开源项目，包含两条产品线：

- **OpenWorker Desktop App**：运行在用户设备上的 AI 助手，用于研究、文档与表格生成、代码审查、任务执行和跨应用协作。
- **OpenWorker Harness SDK**：供开发者构建桌面端、Web 端或本地工具的智能体能力底座。

项目采用 [[本地优先]] 架构，Desktop App 的代理循环、会话、连接器令牌和模型密钥均保存在本机；用户既可接入云端模型，也可通过 Ollama、LM Studio、llama.cpp 或 vLLM 使用本地模型。

## 核心能力

1. **研究与内容生产**：将笔记、文件和调研材料整理为简报、文档、电子表格与报告。
2. **代码与安全审查**：扫描代码、依赖和云配置，调查安全事件，并在执行修复后再次扫描和复核。
3. **跨工具协作**：连接 GitHub、Slack、邮件、日历等外部服务，也可通过 [[MCP]] 扩展工具。
4. **任务委派**：在 Slack 中提及 `@OpenWorker`，任务在本机执行，结果返回原会话。
5. **周期自动化**：定时生成晨报、周报等成果，并保留执行记录供复核。
6. **模型自由选择**：支持 OpenAI、Anthropic、Google Gemini、OpenRouter 等云服务，也兼容本地模型服务。

## 治理与安全机制

OpenWorker 将治理能力设计为核心架构，而非事后附加的插件。[[智能体]]不能自行扩大权限，单纯提示词也无法绕过审批关卡。

### 四层控制

1. **硬性权限底线**：危险且不可逆的操作始终只能由人执行，即使启用全自动批准也不会降低限制。
2. **渐进式自主权限**：操作默认需要审批；一次性授权可逐步转化为长期规则或配置允许列表，所有变更均可见且可撤销。自动批准模式由审查模型放行常规操作，对不确定操作升级给用户；连续拒绝会触发熔断并暂停审查器。
3. **完整审计轨迹**：每次工具调用均记录审批来源、用户或审查模型的判断依据，并与会话一同持久化，用于回答“谁执行了什么、为什么执行”。
4. **执行沙箱**：支持的命令与文件操作可运行在 [[NVIDIA OpenShell]] Linux 容器中，每个智能体仅能访问获准目录和网络主机，密钥及其他文件留在沙箱之外。macOS 可使用系统沙箱，Windows 可使用无法读取用户目录的隐藏本地账户。

无人值守任务不会自行批准，审批请求会进入收件箱等待人工处理。审查模型的判断只是一种辅助机制，不能替代硬性权限底线和审计记录。

## 模型接入与隐私

- Desktop App 在“模型与密钥”设置中统一管理云端提供商、OpenRouter、自定义端点和本地模型。
- 应用侧的代理循环、对话、连接器令牌与模型密钥保存在本机及本地密钥库中。
- 连接器的 OAuth 授权需要借助小型云服务完成握手；如果不希望登录，也可以使用手动创建的凭据或 API 密钥。
- Desktop App 的核心引擎基于 [[aisuite]] 构建，该项目提供统一的多模型聊天补全接口，以及工具、工具包和 MCP 支持。

## Harness SDK

Harness SDK 面向希望构建自有智能体产品的开发者，TypeScript 版本可通过 npm 安装：

```sh
npm install @openworkerai/harness-sdk
```

SDK 负责处理 [[Agent Loop]]、工具调用、审批、流式输出和持久化会话，使开发者可以专注于产品体验。应用可以从单个智能体开始，再逐步加入子智能体、团队协作、[[沙箱隔离]]和可观测性；除 TypeScript SDK 外，也可将 Rust 引擎直接嵌入应用。

## 技术架构

| 层级 | Desktop App | Harness SDK |
|---|---|---|
| 引擎 | Python 智能体服务器 | Rust 智能体运行时 |
| 界面与交付 | React 界面、Tauri 桌面外壳、浏览器开发界面 | Rust 或 TypeScript SDK、服务与示例 |
| 核心组成 | 模型提供商、连接器、MCP 客户端、记忆、自动化 | 智能体循环、工具、审批、流式传输、持久化会话 |

Desktop App 的本地服务器提供 25 个以上连接器，并统一访问文件、终端和模型。其源码开发环境需要 Python 3.10、Node.js 20 与 Rust 工具链；完整桌面应用可使用 Tauri 启动和监管本地服务器。

## 成熟度与适用场景

- Desktop App 当前处于**开放测试期**，已支持自动更新。
- macOS Apple Silicon 版本已签名并公证；Windows 版本尚未完成代码签名，SmartScreen 可能显示警告。
- 适合需要本地数据控制、跨应用自动化、代码与安全审查，以及希望快速搭建智能体产品的个人和团队。
- 在正式部署前，应验证模型与连接器覆盖范围、平台沙箱差异、审批策略、无人值守流程及第三方服务的稳定性。

## 项目信息

- **许可证**：MIT
- **仓库**：https://github.com/andrewyng/openworker
- **GitHub Trending 快照**：20,253 Stars；当日趋势语言标记为 Python，项目本身同时包含 Python、Rust、TypeScript 等技术栈。

## 相关笔记
- [[NVIDIA NOCA：隔离式计算机使用智能体实验框架]]
- [[OpenShell 自主 AI 智能体安全运行时]]
- [[闲鱼 AI 智能监控系统]]
- [[AI 副业变现方法与资源地图]]
- [[Claude Trading Skills：个人投资者 AI 交易工作流]]
- [[Claude-BugHunter 开源安全技能包]]
- [[Cloudflare 多阶段安全审计 Skill]]
- [[Decepticon 自主红队代理架构与评估]]
- [[ECC：AI 编程代理工程系统]]
- [[HexStrike AI：MCP 驱动的渗透测试自动化平台]]