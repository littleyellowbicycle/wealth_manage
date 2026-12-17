---
title: Trivy 开源一体化安全扫描器
source: raw_20261216_233157_280356ab
source_url: https://github.com/aquasecurity/trivy
created: '2026-12-16'
updated: '2026-12-17'
tags:
- 开源项目
- 风险控制
- 漏洞扫描
- 供应链安全
- 容器安全
status: processed
note_type: content
related:
- SkillSpector：AI Agent 技能安全扫描器
- Claude-BugHunter 开源安全技能包
- Cloudflare 多阶段安全审计 Skill
- openpilot 开源机器人操作系统
- OpenShell 自主 AI 智能体安全运行时
- World Monitor 开源全球态势感知平台
- AI 副业变现方法与资源地图
- Bitcoin Core 开发与测试体系
- Claude Trading Skills：个人投资者 AI 交易工作流
- Decepticon 自主红队代理架构与评估
---

# Trivy 开源一体化安全扫描器

## 核心结论
> Trivy 是 Aqua Security 开发的开源安全扫描器，可统一扫描容器镜像、文件系统、Git 仓库、虚拟机镜像与 Kubernetes 集群。它通过可组合的扫描器发现已知漏洞、基础设施即代码误配置、敏感信息、软件许可证及软件成分清单问题。凭借跨平台分发和 CI/CD 集成，Trivy 可作为软件供应链与云原生环境的安全检查入口，但 Canary 构建不应用于生产环境。

## 详细内容
## 工具定位

[[Trivy]] 是一款开源、跨平台的一体化安全扫描工具。其基本模型由两个维度组成：

- **[[扫描目标]]**：确定在哪里发现问题，包括 [[容器镜像]]、[[文件系统]]、[[Git 仓库]]、[[虚拟机镜像]] 和 [[Kubernetes]] 集群。
- **[[扫描器]]**：确定查找哪些安全问题，包括 [[CVE]]、[[基础设施即代码]] 误配置、敏感信息和软件许可证等。

这种“目标 + 扫描器”的组合方式便于按场景启用检测能力，减少不必要的扫描范围。

## 核心检测能力

1. **[[软件成分清单]]（SBOM）**：识别操作系统软件包和项目依赖，形成组件清单。
2. **已知漏洞**：将扫描到的组件与漏洞数据库匹配，发现受已知漏洞影响的软件及版本。
3. **基础设施即代码检查**：检测 [[IaC]] 配置错误，例如容器配置、部署清单或云资源配置中的安全问题。
4. **[[敏感信息扫描]]**：在代码、配置和文件系统中查找 [[密钥泄露]] 等敏感数据。
5. **[[软件许可证]]识别**：分析项目所使用组件的许可证信息。

## 安装与使用

Trivy 可通过 Homebrew、Docker、直接下载二进制文件等方式安装：

```bash
brew install trivy
docker run aquasec/trivy
```

通用命令结构如下：

```bash
trivy <target> [--scanners <scanner1,scanner2>] <subject>
```

典型示例：

```bash
# 扫描容器镜像
trivy image python:3.4-alpine

# 扫描项目目录中的漏洞、敏感信息和配置错误
trivy fs --scanners vuln,secret,misconfig myproject/

# 扫描 Kubernetes 集群并输出摘要
trivy k8s --report summary cluster
```

## 生态集成

Trivy 已提供多种工作流集成，包括：

- [[GitHub Actions]]：在持续集成流程中执行安全检查。
- [[Kubernetes Operator]]：面向 Kubernetes 环境提供自动化扫描能力。
- VS Code 插件：在开发环境中直接查看安全问题。
- Aqua 商业产品：以 Trivy 为基础扩展更完整的安全管理能力。

## 发布策略

项目每次向主分支推送时都会生成 [[Canary 构建]]，用于提前验证最新变更。Canary 版本可能包含严重缺陷，因此只适合测试，不建议部署到生产环境；正式使用应选择稳定发行版。

## 适用场景

Trivy 适合用于以下场景：

- 在 [[CI/CD]] 流水线中检查代码、依赖和容器镜像。
- 为 [[软件供应链安全]] 提供组件清单、漏洞与许可证治理能力。
- 审查 [[云原生]] 环境中的镜像、工作负载和基础设施配置。
- 在开发阶段发现硬编码凭据等敏感信息。

## 项目信息

- 来源：[aquasecurity/trivy](https://github.com/aquasecurity/trivy)
- 所属组织：Aqua Security
- 主要实现语言：Go
- 开源许可证：Apache-2.0
- 原始材料记录：GitHub Stars 为 40,351

## 相关笔记
- [[SkillSpector：AI Agent 技能安全扫描器]]
- [[Claude-BugHunter 开源安全技能包]]
- [[Cloudflare 多阶段安全审计 Skill]]
- [[openpilot 开源机器人操作系统]]
- [[OpenShell 自主 AI 智能体安全运行时]]
- [[World Monitor 开源全球态势感知平台]]
- [[AI 副业变现方法与资源地图]]
- [[Bitcoin Core 开发与测试体系]]
- [[Claude Trading Skills：个人投资者 AI 交易工作流]]
- [[Decepticon 自主红队代理架构与评估]]