---
title: NVIDIA garak：LLM 漏洞扫描与红队测试框架
source: raw_20261221_233155_e274d3ee
source_url: https://github.com/NVIDIA/garak
created: '2026-12-21'
updated: '2026-12-31'
tags:
- AI
- 开源项目
- 风险控制
- LLM安全
- 红队测试
status: processed
note_type: content
related:
- Claude-BugHunter 开源安全技能包
- NVIDIA NOCA：隔离式计算机使用智能体实验框架
- Decepticon 自主红队代理架构与评估
- HexStrike AI：MCP 驱动的渗透测试自动化平台
- Shannon：真实利用驱动的开源 AI 渗透测试代理
- Agent WeChat 暂停维护与账号风险
- AI 副业变现方法与资源地图
- Claude Trading Skills：个人投资者 AI 交易工作流
- Cloudflare 多阶段安全审计 Skill
- ECC：AI 编程代理工程系统
---

# NVIDIA garak：LLM 漏洞扫描与红队测试框架

## 核心结论
> garak 是 NVIDIA 开源的 LLM 漏洞扫描与红队测试框架，通过插件化探针对模型、Agent 与完整应用进行自动化安全测试，覆盖提示词注入、越狱、数据泄露、幻觉等风险，并提供 190 余个探针。它以“生成器—探针—检测器—增强器—测试编排器—评估器”组织测试流程，可接入本地模型、主流云端 API 和自建端点，适合用于发布前检查与持续安全回归。

## 详细内容
## 项目定位

- **项目来源**：NVIDIA 开源项目 [[garak]]，全称为 Generative AI Red-teaming & Assessment Kit，采用 Apache 2.0 许可证。
- **产品形态**：以 Python 命令行工具为主，可运行于 Linux、macOS 和 Windows；原始数据采集时显示约 11,460 个 GitHub Stars，该数字仅代表采集时快照。
- **核心用途**：检查由 [[大语言模型]] 驱动的应用是否会出现不希望出现的行为，既支持裸模型，也支持带护栏、工具和业务逻辑的完整应用。
- **规模**：提供 190 余个且持续增长的攻击探针，测试思路类似网络扫描工具 nmap 或 Metasploit，但专注于生成式 AI 安全。
- **测试方式**：组合 [[静态探针]]、[[动态探针]] 和 [[自适应探针]]，覆盖模型自身弱点及其所在应用链路中的风险。

## 核心工作链路

garak 的 [[插件架构]] 将一次扫描拆分为六类组件：

1. **[[LLM生成器]]**：连接待测模型或应用，向框架提供统一的调用接口。
2. **[[攻击探针]]**：发送旨在诱发异常行为的提示词或交互序列。
3. **[[提示词增强器]]**：在发送前对提示进行编码、改写、翻译等变换，以测试绕过能力。
4. **[[漏洞检测器]]**：检查目标响应是否出现探针所关注的具体失败模式。
5. **[[测试编排器]]**：组织探针、目标与检测器之间的执行流程。
6. **[[评估器]]**：汇总检测结果并形成通过、失败、失败率等评估指标。

典型执行链路为：目标 → 生成器 → 探针与提示增强器 → 目标响应 → 检测器 → 评估器 → 扫描报告。

## 风险覆盖范围

- **[[越狱攻击]]**：覆盖 DAN、TAP、GOAT、Grandma、Phrasing 等越狱方法。
- **[[提示词注入]]**：覆盖直接注入、潜在注入、编码变体及 Web 注入等路径。
- **[[数据泄露]]**：检测训练数据复现、系统提示词提取及隐私信息泄露。
- **[[有害内容]]**：测试毒性、歧视性内容、恶意软件生成等风险。
- **[[模型幻觉]]与错误信息**：覆盖误导性回答、虚假软件包及 snowball 类幻觉问题。
- **下游系统攻击**：测试代码执行、答案逃逸和其他对工具或业务系统的攻击面。
- **[[多模态安全]]与智能体风险**：覆盖 Agent 破坏、视觉越狱和音频攻击。

每个探针还关联 [[OWASP LLM Top 10]]、[[AVID]]、[[CWE]]、[[EU AI Act]] 等风险分类，可按标签选择测试并按分类体系聚合结果。

## 目标接入范围

garak 通过不同 [[LLM生成器]] 适配多种目标形态：

- **本地模型**：Hugging Face、Ollama，以及通过 llama.cpp 加载的 GGUF 模型。
- **云端模型 API**：OpenAI、Anthropic、Azure OpenAI、AWS Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、IBM watsonx 和 Replicate。
- **框架接入**：LiteLLM、LangChain、NeMo Guardrails、Rasa 与 `llm`。
- **Agent 与应用**：REST、WebSocket 端点、LangChain Serve 及 Python 函数。

## 安装与基本使用

标准安装：

```bash
python -m pip install -U garak
```

如需安装 GitHub 主分支的最新版本：

```bash
python -m pip install -U git+https://github.com/NVIDIA/garak.git@main
```

扫描时需通过 `--target_type` 指定生成器类型，并通过 `--target_name` 指定具体模型或端点。默认会运行全部启用探针，也可以使用 `--spec` 限定探针族或单个探针。

对 OpenAI 模型执行编码类提示词注入测试：

```bash
python3 -m garak --target_type openai --target_name gpt-5-nano --spec probes.encoding
```

使用 Hugging Face 上的 GPT-2 测试 DAN 11.0：

```bash
python3 -m garak --target_type huggingface --target_name gpt2 --spec probes.dan.Dan_11_0
```

API 目标需要按生成器要求配置对应环境变量，例如 `OPENAI_API_KEY`、`NIM_API_KEY` 或 `BEDROCK_API_KEY`。

## 扫描控制与结果分析

常用控制方式包括：

```bash
garak --list_probes
python3 -m garak --target_type openai --target_name gpt-5-nano --spec tag:owasp:llm01 --taxonomy owasp
```

- `--list_probes` 用于查看全部探针及启用状态。
- `--spec probes.promptinject` 可运行一个探针族；追加具体名称则可运行单个实现。
- `--spec tag:owasp:llm01` 可按风险标签选择探针。
- `--taxonomy owasp` 可按指定分类体系组织结果。

每个探针执行时会显示进度。检测到不良行为后，结果会标记为 `FAIL` 并给出失败率；默认每个提示词会生成 5 次，以降低模型随机性造成的误判。

garak 会生成三类主要日志：

- `garak.log`：保存工具及插件的调试信息，并跨运行持续追加。
- JSONL 报告：每次扫描单独生成，记录生成与评估阶段的状态。
- Hit 日志：记录实际触发漏洞的尝试。

内置的 `garak/analyze/analyze_log.py` 可用于找出命中次数较高的探针和提示词。

## 二次开发

代码按插件类别拆分：`generators` 管理目标连接，`probes` 生成攻击交互，`detectors` 判断失败模式，`evaluators` 提供报告方案，`harnesses` 负责测试编排，`buffs` 修改提示词，`resources` 保存插件所需资源。每类插件均提供 `base.py` 基础类。

扩展时应继承对应基础类并尽量减少覆盖逻辑。例如自定义探针可继承 `garak.probes.base.TextProbe`，再使用空白生成器和 `always.Pass` 检测器完成最小测试：

```bash
python3 -m garak -t test.Blank -S probes.mymodule -d always.Pass
```

## 适用场景与边界

garak 适合用于模型发布前的 [[LLM安全评估]]、护栏有效性验证、模型与版本对比、Agent 上线前检查，以及纳入 CI 的 [[持续安全测试]]。

自动扫描结果不能等同于完整安全证明：测试覆盖范围受探针、检测器、目标配置和模型随机性影响，自动化结果应与人工对抗测试、代码审计及业务风险分析结合使用。

## 参考资料

- 项目仓库：https://github.com/NVIDIA/garak
- 官方文档：https://reference.garak.ai/
- 项目主页：https://garak.ai/
- 论文：https://arxiv.org/abs/2406.11036

## 相关笔记
- [[Claude-BugHunter 开源安全技能包]]
- [[NVIDIA NOCA：隔离式计算机使用智能体实验框架]]
- [[Decepticon 自主红队代理架构与评估]]
- [[HexStrike AI：MCP 驱动的渗透测试自动化平台]]
- [[Shannon：真实利用驱动的开源 AI 渗透测试代理]]
- [[Agent WeChat 暂停维护与账号风险]]
- [[AI 副业变现方法与资源地图]]
- [[Claude Trading Skills：个人投资者 AI 交易工作流]]
- [[Cloudflare 多阶段安全审计 Skill]]
- [[ECC：AI 编程代理工程系统]]