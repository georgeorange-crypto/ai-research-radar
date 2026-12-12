# AI Research Radar - 2026-12-11

- 研究画像：George Research Profile v2
- 总结模式：单模型
- 供应商：deepseek
- 模型：deepseek-v4-flash

- LLM 总结调用次数：5
- 估算成本：RMB 0.0 / 1.0
- 最近一次 LLM 错误：provider=deepseek; model=deepseek-v4-flash; base_url=https://api.deepseek.com; HTTP status=n/a; error=Could not parse JSON response:
- 已禁用供应商：kimi
- 原因：unauthorized



## 0. 每日概览

- 最重要方向：具身智能 / VLA / 世界模型
- 必读数量：3（Real-Time VLAs with World Model Foresight；MobileRUA: An Agent Framework for Household Mobile Manipulation；Quantised GBP: Information Theoretic Compression For Multi-Robot Communication）
- 略读数量：8（BAIR at NeurIPS 2026；ATLAS: Agentic ASR Tuning for Research Labor Scaling；Teaching LLMs to Update Beliefs for Efficient Long-Horizon Interaction；Consensus-Gated Lateral Prompting for Mathematical Discovery；Intervened partial replay for multi-turn agent trajectory repair）
- 关注数量：12（BAIR at CoRL 2026；2026 BAIR Graduate Showcase；VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models；RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration；AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems）
- 关键词：nlp、agent、robotics、framework、cs.AI、inference、robot、agentic
- 判断：今日主线：Agent memory 的重点从“存更多”转向判断记忆何时失效、何时需要被新证据覆盖；同时 模型压缩的关注点从单纯变小转向保留推理结构、排序一致性和部署可用性。

## 1. 核心研究方向

### 1.1 AI 系统 / HPC / 分布式训练与推理

#### 必读
- 无。

#### 略读
- 无。

#### 关注
- [JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models](https://arxiv.org/abs/2612.16321) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.85；全局热度=0.52；炒作风险=0.00）
- [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.43；炒作风险=0.00）
- [Armil: Verifiable Recursive Self-Improvement of AI Infrastructure](https://arxiv.org/abs/2612.11567) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.42；炒作风险=0.00）

### 1.2 GPU 中心 I/O / 网络 / 存储

#### 必读
- 无。

#### 略读
- 无。

#### 关注
- [Unison: SLO-Driven Bandwidth Scheduling for Elastic LLM Serving](https://arxiv.org/abs/2612.16457v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.83；全局热度=0.42；炒作风险=0.00）
- [NOAH: Rethinking Thrashing in CXL Tiered Memory](https://arxiv.org/abs/2612.16915v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.77；全局热度=0.40；炒作风险=0.00）

### 1.3 AI 基础设施压缩 / 可靠性

#### 必读
##### 1. [Quantised GBP: Information Theoretic Compression For Multi-Robot Communication](https://arxiv.org/abs/2612.17096v1)
- 阅读优先级：必读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-10T16:57:50+00:00
- 主方向：AI 基础设施压缩 / 可靠性
- 次级标签：具身智能 / VLA / 世界模型、其他亮点、AI 系统 / HPC / 分布式训练与推理、NLP
- 依据层级：仅摘要
- 评分：个人相关度=0.85，全局热度=0.49，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Quantised GBP: Information Theoretic Compression For Multi-Robot Communication：研究论文，方向为“AI 基础设施压缩 / 可靠性”；主要线索：communication、compression、cs.IT、cs.RO。
- 问题：它关注“AI 基础设施压缩 / 可靠性”里的 communication、compression、cs.IT、cs.RO 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 communication、compression、cs.IT、cs.RO；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：必读 编辑优先级：0.81 今天安排深读。 个人相关度：0.85，研究相关度：1.00。
- 建议动作：读 PDF
- 命中关键词：communication、compression、cs.IT、cs.RO、nlp、redundancy、robot、robotics

#### 略读
- 无。

#### 关注
- [Calibrated on Average, Biased for the Class: Peer-Informed Recalibration of Knowledge-Tracing Forecasts](https://arxiv.org/abs/2612.17188v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.70；全局热度=0.40；炒作风险=0.00）

### 1.4 Agent 运行时 / RL 基础设施 / 调度

#### 必读
- 无。

#### 略读
##### 1. [Consensus-Gated Lateral Prompting for Mathematical Discovery](https://arxiv.org/abs/2612.17067v1)
- 阅读优先级：略读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-10T16:43:56+00:00
- 主方向：Agent 运行时 / RL 基础设施 / 调度
- 次级标签：具身智能 / VLA / 世界模型、Agent / 推理 / 推理时扩展 / 规划、AI 系统 / HPC / 分布式训练与推理、AI 基础设施压缩 / 可靠性
- 依据层级：仅摘要
- 评分：个人相关度=0.85，全局热度=0.52，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Consensus-Gated Lateral Prompting for Mathematical Discovery：研究论文，方向为“Agent 运行时 / RL 基础设施 / 调度”；主要线索：agent、cs.AI、cs.LG、multi-agent。
- 问题：它关注“Agent 运行时 / RL 基础设施 / 调度”里的 agent、cs.AI、cs.LG、multi-agent 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 agent、cs.AI、cs.LG、multi-agent；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：略读 编辑优先级：0.82 今天快速扫读。 个人相关度：0.85，研究相关度：0.95。
- 建议动作：快速扫读
- 命中关键词：agent、cs.AI、cs.LG、multi-agent、nlp、reasoning、reproducible、robotics

#### 关注
- [AgentOpt v0.2 Technical Report: Cost-Efficient Multi-Objective Client-Side Optimization for LLM Agent Systems](https://arxiv.org/abs/2612.17228v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.86；全局热度=0.44；炒作风险=0.00）
- [Fine-Grained Policies for Nested Control and Scoped Data Flow in AI Agents](https://arxiv.org/abs/2612.17087v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.84；全局热度=0.42；炒作风险=0.00）
- [RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems](https://arxiv.org/abs/2612.17124v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.83；全局热度=0.41；炒作风险=0.00）

### 1.5 具身智能 / VLA / 世界模型

#### 必读
##### 1. [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132v1)
- 阅读优先级：必读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-10T17:13:33+00:00
- 主方向：具身智能 / VLA / 世界模型
- 次级标签：Agent 运行时 / RL 基础设施 / 调度、其他亮点、CV、AI 系统 / HPC / 分布式训练与推理
- 依据层级：仅摘要
- 评分：个人相关度=0.88，全局热度=0.42，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.66
- 是什么：Real-Time VLAs with World Model Foresight：研究论文，方向为“具身智能 / VLA / 世界模型”；主要线索：VLA、action chunking、cs.AI、cs.CV。
- 问题：它关注“具身智能 / VLA / 世界模型”里的 VLA、action chunking、cs.AI、cs.CV 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 VLA、action chunking、cs.AI、cs.CV；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：必读 编辑优先级：0.81 今天安排深读。 个人相关度：0.88，研究相关度：1.00。
- 建议动作：读 PDF
- 命中关键词：VLA、action chunking、cs.AI、cs.CV、cs.RO、framework、inference、nlp

#### 略读
##### 1. [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/)
- 阅读优先级：略读
- 来源：BAIR Blog（一手来源；角色=机构权威来源）
- 发布时间：2026-12-04T09:00:00+00:00
- 主方向：具身智能 / VLA / 世界模型
- 次级标签：Agent / 推理 / 推理时扩展 / 规划、AI 系统 / HPC / 分布式训练与推理、上下文压缩 / 长上下文 / 记忆、CV
- 依据层级：全文
- 评分：个人相关度=1.00，全局热度=0.50，可信度=1.00，证据强度=0.95，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=1.00
- 是什么：BAIR at NeurIPS 2026 是一篇围绕 具身智能 / VLA / 世界模型 的研究或技术文章；当前本地摘要依据全文抓取内容和关键词进行归纳，核心线索包括：AI systems、RAG、VLA、agent。
- 问题：它关注 具身智能 / VLA / 世界模型 中尚未被充分解决的建模、推理、系统或评测问题；具体问题需要结合原文上下文进一步确认。
- 方法 / 贡献：它的贡献需要按正文脉络理解：先界定问题，再给出方法、系统设计、实验观察或研究范式，而不是只用关键词归类。
- 为什么对 George 重要：该来源具备全文依据，适合用作当天判断 具身智能 / VLA / 世界模型 方向变化的实质材料；个人相关度=1.00，研究相关度=1.00。
- 建议动作：快速扫读
- 命中关键词：AI systems、RAG、VLA、agent、agent benchmark、agentic、ai systems、alignment

#### 关注
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [2026 BAIR Graduate Showcase](https://bair.berkeley.edu/blog/2026/07/01/grads-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611) （关注；具身智能 / VLA / 世界模型；个人相关度=0.93；全局热度=0.45；炒作风险=0.00）

## 2. 支撑性 AI 基础方向

### 上下文 / 记忆
- [FastFrames: Video Generation at Interactive Latency](https://machinelearning.apple.com/research/fastframes-video-generation) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.65；全局热度=0.30；炒作风险=0.00）

### 通用 Agent / 推理
- [Adaptive Parallel Reasoning: The Next Paradigm in Efficient Inference Scaling](https://bair.berkeley.edu/blog/2026/05/08/adaptive-parallel-reasoning/) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.85；全局热度=0.38；炒作风险=0.00）
- [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241v1) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.82；全局热度=0.45；炒作风险=0.00）
- [B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](https://arxiv.org/abs/2612.16400) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.78；全局热度=0.50；炒作风险=0.00）

### 强化学习
- 今日无明显条目。

### 模型架构
- [Supercharging transformer residual connections](https://research.google/blog/supercharging-transformer-residual-connections/) （归档；模型架构；个人相关度=0.44；全局热度=0.40；炒作风险=0.00）
- [NVIDIA Releases New AI Models and Developer Tools to Advance Autonomous Vehicle Ecosystem](https://blogs.nvidia.com/blog/autonomous-vehicle-ecosystem-ai-models-developer-tools/) （归档；模型架构；个人相关度=0.44；全局热度=0.36；炒作风险=0.00）

### 多模态 / VLM / 计算机视觉
- [H2-DETR: Hierarchical Hybrid Vision Transformer for Real-Time Object Detection](https://arxiv.org/abs/2612.14489) （归档；CV；个人相关度=0.67；全局热度=0.53；炒作风险=0.00）
- [Towards Trustworthy Change Captioning: A Semantic-Guided Framework for Hallucination Suppression in Remote Sensing Images](https://arxiv.org/abs/2612.16118) （归档；CV；个人相关度=0.66；全局热度=0.50；炒作风险=0.00）

### NLP
- [Disentangled Deepfake Source Verification: Unified Formulation and Hyperbolic Embedding Framework](https://arxiv.org/abs/2612.17114v1) （关注；NLP；个人相关度=0.61；全局热度=0.43；炒作风险=0.00）
- [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684) （归档；NLP；个人相关度=0.56；全局热度=0.43；炒作风险=0.00）

### 开放世界 / 持续学习
- [Combinatorial grammar without lexical conservation in the Voynich codex](https://arxiv.org/abs/2612.17262v1) （关注；新类学习 / 开放世界学习；个人相关度=0.68；全局热度=0.40；炒作风险=0.00）

### 模型蒸馏
- [Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models](https://arxiv.org/abs/2612.17189v1) （关注；模型蒸馏 / 模型压缩；个人相关度=0.77；全局热度=0.42；炒作风险=0.00）
- [WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales](https://arxiv.org/abs/2612.15097) （关注；模型蒸馏 / 模型压缩；个人相关度=0.70；全局热度=0.44；炒作风险=0.00）
- [StruC: Structured SVG Generation via Contour Latent Flow](https://arxiv.org/abs/2612.15910) （关注；模型蒸馏 / 模型压缩；个人相关度=0.69；全局热度=0.51；炒作风险=0.00）

## 3. 跨方向连接

- VLA inference latency ↔ GPU serving
- robot rollout ↔ RL infrastructure
- world model simulation ↔ HPC
- KV cache ↔ storage hierarchy
- gradient compression ↔ collective communication
- agent workflow ↔ cluster scheduling
- checkpoint ↔ GDS / distributed storage

## 4. Benchmark / 数据集 / 评测

### Core Benchmarks for My Research
##### 1. [From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking](https://arxiv.org/abs/2612.17179v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](https://arxiv.org/abs/2612.17347v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces](https://arxiv.org/abs/2611.40844)
- 阅读层级：关注
- 来源：Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 4. [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://arxiv.org/abs/2612.17181)
- 阅读层级：关注
- 来源：Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 5. [DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. [DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection](https://arxiv.org/abs/2612.17277v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 2. [Generalizing Across Networks: Evaluating Model Transferability for Intrusion Detection](https://arxiv.org/abs/2612.17143v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [Open Industrial IoT Datasets for Smart Manufacturing Systems](https://arxiv.org/abs/2612.16578v1)
- 阅读层级：关注
- 来源：arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 4. [Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777)
- 阅读层级：归档
- 来源：Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：save

##### 5. [C^{3}-Edit: Rethinking Complex Instruction-Guided Image Editing across Scenes, Constraints, and Compositions](https://arxiv.org/abs/2612.16893)
- 阅读层级：归档
- 来源：Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Other Benchmarks
- 其余 10 个只进入附录标题列表：reports/appendix/2026-12-11-benchmarks.md

## 5. GitHub / 开源项目

### New / Recently Active Projects
##### 1. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-11T11:39:28+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：AI 系统 / HPC / 分布式训练与推理、Agent 运行时 / RL 基础设施 / 调度、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.81，全局热度=0.62，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：NousResearch/hermes-agent：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：GPU cluster、agent、cluster、github。
- 问题：它关注“GitHub / 开源项目推荐”里的 GPU cluster、agent、cluster、github 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.35 按 GitHub 项目动作处理。 个人相关度：0.81，研究相关度：0.95。
- 建议动作：克隆运行
- 命中关键词：GPU cluster、agent、cluster、github、github.com、gpu、open-source

##### 2. [langgenius/dify](https://github.com/langgenius/dify)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-11T11:23:04+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：Agent / 推理 / 推理时扩展 / 规划、上下文压缩 / 长上下文 / 记忆、Agent 运行时 / RL 基础设施 / 调度、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.74，全局热度=0.62，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：langgenius/dify：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：RAG、agent、agentic、framework。
- 问题：它关注“GitHub / 开源项目推荐”里的 RAG、agent、agentic、framework 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.32 按 GitHub 项目动作处理。 个人相关度：0.74，研究相关度：0.79。
- 建议动作：克隆运行
- 命中关键词：RAG、agent、agentic、framework、github、github.com、open-source、repository

##### 3. [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-07T04:14:19+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：上下文压缩 / 长上下文 / 记忆、Agent / 推理 / 推理时扩展 / 规划、Agent 运行时 / RL 基础设施 / 调度、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.64，全局热度=0.56，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：datawhalechina/hello-agents：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：RAG、agent、agentic、github。
- 问题：它关注“GitHub / 开源项目推荐”里的 RAG、agent、agentic、github 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.21 按 GitHub 项目动作处理。 个人相关度：0.64，研究相关度：0.62。
- 建议动作：克隆运行
- 命中关键词：RAG、agent、agentic、github、github.com、open-source

### Paper-linked Repos
##### 1. [Paritok-official/paritok-4b-v1](https://github.com/Paritok-official/paritok-4b-v1)
- 阅读优先级：研读代码
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-11-17T21:08:11+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：上下文压缩 / 长上下文 / 记忆、Agent / 推理 / 推理时扩展 / 规划、AI 基础设施压缩 / 可靠性、Benchmark / 数据集 / 评测、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.66，全局热度=0.51，可信度=0.88，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Paritok-official/paritok-4b-v1：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：agent、agentic、compression、context window。
- 问题：它关注“GitHub / 开源项目推荐”里的 agent、agentic、compression、context window 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：研读代码 编辑优先级：0.17 按 GitHub 项目动作处理。 个人相关度：0.66，研究相关度：0.69。
- 建议动作：研读代码
- 命中关键词：agent、agentic、compression、context window、evaluation、github、github.com、open-source

##### 2. [deepseek-ai/DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR)
- 阅读优先级：研读代码
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-01-27T03:45:14+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：Agent / 推理 / 推理时扩展 / 规划、AI 系统 / HPC / 分布式训练与推理、Benchmark / 数据集 / 评测、AI 基础设施压缩 / 可靠性、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.65，全局热度=0.45，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：deepseek-ai/DeepSeek-OCR：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：compression、environment、eval、github。
- 问题：它关注“GitHub / 开源项目推荐”里的 compression、environment、eval、github 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：研读代码 编辑优先级：0.11 按 GitHub 项目动作处理。 个人相关度：0.65，研究相关度：0.69。
- 建议动作：研读代码
- 命中关键词：compression、environment、eval、github、github.com、image、inference、open-source

##### 3. [microsoft/MInference](https://github.com/microsoft/MInference)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-11-24T00:44:48+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：上下文压缩 / 长上下文 / 记忆、模型架构、AI 系统 / HPC / 分布式训练与推理、其他亮点、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.65，全局热度=0.51，可信度=0.88，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：microsoft/MInference：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：attention、github、github.com、inference。
- 问题：它关注“GitHub / 开源项目推荐”里的 attention、github、github.com、inference 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.17 按 GitHub 项目动作处理。 个人相关度：0.65，研究相关度：0.65。
- 建议动作：克隆运行
- 命中关键词：attention、github、github.com、inference、long-context、open-source、release、sparse attention

### Evergreen Toolkits
- 今日无需要重复推荐的常青工具库。


## 6. 学者雷达

- Jeff Dean: focus=ai_systems_hpc, distributed_systems, machine_learning_systems; last_verified=2026-07-18
- Richard Sutton: focus=rl, agent_rl_infrastructure; last_verified=2026-07-18
- Torsten Hoefler: focus=ai_systems_hpc, gpu_data_path_storage, compression_reliability; last_verified=2026-07-18
- Pieter Abbeel: focus=embodied_world_models, rl; last_verified=2026-07-18
- Shunyu Yao: focus=agent_rl_infrastructure, agents; last_verified=2026-07-18
- 孙凝晖: focus=ai_systems_hpc, hpc; last_verified=2026-07-18
- 赵海睿: focus=agent_rl_infrastructure, ai_systems_hpc; last_verified=2026-07-18

## 7. 高校 / 实验室雷达

- [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.93
  - 建议行动：watch
- [ATLAS: Agentic ASR Tuning for Research Labor Scaling](https://arxiv.org/abs/2612.17287v1)
  - 学校 / 实验室：Cornell University
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.86
  - 建议行动：skim
- [MobileRUA: An Agent Framework for Household Mobile Manipulation](https://arxiv.org/abs/2612.14377)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.86
  - 建议行动：read_pdf
- [Adaptive Parallel Reasoning: The Next Paradigm in Efficient Inference Scaling](https://bair.berkeley.edu/blog/2026/05/08/adaptive-parallel-reasoning/)
  - 学校 / 实验室：UC Berkeley
  - 类型：dataset
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.85
  - 建议行动：watch
- [Steer-S1: Scaling World-Action Models via Steerability Pretraining](https://arxiv.org/abs/2612.15277)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.84
  - 建议行动：watch

## 8. 公司研究雷达

- Stanford University: focus=ai, systems, robotics; last_verified=unverified
- MIT: focus=ai_systems_hpc, robotics; last_verified=unverified
- UC Berkeley: focus=systems, ai, robotics; last_verified=unverified
- Carnegie Mellon University: focus=systems, robotics, ai; last_verified=unverified
- Tsinghua University: focus=ai_systems_hpc, ai; last_verified=unverified
- Institute of Computing Technology, CAS: focus=ai_systems_hpc, distributed_systems; last_verified=unverified
- NVIDIA Research: focus=gpu_data_path_storage, ai_systems_hpc, embodied_world_models; last_verified=unverified
- Google DeepMind: focus=ai, embodied_world_models, rl; last_verified=unverified

## 9. 学会 / 奖项 / Fellow / 领导层

### 学会
- ACM: focus=computer_science, ai_systems_hpc; last_verified=2026-07-18
- IEEE: focus=computer_science, electrical_engineering; last_verified=2026-07-18
- IEEE Computer Society: focus=ai_systems_hpc, gpu_data_path_storage; last_verified=2026-07-18
- AAAI: focus=ai, agent_rl_infrastructure; last_verified=2026-07-18
- CCF: focus=computer_science; last_verified=2026-07-18
- USENIX: focus=systems, security, storage; last_verified=2026-07-18
- SIAM: focus=hpc, scientific_computing; last_verified=2026-07-18
- ACL: focus=nlp; last_verified=2026-07-18

### 奖项与代表论文
- 今日无高相关顶会精选。

## 10. 重要会议与期刊论文

- NeurIPS: focus=not specified; last_verified=2026-07-18
- ICML: focus=not specified; last_verified=2026-07-18
- ICLR: focus=not specified; last_verified=2026-07-18
- SOSP: focus=not specified; last_verified=2026-07-18
- OSDI: focus=not specified; last_verified=2026-07-18
- FAST: focus=not specified; last_verified=2026-07-18
- SC: focus=not specified; last_verified=2026-07-18
- SIGCOMM: focus=not specified; last_verified=2026-07-18

## 11. 常青经典

### 1. [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020)（2021）
- 作者：Alec Radford、Jong Wook Kim、Chris Hallacy、Aditya Ramesh、Gabriel Goh、Sandhini Agarwal、Girish Sastry、Amanda Askell 等
- topic_tags：cv、nlp、learning_methods
- 关联方向：CV、NLP、Learning Methods / Optimization / Representation Learning
- 为什么经典：CLIP 是视觉语言对齐和开放词表识别的重要基线，适合连接今天的 open-vocabulary、multimodal 和 representation learning 工作。
- 今日新论文继承了什么问题：Real-Time VLAs with World Model Foresight；MobileRUA: An Agent Framework for Household Mobile Manipulation 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132v1)（Embodied Intelligence / VLA / World Models；连接词：vision-language）
  - [MobileRUA: An Agent Framework for Household Mobile Manipulation](https://arxiv.org/abs/2612.14377)（Embodied Intelligence / VLA / World Models；连接词：multimodal）

### 2. [Megatron-LM](https://arxiv.org/abs/1909.08053)（2019）
- 作者：Mohammad Shoeybi、Mostofa Patwary、Raul Puri、Patrick LeGresley、Jared Casper、Bryan Catanzaro
- topic_tags：ai_systems、model_architecture
- 关联方向：Model Architecture、Other Highlights
- 为什么经典：Megatron-LM 是大模型并行训练系统的代表工作，适合放在今天 AI systems、serving、inference 和训练基础设施新闻旁边重读。
- 今日新论文继承了什么问题：Real-Time VLAs with World Model Foresight；MobileRUA: An Agent Framework for Household Mobile Manipulation 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132v1)（Embodied Intelligence / VLA / World Models；连接词：inference）
  - [MobileRUA: An Agent Framework for Household Mobile Manipulation](https://arxiv.org/abs/2612.14377)（Embodied Intelligence / VLA / World Models；连接词：inference）

## 12. 反馈感知推荐

- No explicit feedback signal yet; using cold-start research profile.

## 13. 来源健康状态

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（21 条） - 时间预算已耗尽 after 21 items
- Meta AI Blog：0 items（0 条） - fetch completed with 0 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch

## 14. 采集说明

- 生成时间：2026-12-11T11:46:01.922843+00:00
- 来源数量：31
- 原始条目数：670
- 去重后条目数：555
- API 请求总数：5
- 各供应商 API 请求数：deepseek:4, kimi:1
- 缓存命中：0
- 缓存未命中：4
- Benchmark 附录：reports/appendix/2026-12-11-benchmarks.md

- 报告路径：reports/daily/2026/12/2026-12-11.md
- 上一份报告链接：reports/daily/2026/12/2026-12-10.md
