# AI Research Radar - 2026-12-22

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

- 最重要方向：AI 基础设施压缩 / 可靠性
- 必读数量：3（RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone；MiroHOI: From Multi-View Human-Object Interaction to Cross-Embodiment Robot Learning；Modeling Temporal and Semantic Contradictions in Bangla YouTube Clickbait）
- 略读数量：8（Hardening Neural Networks for Space；Learning Continually from Inference Compute；LiveAct: A Lightweight Agentic Full-Duplex Speech-to-Speech Framework；BAIR at CDC 2026；GEAR: Co-evolving Grounded VLM Agents with Environment-Aligned Rubrics）
- 关注数量：12（BAIR at NeurIPS 2026；BAIR at CoRL 2026；Many Steps, One Pass: Latent Trajectory Simulation for Efficient LiDAR Scene Completion；Runtime Intervention for Reliable Coding Agents；ShiftBack: Coordinated Spatial and Visual Correction for Imitation-Learned Robot Manipulation）
- 关键词：nlp、benchmark、attention、cs.AI、robotics、detection、berkeley.edu、environment
- 判断：今日主线：模型压缩的关注点从单纯变小转向保留推理结构、排序一致性和部署可用性；同时 长上下文方向正在把上下文压缩、KV cache 复用和 agent 状态管理合并考虑。

## 1. 核心研究方向

### 1.1 AI 系统 / HPC / 分布式训练与推理

#### 必读
- 无。

#### 略读
##### 1. [Hardening Neural Networks for Space](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/)
- 阅读优先级：略读
- 来源：BAIR Blog（一手来源；角色=机构权威来源）
- 发布时间：2026-12-21T21:30:00+00:00
- 主方向：AI 系统 / HPC / 分布式训练与推理
- 次级标签：CV、GPU 中心 I/O / 网络 / 存储、AI 基础设施压缩 / 可靠性、其他亮点
- 依据层级：全文
- 评分：个人相关度=0.85，全局热度=0.53，可信度=1.00，证据强度=0.95，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Hardening Neural Networks for Space 是一篇围绕 AI 系统 / HPC / 分布式训练与推理 的研究或技术文章；当前本地摘要依据全文抓取内容和关键词进行归纳，核心线索包括：alignment、berkeley.edu、cluster、detection。
- 问题：它关注 AI 系统 / HPC / 分布式训练与推理 中尚未被充分解决的建模、推理、系统或评测问题；具体问题需要结合原文上下文进一步确认。
- 方法 / 贡献：它的贡献需要按正文脉络理解：先界定问题，再给出方法、系统设计、实验观察或研究范式，而不是只用关键词归类。
- 为什么对 George 重要：该来源具备全文依据，适合用作当天判断 AI 系统 / HPC / 分布式训练与推理 方向变化的实质材料；个人相关度=0.85，研究相关度=0.95。
- 建议动作：快速扫读
- 命中关键词：alignment、berkeley.edu、cluster、detection、fault tolerance、gpu、image、inference

#### 关注
- [Rosace: Serving Many Few-Step Diffusion Models for Image Generation and Editing](https://arxiv.org/abs/2612.32299v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.39；炒作风险=0.00）
- [MoE-Suika: Reusing Quantized Draft Weights for Lossless MoE Expert Offloading](https://arxiv.org/abs/2612.32217v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.48；炒作风险=0.00）
- [ElasticSched: SLO-Aware Spatio-Temporal Scheduling for Concurrent Edge GPU Inference](https://arxiv.org/abs/2612.32288v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.81；全局热度=0.51；炒作风险=0.00）

### 1.2 GPU 中心 I/O / 网络 / 存储

#### 必读
- 无。

#### 略读
- 无。

#### 关注
- [NEAT: A Decentralized High-Performance Cross-Chain Bridge](https://arxiv.org/abs/2612.32360v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.76；全局热度=0.38；炒作风险=0.00）
- [PRIDE: Policy-Driven Replication in a Decentralized Environment](https://arxiv.org/abs/2612.31768v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.76；全局热度=0.38；炒作风险=0.00）
- [Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation in Language Model Merging](https://arxiv.org/abs/2612.30467) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.76；全局热度=0.45；炒作风险=0.00）

### 1.3 AI 基础设施压缩 / 可靠性

#### 必读
##### 1. [RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone](https://arxiv.org/abs/2612.32443v1)
- 阅读优先级：必读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-19T17:45:26+00:00
- 主方向：AI 基础设施压缩 / 可靠性
- 次级标签：具身智能 / VLA / 世界模型、Agent 运行时 / RL 基础设施 / 调度、AI 系统 / HPC / 分布式训练与推理、上下文压缩 / 长上下文 / 记忆
- 依据层级：仅摘要
- 评分：个人相关度=0.86，全局热度=0.48，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone：研究论文，方向为“AI 基础设施压缩 / 可靠性”；主要线索：KV cache、KV cache compression、attention、compression。
- 问题：它关注“AI 基础设施压缩 / 可靠性”里的 KV cache、KV cache compression、attention、compression 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 KV cache、KV cache compression、attention、compression；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：必读 编辑优先级：0.80 今天安排深读。 个人相关度：0.86，研究相关度：1.00。
- 建议动作：读 PDF
- 命中关键词：KV cache、KV cache compression、attention、compression、cs.AI、cs.LG、distillation、kv cache

#### 略读
- 无。

#### 关注
- [Do Compress, Feel Uncompressed: Aggressive Communication Compression via Double Momentum](https://arxiv.org/abs/2612.32490v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.84；全局热度=0.47；炒作风险=0.00）
- [From Causal Fragility to Causal Resilience: Enhancing Jailbreak Transferability](https://arxiv.org/abs/2612.32216v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.80；全局热度=0.37；炒作风险=0.00）
- [Designing Rate-Compatible Code Families with Reinforcement Learning](https://arxiv.org/abs/2612.32255v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.77；全局热度=0.38；炒作风险=0.00）

### 1.4 Agent 运行时 / RL 基础设施 / 调度

#### 必读
- 无。

#### 略读
- 无。

#### 关注
- [Runtime Intervention for Reliable Coding Agents](https://arxiv.org/abs/2612.32257v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.85；全局热度=0.40；炒作风险=0.00）
- [PATH-GRPO: Placement-Aware Teacher Hinting for Data-Scarce Multi-Turn Agents](https://arxiv.org/abs/2612.32529v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.83；全局热度=0.40；炒作风险=0.00）
- [What In-Context Reinforcement Learners Infer About Unseen Tasks](https://arxiv.org/abs/2612.32402v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.82；全局热度=0.40；炒作风险=0.00）

### 1.5 具身智能 / VLA / 世界模型

#### 必读
##### 1. [MiroHOI: From Multi-View Human-Object Interaction to Cross-Embodiment Robot Learning](https://arxiv.org/abs/2612.32280v1)
- 阅读优先级：必读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-19T15:23:18+00:00
- 主方向：具身智能 / VLA / 世界模型
- 次级标签：CV、其他亮点、NLP
- 依据层级：仅摘要
- 评分：个人相关度=0.91，全局热度=0.38，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.88
- 是什么：MiroHOI: From Multi-View Human-Object Interaction to Cross-Embodiment Robot Learning：研究论文，方向为“具身智能 / VLA / 世界模型”；主要线索：VLA、cross-embodiment、cs.CV、cs.RO。
- 问题：它关注“具身智能 / VLA / 世界模型”里的 VLA、cross-embodiment、cs.CV、cs.RO 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 VLA、cross-embodiment、cs.CV、cs.RO；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：必读 编辑优先级：0.80 今天安排深读。 个人相关度：0.91，研究相关度：1.00。
- 建议动作：读 PDF
- 命中关键词：VLA、cross-embodiment、cs.CV、cs.RO、embodied intelligence、nlp、robot、robot learning

#### 略读
- 无。

#### 关注
- [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.99；全局热度=0.45；炒作风险=0.00）
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [Many Steps, One Pass: Latent Trajectory Simulation for Efficient LiDAR Scene Completion](https://arxiv.org/abs/2612.32394v1) （关注；具身智能 / VLA / 世界模型；个人相关度=0.86；全局热度=0.42；炒作风险=0.00）

## 2. 支撑性 AI 基础方向

### 上下文 / 记忆
- 无。

### 通用 Agent / 推理
- [Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets](https://arxiv.org/abs/2612.29781) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.81；全局热度=0.47；炒作风险=0.00）
- [Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness](https://arxiv.org/abs/2612.30218) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.81；全局热度=0.47；炒作风险=0.00）
- [Semantic dynamics of LLM agent populations as an early warning of hidden cooperation](https://arxiv.org/abs/2612.32309v1) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.80；全局热度=0.50；炒作风险=0.00）

### 强化学习
- [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo/) （关注；RL；个人相关度=0.81；全局热度=0.45；炒作风险=0.00）
- [RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking](https://arxiv.org/abs/2612.29448) （归档；RL；个人相关度=0.66；全局热度=0.46；炒作风险=0.00）

### 模型架构
- [Supercharging transformer residual connections](https://research.google/blog/supercharging-transformer-residual-connections/) （归档；模型架构；个人相关度=0.44；全局热度=0.40；炒作风险=0.00）
- [NVIDIA Releases New AI Models and Developer Tools to Advance Autonomous Vehicle Ecosystem](https://blogs.nvidia.com/blog/autonomous-vehicle-ecosystem-ai-models-developer-tools/) （归档；模型架构；个人相关度=0.44；全局热度=0.36；炒作风险=0.00）

### 多模态 / VLM / 计算机视觉
- [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/) （关注；CV；个人相关度=0.74；全局热度=0.43；炒作风险=0.00）
- [GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors](https://arxiv.org/abs/2612.22925) （归档；CV；个人相关度=0.63；全局热度=0.42；炒作风险=0.00）

### NLP
- [An Optimized Tokenization Method for Turkish Based on Frequency and Morphological Rules](https://arxiv.org/abs/2612.32311v1) （关注；NLP；个人相关度=0.71；全局热度=0.39；炒作风险=0.00）
- [MANTA: Information-Adaptive Context Compression via Matryoshka Tokens and Tolerance-Conditioned Allocation](https://arxiv.org/abs/2612.32455v1) （关注；NLP；个人相关度=0.63；全局热度=0.39；炒作风险=0.00）

### 开放世界 / 持续学习
- 无。

### 模型蒸馏
- [jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities](https://arxiv.org/abs/2612.31221) （关注；模型蒸馏 / 模型压缩；个人相关度=0.76；全局热度=0.46；炒作风险=0.00）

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
##### 1. [Evaluating the Resilience of Quantized DNN Models under Microscaling Data Formats](https://arxiv.org/abs/2612.32523v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [EgoChem: Egocentric Video Dataset and Benchmark for Real-World Chemical Experiment Understanding](https://arxiv.org/abs/2612.32243v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication](https://arxiv.org/abs/2612.19738)
- 阅读层级：关注
- 来源：Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 4. [Spatial Heterogeneity That Matters: An Application-Oriented Benchmark for Mobile Traffic Modeling](https://arxiv.org/abs/2612.31914v1)
- 阅读层级：关注
- 来源：arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 5. [Enrichment of the HEPscore Benchmark by Energy Consumption Assessment](https://arxiv.org/abs/2612.30449v1)
- 阅读层级：关注
- 来源：arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. [A Concept-Based Interpretability Benchmark for Pathology Foundation Models](https://arxiv.org/abs/2612.32435v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 2. [IndicSwipe-v2: A High-Performance, On-Device Gesture Typing Mobile Keyboard for 22 Indian Languages](https://arxiv.org/abs/2612.32308v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [Starlink in a Box: A Statistical Evaluation Framework for Testing Congestion Control](https://arxiv.org/abs/2612.30437v1)
- 阅读层级：关注
- 来源：arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 4. [Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content](https://arxiv.org/abs/2612.32301v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于多模态泛化或跨域评测设计参考。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 5. [Aligning Parallel Literary Texts: Construction and Evaluation of a Marathi--English Corpus](https://arxiv.org/abs/2612.32498v1)
- 阅读层级：归档
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

### Other Benchmarks
- 其余 8 个只进入附录标题列表：reports/appendix/2026-12-22-benchmarks.md

## 5. GitHub / 开源项目

### New / Recently Active Projects
##### 1. [langgenius/dify](https://github.com/langgenius/dify)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-22T03:25:36+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：Agent / 推理 / 推理时扩展 / 规划、上下文压缩 / 长上下文 / 记忆、Agent 运行时 / RL 基础设施 / 调度、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.74，全局热度=0.62，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：langgenius/dify：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：RAG、agent、agentic、framework。
- 问题：它关注“GitHub / 开源项目推荐”里的 RAG、agent、agentic、framework 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.31 按 GitHub 项目动作处理。 个人相关度：0.74，研究相关度：0.77。
- 建议动作：克隆运行
- 命中关键词：RAG、agent、agentic、framework、github、github.com、open-source、workflow

##### 2. [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-22T03:03:37+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：上下文压缩 / 长上下文 / 记忆、Benchmark / 数据集 / 评测、Agent 运行时 / RL 基础设施 / 调度、其他亮点、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.67，全局热度=0.62，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Shubhamsaboo/awesome-llm-apps：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：RAG、agent、eval、github。
- 问题：它关注“GitHub / 开源项目推荐”里的 RAG、agent、eval、github 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.28 按 GitHub 项目动作处理。 个人相关度：0.67，研究相关度：0.65。
- 建议动作：克隆运行
- 命中关键词：RAG、agent、eval、github、github.com、open source、open-source、security

##### 3. [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-16T08:31:49+00:00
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
- 评分：个人相关度=0.66，全局热度=0.48，可信度=0.88，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Paritok-official/paritok-4b-v1：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：agent、agentic、compression、context window。
- 问题：它关注“GitHub / 开源项目推荐”里的 agent、agentic、compression、context window 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：研读代码 编辑优先级：0.14 按 GitHub 项目动作处理。 个人相关度：0.66，研究相关度：0.69。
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

- [Hardening Neural Networks for Space](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/)
  - 学校 / 实验室：UC Berkeley
  - 类型：blog
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：AI 系统 / HPC / 分布式训练与推理，personal 0.85
  - 建议行动：skim
- [Learning Continually from Inference Compute](https://bair.berkeley.edu/blog/2026/12/21/population-serving/)
  - 学校 / 实验室：UC Berkeley
  - 类型：dataset
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.84
  - 建议行动：skim
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](https://bair.berkeley.edu/blog/2026/12/02/peel/)
  - 学校 / 实验室：UC Berkeley
  - 类型：blog
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.84
  - 建议行动：watch
- [Native-RUA: Learning to Use Robots Beyond Action Policies](https://arxiv.org/abs/2612.28879)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.83
  - 建议行动：watch
- [COMPASS: A Human-in-the-Loop Framework for Academic Advising in Computing](https://arxiv.org/abs/2612.32342v1)
  - 学校 / 实验室：Meta AI
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.81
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

### 1. [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)（2021）
- 作者：Edward J. Hu、Yelong Shen、Phillip Wallis、Zeyuan Allen-Zhu、Yuanzhi Li、Shean Wang、Lu Wang、Weizhu Chen
- topic_tags：model_distillation、model_compression、efficient_training
- 关联方向：Model Distillation / Model Compression / Efficient Training
- 为什么经典：LoRA 是低秩适配的代表工作，常被用来理解参数高效训练、压缩部署和小模型微调的工程取舍。
- 今日新论文继承了什么问题：RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone 继承了经典压缩/蒸馏工作的问题：如何在更低计算成本下保留教师模型能力。
- 它挑战了什么经典假设：它挑战只做 logits matching 或静态小模型压缩的假设，转向轨迹、扩散过程、排序一致性和部署约束。
- 它推进到什么新场景：新场景扩展到 few-step diffusion、VLM 预训练、量化剪枝和推理服务优化。
- 相关今日条目：
  - [RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone](https://arxiv.org/abs/2612.32443v1)（Compression / Reliability for AI Infrastructure；连接词：quantization）

### 2. [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)（2020）
- 作者：Patrick Lewis、Ethan Perez、Aleksandra Piktus、Fabio Petroni、Vladimir Karpukhin、Naman Goyal、Heinrich Kuttler、Mike Lewis 等
- topic_tags：context_compression、long_context、nlp
- 关联方向：Context Compression / Long Context / Memory、NLP
- 为什么经典：RAG 把参数记忆和外部检索连接起来，是理解今天检索增强、agent memory、记忆有效性和上下文预算取舍的关键参照。
- 今日新论文继承了什么问题：Modeling Temporal and Semantic Contradictions in Bangla YouTube Clickbait 延续了经典工作里的核心问题：有限上下文、外部记忆与状态复用如何支撑更长程的推理。
- 它挑战了什么经典假设：它挑战的是静态检索、固定窗口或只读记忆的假设，转向会随新证据更新的工作记忆和缓存管理。
- 它推进到什么新场景：新场景从语言建模推进到 agent memory、动态 workflow 和长上下文服务系统。
- 预备知识：了解 seq2seq、dense retrieval 和生成式问答。
- 相关今日条目：
  - [Modeling Temporal and Semantic Contradictions in Bangla YouTube Clickbait](https://arxiv.org/abs/2612.32483v1)（Embodied Intelligence / VLA / World Models；连接词：summarization）

## 12. 反馈感知推荐

- No explicit feedback signal yet; using cold-start research profile.

## 13. 来源健康状态

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（24 条） - 时间预算已耗尽 after 24 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch
- Latent Space：0 items（0 条） - fetch completed with 0 items

## 14. 采集说明

- 生成时间：2026-12-22T03:30:49.447280+00:00
- 来源数量：31
- 原始条目数：675
- 去重后条目数：558
- API 请求总数：5
- 各供应商 API 请求数：deepseek:4, kimi:1
- 缓存命中：0
- 缓存未命中：4
- Benchmark 附录：reports/appendix/2026-12-22-benchmarks.md

- 报告路径：reports/daily/2026/12/2026-12-22.md
- 上一份报告链接：reports/daily/2026/12/2026-12-21.md
