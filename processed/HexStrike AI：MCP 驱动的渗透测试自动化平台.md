---
title: HexStrike AI：MCP 驱动的渗透测试自动化平台
source: raw_20261219_233202_78b581e9
source_url: https://github.com/0x4m4/hexstrike-ai
created: '2026-12-19'
updated: '2026-12-19'
tags:
- AI
- 开源项目
- 风险控制
- 网络安全
- MCP
- 渗透测试
status: processed
note_type: content
related:
- Claude-BugHunter 开源安全技能包
- Cloudflare 多阶段安全审计 Skill
- Decepticon 自主红队代理架构与评估
- OpenBot：自托管 AI 同事平台
- Agentic Awesome Skills：面向 AI Agent 的技能库与 AAS Core
- AI 副业变现方法与资源地图
- Claude Trading Skills：个人投资者 AI 交易工作流
- ECC：AI 编程代理工程系统
- OpenShell 自主 AI 智能体安全运行时
- SkillSpector：AI Agent 技能安全扫描器
---

# HexStrike AI：MCP 驱动的渗透测试自动化平台

## 核心结论
> [[HexStrike AI]] v6.0 是一个基于 [[MCP]] 的开源 Python 平台，通过多智能体决策将 150+ 安全工具、12+ 专用代理和实时可视化整合为自动化渗透测试流程。它的主要价值在于统一工具编排、参数优化、过程监控与结果呈现，但 README 中的性能和准确率数据属于项目自述，仍需独立验证。由于平台支持任意命令和高权限安全工具，实际使用时应部署在隔离环境中，并严格限定授权目标、工具权限与操作范围。

## 详细内容
## 项目概览

[[HexStrike AI]] v6.0 是由 OTT Cybersecurity LLC 开发的开源 [[网络安全]] 自动化平台。它通过 [[MCP]] 将 Claude、GPT、Copilot、Cursor、Claude Desktop 等 [[AI Agent]] 接入 150+ 专业安全工具与 12+ 专用代理，用于授权渗透测试、漏洞发现、漏洞赏金、CTF 和安全研究。

| 项目项 | 信息 |
|---|---|
| 当前文档版本 | v6.0.0 |
| 主要实现语言 | Python 3.8+ |
| 许可证 | MIT |
| 协议与接入方式 | MCP、FastMCP、HTTP API、stdio |
| GitHub Trending 快照 | 15,524 Stars；Trending 条目语言为 Python |
| 主要维护方 | OTT Cybersecurity LLC |

## 系统架构

| 层级 | 主要职责 | 关键组件 |
|---|---|---|
| 接入层 | 让 AI 客户端调用平台能力 | [[MCP]]、[[FastMCP]]、Claude、GPT、Copilot、Cursor |
| 决策层 | 理解目标并规划测试路径 | [[智能决策引擎]]、工具选择、参数优化、[[攻击链发现]] |
| 智能体层 | 执行不同类型的专业任务 | Bug Bounty、CTF、CVE 情报、利用生成、漏洞关联、技术识别、故障恢复 |
| 工具层 | 提供实际安全测试能力 | 150+ 网络、Web、云、二进制、取证及 OSINT 工具 |
| 运行治理层 | 管理长任务、资源与异常 | [[实时进程管理]]、[[智能缓存]]、资源优化、优雅降级、错误恢复 |
| 可视化层 | 展示进度、风险和证据 | [[实时仪表盘]]、进度可视化、[[漏洞卡片]]、风险分析 |

## 自动化工作流

1. **建立连接**：MCP 兼容客户端通过协议连接 HexStrike AI 服务。
2. **分析目标**：决策引擎识别目标特征、技术栈和可能的攻击面。
3. **选择工具**：根据上下文挑选安全工具并优化扫描参数。
4. **自主执行**：专用代理调用工具完成侦察、扫描、验证和利用分析。
5. **动态调整**：系统依据工具结果、速率限制、失败信息和已发现漏洞调整后续步骤。
6. **汇总输出**：通过仪表盘、漏洞卡片和风险分析呈现结果。

这一流程体现了 [[多智能体系统]] 与 [[安全工具编排]] 的结合：AI 不只是生成命令，还承担工具选择、参数调整和工作流切换，但最终执行结果仍需专业人员验证。

## 工具能力版图

不同类别之间存在工具重叠，因此不能简单相加得到项目宣称的 150+ 总量。

| 领域 | 规模 | 代表工具与用途 |
|---|---:|---|
| 网络侦察与扫描 | 25+ | Nmap、Rustscan、Masscan、Amass、Subfinder、NetExec；用于端口扫描、子域名发现、主机与服务枚举 |
| Web 应用安全 | 40+ | Nuclei、SQLMap、FFUF、Katana、Dalfox、WPScan、ZAP；用于内容发现、模糊测试和常见漏洞检测 |
| 身份认证与口令安全 | 12+ | Hydra、John the Ripper、Hashcat、Evil-WinRM；用于口令审计、哈希识别与认证攻击验证 |
| 二进制分析与逆向 | 25+ | Ghidra、Radare2、GDB、Angr、Pwntools、Volatility；用于程序分析、符号执行和内存取证 |
| 云与容器安全 | 20+ | Prowler、Scout Suite、Trivy、Kube-Hunter、Kube-Bench、Checkov；用于多云审计、容器扫描与基础设施即代码检查 |
| CTF 与数字取证 | 20+ | Volatility、Foremost、PhotoRec、Autopsy、Sleuth Kit、Steghide；用于内存分析、文件恢复和隐写分析 |
| 漏洞赏金与 OSINT | 20+ | Sherlock、Maltego、SpiderFoot、Shodan、Censys、TruffleHog；用于资产发现、关联分析、凭据暴露和密钥泄露检查 |
| 浏览器智能体 | 独立模块 | Selenium 与 Chrome/Chromium；支持截图、DOM 分析、流量监控、安全响应头检查和 JavaScript 动态分析 |

## 安装与集成

基础安装流程如下：

```bash
git clone https://github.com/0x4m4/hexstrike-ai.git
cd hexstrike-ai
python3 -m venv hexstrike-env
source hexstrike-env/bin/activate
pip3 install -r requirements.txt
python3 hexstrike_server.py --port 8888 --debug
```

需要注意，Python 依赖与外部安全工具是两套安装体系。Nmap、Nuclei、Ghidra 等二进制工具以及浏览器驱动仍需按项目说明单独安装；浏览器智能体还需要 Chrome 或 Chromium 及兼容的驱动。

客户端接入采用两层结构：

- `hexstrike_server.py` 提供核心 HTTP 服务，默认示例使用端口 `8888`。
- `hexstrike_mcp.py --server http://localhost:8888` 作为 MCP 桥接器，可配置到 Claude Desktop、Cursor 或其他 MCP 客户端。
- VS Code Copilot 可通过 stdio 类型服务器调用同一桥接器。
- README 列出的其他客户端包括 Roo Code 与通用 MCP 兼容代理；5ire v0.14.0 暂不受支持。

可用以下请求验证服务和目标分析接口：

```bash
curl http://localhost:8888/health
curl -X POST http://localhost:8888/api/intelligence/analyze-target \
  -H "Content-Type: application/json" \
  -d '{"target":"example.com","analysis_type":"comprehensive"}'
```

## 核心接口

| 接口 | 作用 |
|---|---|
| `GET /health` | 检查服务状态与工具可用性 |
| `POST /api/command` | 执行命令并使用缓存 |
| `GET /api/telemetry` | 查看系统性能指标 |
| `GET /api/cache/stats` | 查看缓存统计信息 |
| `POST /api/intelligence/analyze-target` | 分析目标并生成安全测试上下文 |
| `POST /api/intelligence/select-tools` | 根据目标选择工具 |
| `POST /api/intelligence/optimize-parameters` | 优化工具参数 |
| `GET /api/processes/list` | 列出活动进程 |
| `GET /api/processes/status/<pid>` | 查看进程状态 |
| `POST /api/processes/terminate/<pid>` | 终止指定进程 |
| `GET /api/processes/dashboard` | 打开实时进程监控视图 |

`/api/command` 具备执行任意命令的能力，是部署时最需要重点控制的风险点。

## 性能主张

以下数字均来自 README 自述，原始材料未提供完整测试样本、对照组定义、统计方法或独立复现实验，不能直接视为经过审计的基准结果。

| 场景 | README 声称的提升 |
|---|---:|
| 子域名枚举 | 24 倍 |
| 漏洞扫描 | 16 倍 |
| Web 应用安全测试 | 18 倍 |
| CTF 解题 | 24 倍 |
| 报告生成 | 144 倍 |

项目还宣称漏洞检出率为 98.7%、误报率为 2.1%、攻击向量覆盖率为 95%、CTF 成功率为 89%。采用前应使用自身资产和典型任务建立 [[基准测试]]，同时统计检出率、误报率、执行时间、资源消耗与结果可复现性。

## 安全与合规边界

HexStrike AI 的实际价值高度依赖操作边界。建议至少落实以下控制：

- 仅对自有资产、获得书面授权的系统或明确允许测试的漏洞赏金范围使用。
- 在隔离虚拟机或专用 [[渗透测试]] 环境中运行，避免让智能体直接接触生产凭据与敏感数据。
- 为 HTTP API 增加身份认证与访问控制，不应将 `8888` 端口直接暴露到公网。
- 使用最小权限账户、工具白名单、命令审批、速率限制和审计日志。
- 对目标范围、数据访问、漏洞利用和外部数据传输设置人工确认点。
- 定期审查工具版本、漏洞数据库和依赖漏洞，避免集成层引入供应链风险。

该项目适合 [[授权渗透测试]]、漏洞赏金工作流、CTF 教学和安全研究，但不应被用于未授权测试、恶意攻击或未授权数据访问。

## 优势与采用前检查

**主要优势**

- 将分散的安全工具统一到 MCP 接口，降低 AI 客户端的集成成本。
- 通过专用代理、参数优化和攻击链发现提高流程自动化程度。
- 实时进程管理、缓存和可视化适合长时间、批量化的安全任务。
- 同时覆盖网络、Web、云、二进制、取证和 OSINT 等多个领域。

**采用前需要核验**

- 150+ 工具的实际可用性取决于本地安装、版本、许可、漏洞数据库和运行环境。
- AI 对工具结果的解释可能产生误判，漏洞发现与利用验证仍需人工复核。
- 多智能体与任意命令执行会放大误操作、提示注入和越权风险。
- README 中的效率与准确率指标缺少可复现实验依据，应以内部验证结果为准。
- README 同时描述 v6.0 与“即将发布”的 v7.0；Docker、250+ 工具或工具数量、原生桌面客户端等属于后续规划，不能视为当前版本已交付能力。

## 来源

- 项目仓库：https://github.com/0x4m4/hexstrike-ai
- 原始材料：项目 README 与 GitHub Trending 条目
- 维护主体：OTT Cybersecurity LLC
- 文档许可证：MIT

## 相关笔记
- [[Claude-BugHunter 开源安全技能包]]
- [[Cloudflare 多阶段安全审计 Skill]]
- [[Decepticon 自主红队代理架构与评估]]
- [[OpenBot：自托管 AI 同事平台]]
- [[Agentic Awesome Skills：面向 AI Agent 的技能库与 AAS Core]]
- [[AI 副业变现方法与资源地图]]
- [[Claude Trading Skills：个人投资者 AI 交易工作流]]
- [[ECC：AI 编程代理工程系统]]
- [[OpenShell 自主 AI 智能体安全运行时]]
- [[SkillSpector：AI Agent 技能安全扫描器]]