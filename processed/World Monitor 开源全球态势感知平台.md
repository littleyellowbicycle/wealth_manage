---
title: World Monitor 开源全球态势感知平台
source: raw_20261210_233141_20cc6490
source_url: https://github.com/koala73/worldmonitor
created: '2026-12-10'
updated: '2026-12-31'
tags:
- 开源项目
- AI
- 风险控制
- 金融
- 地缘政治
- 态势感知
status: processed
note_type: content
related:
- Claude-BugHunter 开源安全技能包
- HexStrike AI：MCP 驱动的渗透测试自动化平台
- Kronos：面向金融K线序列的首个开源基础模型
- OpenBot：自托管 AI 同事平台
- openpilot 开源机器人操作系统
- Shannon：真实利用驱动的开源 AI 渗透测试代理
- Sure 开源个人理财应用
- Agent WeChat 暂停维护与账号风险
- AI 副业变现方法与资源地图
- Claude Trading Skills：个人投资者 AI 交易工作流
---

# World Monitor 开源全球态势感知平台

## 核心结论
> World Monitor 是一个基于 TypeScript 的开源全球[[态势感知]]平台，将新闻、地缘政治、军事飞行、网络安全、气候、市场与基础设施信号整合到 Web、桌面、终端、REST API、SDK 和 [[MCP]] 入口。它通过[[跨信号关联]]、[[国家不稳定指数]]与本地 AI 提供可编程的实时监测能力，但落地时必须同时评估上游数据质量、功能所需凭证以及 AGPL-3.0 的开源合规。

## 详细内容
## 核心结论

World Monitor 是一个基于 TypeScript 的开源全球[[态势感知]]平台，将新闻、地缘政治、军事飞行、网络安全、气候、市场与基础设施信号整合到 Web、桌面、终端、REST API、SDK 和 [[MCP]] 入口。它通过[[跨信号关联]]、[[国家不稳定指数]]与本地 AI 提供可编程的实时监测能力，但落地时必须同时评估上游数据质量、功能所需凭证以及 AGPL-3.0 的开源合规。

## 项目概览

World Monitor 将 AI 新闻聚合、地缘政治监测和基础设施追踪整合为统一的实时情报界面，既提供面向人的可视化面板，也提供面向脚本与[[智能体]]的程序化接口。

| 维度 | 信息 |
| --- | --- |
| 官方仓库 | [koala73/worldmonitor](https://github.com/koala73/worldmonitor) |
| 官方站点 | [www.worldmonitor.app](https://www.worldmonitor.app) |
| 主要技术 | TypeScript、Vite、React 生态之外的原生 TypeScript 前端与 Tauri 2 桌面端 |
| GitHub 热度 | 原始材料快照显示 92,094 Stars |
| 开源许可 | AGPL-3.0-only |
| 项目状态 | Web 站点、桌面程序、CLI 与 npm 包均由同一代码库和发布流程维护 |

## 核心能力

- **AI 新闻简报**：聚合全球及区域新闻源，并通过 AI 将分散报道整理成简报，适合快速建立事件脉络。
- **双地图引擎**：同时提供基于 globe.gl 与 Three.js 的 3D 地球，以及基于 deck.gl 与 MapLibre GL 的 WebGL 平面地图，两者共享统一的图层目录。
- **[[跨信号关联]]**：汇聚军事、经济、灾害和局势升级信号，用于识别不同数据流之间的同时性变化。
- **[[国家不稳定指数]]**：提供 CII v14 分数、风险等级及约 24 小时变化，覆盖 31 个 Tier-1 国家。
- **[[金融雷达]]**：综合展示证券交易所、大宗商品、加密资产和市场复合指标，将市场信息纳入宏观风险观察。
- **[[本地 AI]]**：可通过 Ollama 在本地运行，支持不依赖外部模型 API Key 的使用方式。
- **多站点与多语言**：同一代码库可生成 world、tech、finance、commodity、happy、energy 六类站点，并支持原生语言信息流和 RTL 布局。

## 使用形态与程序化访问

| 形态 | 使用方式 |
| --- | --- |
| Web 应用 | 使用主站或 tech、finance、commodity、happy、energy 专题站 |
| 桌面应用 | 通过 Tauri 2 客户端运行，支持 Windows、macOS 与 Linux |
| 终端仪表盘 | 执行 `npx worldmonitor`，在终端中查看地图、新闻、市场、冲突、军事飞行、网络安全、气候等信息，无需 API Key |
| CLI | 通过 npm 或 Homebrew 安装 `worldmonitor` 命令，可直接调用风险等工具 |
| SDK | 提供 Python、npm、Ruby、Go 和 Rust 客户端，定位为零依赖工具库 |
| [[MCP]] 服务 | `https://worldmonitor.app/mcp` 支持 Streamable HTTP；`tools/list` 可公开访问，调用工具需要 `X-WorldMonitor-Key` 或 OAuth，并发布 Agent Skills 扩展 |
| [[REST API]] | 基础地址为 `https://api.worldmonitor.app`，通过 OpenAPI 规范描述接口 |

CLI 示例包括：

```bash
npx worldmonitor tools
worldmonitor risk IR --api-key wm_xxx
```

## 技术架构与部署

- **前端**：原生 TypeScript、Vite、globe.gl、Three.js、deck.gl、MapLibre GL。
- **桌面端**：Tauri 2 与 Rust，并使用 Node.js sidecar。
- **AI 层**：支持 Ollama、OpenRouter 和浏览器端 Transformers.js。
- **接口契约**：使用 Protocol Buffers 与 sebuf HTTP annotations。
- **部署方式**：包括 Vercel Edge Functions、Railway relay、Tauri 桌面端和 PWA。
- **缓存体系**：Redis 或 Upstash、三级缓存、CDN 与 Service Worker。

项目提供 Docker 自托管脚本，可一次启动仪表盘、Redis、AIS relay 并写入公开种子数据：

```bash
curl -fsSL https://www.worldmonitor.app/install.sh | bash
```

本地开发要求使用 `.nvmrc` 固定的 Node.js 24；基础应用无需环境变量即可启动，但特定功能的数据源可能需要单独配置凭证。

## 数据来源与可信度

平台聚合地缘政治、金融、能源、气候、航空、网络安全、军事、基础设施和新闻情报等领域的上游来源，并在[[数据源目录]]中记录提供方、信息流等级、许可状态和采集方式。军事飞行数据由 Wingbits 提供，Web 应用与 API 的运行得到 Vercel 支持。

AI 简报、风险分数和信号关联属于二次加工结果，不能替代原始信息核验。用于研究、风险控制或自动化决策时，应额外检查来源归因、更新时间、覆盖范围、潜在缺失以及不同指标之间的口径差异。

## 许可与品牌边界

源代码采用 AGPL-3.0-only。个人研究、自托管、修改后发布及符合开源义务的商业使用均被允许，但必须遵守 copyleft 与源代码可得性要求；私有专有集成和官方品牌使用权则需要另行取得商业或商标许可。

项目名称和标识仅对应 [www.worldmonitor.app](https://www.worldmonitor.app)。派生项目可以使用源代码，但不能将自身描述为官方站点。

## 适用场景

- 全球地缘政治与国家风险监测
- 金融市场的宏观事件与异常信号观察
- 媒体研究、事件时间线整理和基础设施态势分析
- 为 [[智能体]]、自动化脚本和研究工作流提供统一数据入口
- 通过 Docker 或本地模型构建可控的数据自托管环境

## 来源

- [GitHub 仓库](https://github.com/koala73/worldmonitor)
- [官方文档](https://www.worldmonitor.app/docs/documentation)
- [数据源目录](https://www.worldmonitor.app/docs/data-sources)

## 相关笔记
- [[Claude-BugHunter 开源安全技能包]]
- [[HexStrike AI：MCP 驱动的渗透测试自动化平台]]
- [[Kronos：面向金融K线序列的首个开源基础模型]]
- [[OpenBot：自托管 AI 同事平台]]
- [[openpilot 开源机器人操作系统]]
- [[Shannon：真实利用驱动的开源 AI 渗透测试代理]]
- [[Sure 开源个人理财应用]]
- [[Agent WeChat 暂停维护与账号风险]]
- [[AI 副业变现方法与资源地图]]
- [[Claude Trading Skills：个人投资者 AI 交易工作流]]