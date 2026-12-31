# AI Research Radar - 2026-12-31

- 研究画像：George Research Profile v2
- 总结模式：单模型
- 供应商：deepseek
- 模型：deepseek-v4-flash

- LLM 总结调用次数：2
- 估算成本：RMB 0.0 / 1.0
- 最近一次 LLM 错误：provider=kimi; model=moonshot-v1-8k; base_url=https://api.moonshot.cn/v1; HTTP status=401; error={"error":{"message":"Incorrect API key provided","type":"incorrect_api_key_error"}}
- 已禁用供应商：deepseek, kimi
- 原因：deepseek:insufficient_balance, kimi:unauthorized



## 0. 每日概览

- 最重要方向：Agent 运行时 / RL 基础设施 / 调度
- 必读数量：1（Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets）
- 略读数量：8（VEIL: Visual-State Early-Anchor Stabilization for Identity Leakage Suppression；Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems；Block Recurrent Full-Bandwidth Transformer；BAIR at CDC 2026；PATCH: Patch Attacks, Transfer, Controls, and Hardening）
- 关注数量：12（BAIR at NeurIPS 2026；BAIR at CoRL 2026；MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction；Moodist: GPU Collectives as CPU-Driven Compiled Plans；TideWAM: A Lightweight World-Action Model with Dynamic Memory Routing for Robotic Manipulation）
- 关键词：nlp、agent、robotics、cs.AI、cs.CV、cs.LG、multimodal、attention
- 判断：今日主线：长上下文方向正在把上下文压缩、KV cache 复用和 agent 状态管理合并考虑。

## 1. 核心研究方向

### 1.1 AI 系统 / HPC / 分布式训练与推理

#### 必读
- 无。

#### 略读
##### 1. [Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems](https://arxiv.org/abs/2612.47747v1)
- 阅读优先级：略读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-30T04:43:46+00:00
- 主方向：AI 系统 / HPC / 分布式训练与推理
- 次级标签：具身智能 / VLA / 世界模型、Agent 运行时 / RL 基础设施 / 调度、上下文压缩 / 长上下文 / 记忆、Agent / 推理 / 推理时扩展 / 规划
- 依据层级：仅摘要
- 评分：个人相关度=0.85，全局热度=0.43，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Placement, Not Variance: Redefining the Axis of Security for Multi-Agent AI Systems：研究论文，方向为“AI 系统 / HPC / 分布式训练与推理”；主要线索：AI systems、agent、agent memory、ai systems。
- 问题：它关注“AI 系统 / HPC / 分布式训练与推理”里的 AI systems、agent、agent memory、ai systems 等问题。
- 方法 / 贡献：摘要可确认它偏向评测或数据构建；具体任务定义、指标和样本规模需读原文确认。
- 为什么对 George 重要：阅读优先级：略读 编辑优先级：0.80 今天快速扫读。 个人相关度：0.85，研究相关度：1.00。
- 建议动作：快速扫读
- 命中关键词：AI systems、agent、agent memory、ai systems、cs.AI、evaluation、multi-agent、nlp

#### 关注
- [Moodist: GPU Collectives as CPU-Driven Compiled Plans](https://arxiv.org/abs/2612.45769v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.86；全局热度=0.50；炒作风险=0.00）
- [Hardening Neural Networks for Space](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.42；炒作风险=0.00）
- [Reducing the Latency and Communication of Fault Tolerant Fast Matrix Multiplication Algorithms](https://arxiv.org/abs/2612.46330v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.38；炒作风险=0.00）

### 1.2 GPU 中心 I/O / 网络 / 存储

#### 必读
- 无。

#### 略读
- 无。

#### 关注
- [Parallel Jellyfish Merkle Tree Construction and Storage for Blockchain State Commitment](https://arxiv.org/abs/2612.47003v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.76；全局热度=0.38；炒作风险=0.00）
- [Energy-efficient SDN routing with deep learning for data center networks](https://arxiv.org/abs/2612.45731v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.76；全局热度=0.38；炒作风险=0.00）
- [Precise Measurement of Real-Time Video Conferencing User Experience with Only Volumetric Characteristics](https://arxiv.org/abs/2612.47700v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.74；全局热度=0.42；炒作风险=0.00）

### 1.3 AI 基础设施压缩 / 可靠性

#### 必读
- 无。

#### 略读
- 无。

#### 关注
- [A Mathematical Theory of AI Flow for Communication](https://arxiv.org/abs/2612.47569v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.83；全局热度=0.41；炒作风险=0.00）
- [LLM Agents Recover from Silent Tool Failures When Told or When They Know Better](https://arxiv.org/abs/2612.47719v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.81；全局热度=0.42；炒作风险=0.00）
- [MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://arxiv.org/abs/2612.45943) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.80；全局热度=0.51；炒作风险=0.00）

### 1.4 Agent 运行时 / RL 基础设施 / 调度

#### 必读
##### 1. [Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets](https://arxiv.org/abs/2612.47674v1)
- 阅读优先级：必读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-30T03:34:54+00:00
- 主方向：Agent 运行时 / RL 基础设施 / 调度
- 次级标签：GPU 中心 I/O / 网络 / 存储、AI 系统 / HPC / 分布式训练与推理、具身智能 / VLA / 世界模型、AI 基础设施压缩 / 可靠性
- 依据层级：仅摘要
- 评分：个人相关度=0.87，全局热度=0.54，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets：研究论文，方向为“Agent 运行时 / RL 基础设施 / 调度”；主要线索：KV cache、NVMe、PCIe、SLO。
- 问题：它关注“Agent 运行时 / RL 基础设施 / 调度”里的 KV cache、NVMe、PCIe、SLO 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 KV cache、NVMe、PCIe、SLO；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：必读 编辑优先级：0.83 今天安排深读。 个人相关度：0.87，研究相关度：1.00。
- 建议动作：读 PDF
- 命中关键词：KV cache、NVMe、PCIe、SLO、VLM、agent、cs.AI、cs.DC

#### 略读
- 无。

#### 关注
- [DefCode: Defensive Decoy Code Injections Against Autonomous Binary Exploitation Systems](https://arxiv.org/abs/2612.47482v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.84；全局热度=0.39；炒作风险=0.00）
- [TraceVista: Understanding Agent Trajectories through Hierarchical Cognitive Compression](https://arxiv.org/abs/2612.47526v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.83；全局热度=0.41；炒作风险=0.00）
- [SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search](https://arxiv.org/abs/2612.44936) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.79；全局热度=0.48；炒作风险=0.00）

### 1.5 具身智能 / VLA / 世界模型

#### 必读
- 无。

#### 略读
##### 1. [VEIL: Visual-State Early-Anchor Stabilization for Identity Leakage Suppression](https://arxiv.org/abs/2612.47676v1)
- 阅读优先级：略读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-30T03:36:08+00:00
- 主方向：具身智能 / VLA / 世界模型
- 次级标签：AI 基础设施压缩 / 可靠性、AI 系统 / HPC / 分布式训练与推理、Agent 运行时 / RL 基础设施 / 调度、CV
- 依据层级：仅摘要
- 评分：个人相关度=0.85，全局热度=0.44，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：VEIL: Visual-State Early-Anchor Stabilization for Identity Leakage Suppression：研究论文，方向为“具身智能 / VLA / 世界模型”；主要线索：attention、cs.CV、cs.LG、diffusion。
- 问题：它关注“具身智能 / VLA / 世界模型”里的 attention、cs.CV、cs.LG、diffusion 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 attention、cs.CV、cs.LG、diffusion；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：略读 编辑优先级：0.80 今天快速扫读。 个人相关度：0.85，研究相关度：0.97。
- 建议动作：快速扫读
- 命中关键词：attention、cs.CV、cs.LG、dataset、diffusion、github、image、nlp

##### 2. [Block Recurrent Full-Bandwidth Transformer](https://arxiv.org/abs/2612.47666v1)
- 阅读优先级：略读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-30T03:29:35+00:00
- 主方向：具身智能 / VLA / 世界模型
- 次级标签：Agent 运行时 / RL 基础设施 / 调度、AI 系统 / HPC / 分布式训练与推理、AI 基础设施压缩 / 可靠性、模型架构
- 依据层级：仅摘要
- 评分：个人相关度=0.84，全局热度=0.50，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Block Recurrent Full-Bandwidth Transformer：研究论文，方向为“具身智能 / VLA / 世界模型”；主要线索：attention、cs.AI、cs.CL、cs.LG。
- 问题：它关注“具身智能 / VLA / 世界模型”里的 attention、cs.AI、cs.CL、cs.LG 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 attention、cs.AI、cs.CL、cs.LG；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：略读 编辑优先级：0.81 今天快速扫读。 个人相关度：0.84，研究相关度：0.97。
- 建议动作：快速扫读
- 命中关键词：attention、cs.AI、cs.CL、cs.LG、inference、nlp、recurrent、robotics

#### 关注
- [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.99；全局热度=0.45；炒作风险=0.00）
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [TideWAM: A Lightweight World-Action Model with Dynamic Memory Routing for Robotic Manipulation](https://arxiv.org/abs/2612.47704v1) （关注；具身智能 / VLA / 世界模型；个人相关度=0.84；全局热度=0.42；炒作风险=0.00）

## 2. 支撑性 AI 基础方向

### 上下文 / 记忆
- [HyperCLOVA X OMNI: Orchestrating Helpful and Reliable Agents for Real-World Services](https://arxiv.org/abs/2612.43893) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.75；全局热度=0.53；炒作风险=0.00）
- [TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models](https://arxiv.org/abs/2612.46070) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.64；全局热度=0.49；炒作风险=0.00）

### 通用 Agent / 推理
- [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.87；全局热度=0.45；炒作风险=0.00）
- [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.83；全局热度=0.44；炒作风险=0.00）
- [GeoExperts: Scaling Global Geocoding with Region-Aware LoRA Experts](https://arxiv.org/abs/2612.41775) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.80；全局热度=0.48；炒作风险=0.00）

### 强化学习
- [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo/) （关注；RL；个人相关度=0.81；全局热度=0.45；炒作风险=0.00）
- [MiniCPM-V 4.5: Cooking Efficient MLLMs via Architecture, Data, and Training Recipe](https://arxiv.org/abs/2509.18154) （归档；RL；个人相关度=0.51；全局热度=0.42；炒作风险=0.00）

### 模型架构
- [Astreon: Sensor-Agnostic Self-Supervised Learning for Multi-Band Astronomical Imaging](https://arxiv.org/abs/2612.45362) （归档；模型架构；个人相关度=0.57；全局热度=0.46；炒作风险=0.00）
- [One Model to Rig Them All: Diverse Skeleton Rigging with UniRig](https://arxiv.org/abs/2504.12451) （归档；模型架构；个人相关度=0.46；全局热度=0.42；炒作风险=0.00）

### 多模态 / VLM / 计算机视觉
- [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/) （关注；CV；个人相关度=0.74；全局热度=0.43；炒作风险=0.00）
- [DesignX: Coding and Generation for Recommendation-Based Visual Design](https://arxiv.org/abs/2612.43775) （关注；CV；个人相关度=0.70；全局热度=0.50；炒作风险=0.00）

### NLP
- [Where Multilingual Rule Portability Fractures: Which Directives Survive Translation and Which Stop Binding?](https://arxiv.org/abs/2612.47707v1) （关注；NLP；个人相关度=0.66；全局热度=0.52；炒作风险=0.00）
- [SLMesh Guard: A Small-Model Security Gateway for AI Agents, With a Study of Prompt-Injection Detection on Tool Calls](https://arxiv.org/abs/2612.47444v1) （关注；NLP；个人相关度=0.64；全局热度=0.40；炒作风险=0.00）

### 开放世界 / 持续学习
- 无。

### 模型蒸馏
- [Recovering Pruned MoEs by Adapting Expert Outputs](https://arxiv.org/abs/2612.47585v1) （关注；模型蒸馏 / 模型压缩；个人相关度=0.83；全局热度=0.42；炒作风险=0.00）
- [FlashLVSM: A Constant-Time View-Synthesis Transformer](https://arxiv.org/abs/2612.46632) （关注；模型蒸馏 / 模型压缩；个人相关度=0.63；全局热度=0.49；炒作风险=0.00）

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
##### 1. [Goodhart's Law in Performance Benchmarks: Measuring and Mitigating Software Overoptimization](https://arxiv.org/abs/2612.47603v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [Evaluating attribution models and tools for software energy consumption at virtual machine, container, process, and transaction levels](https://arxiv.org/abs/2612.47358v1)
- 阅读层级：关注
- 来源：arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [ASTRA-bench: Evaluating Tool-Use Agent Reasoning and Action Planning with Personal User Context](https://machinelearning.apple.com/research/astra-bench)
- 阅读层级：关注
- 来源：Apple Machine Learning Research
- 证据来源：全文
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. [Search, Then Race: A Simulation-Optimization Approach to Hyperparameter Tuning under Evaluation Noise](https://arxiv.org/abs/2612.47502v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 2. [ScheduleBench: Evaluating LLM-Generated Real-Time Schedulers](https://arxiv.org/abs/2612.47509v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [What Honest Evaluation Changes in Few-View Gaussian Splatting: Poses, Protocols and Geometry](https://arxiv.org/abs/2612.47553v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 4. [Identical Schedules with Different Accuracy: Evaluation of Time Quantum Prediction for Round Robin Scheduling Using Cluster Traces](https://arxiv.org/abs/2612.45606v1)
- 阅读层级：关注
- 来源：arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 5. [Benchmark Choices Can Reverse Detector Rankings: A Measurement Study of Network Intrusion Detection](https://arxiv.org/abs/2612.46376v1)
- 阅读层级：关注
- 来源：arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

### Other Benchmarks
- 其余 12 个只进入附录标题列表：reports/appendix/2026-12-31-benchmarks.md

## 5. GitHub / 开源项目

### New / Recently Active Projects
##### 1. [langgenius/dify](https://github.com/langgenius/dify)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-30T15:26:10+00:00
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
- 发布时间：2026-12-31T00:09:29+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：上下文压缩 / 长上下文 / 记忆、Agent 运行时 / RL 基础设施 / 调度、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.65，全局热度=0.62，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：Shubhamsaboo/awesome-llm-apps：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：RAG、agent、github、github.com。
- 问题：它关注“GitHub / 开源项目推荐”里的 RAG、agent、github、github.com 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.28 按 GitHub 项目动作处理。 个人相关度：0.65，研究相关度：0.62。
- 建议动作：克隆运行
- 命中关键词：RAG、agent、github、github.com、open source、open-source

##### 3. [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-16T08:31:49+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：上下文压缩 / 长上下文 / 记忆、Agent / 推理 / 推理时扩展 / 规划、Agent 运行时 / RL 基础设施 / 调度、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.62，全局热度=0.51，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：datawhalechina/hello-agents：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：RAG、agent、agentic、github。
- 问题：它关注“GitHub / 开源项目推荐”里的 RAG、agent、agentic、github 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.16 按 GitHub 项目动作处理。 个人相关度：0.62，研究相关度：0.62。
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

##### 3. [rednote-machine-learning/RedKnot](https://github.com/rednote-machine-learning/RedKnot)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-29T12:46:41+00:00
- 主方向：GitHub / 开源项目推荐
- 次级标签：Agent 运行时 / RL 基础设施 / 调度、上下文压缩 / 长上下文 / 记忆、AI 系统 / HPC / 分布式训练与推理、Benchmark / 数据集 / 评测、工具库
- 依据层级：仓库 README
- 评分：个人相关度=0.77，全局热度=0.59，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：rednote-machine-learning/RedKnot：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：agent、framework、github、github.com。
- 问题：它关注“GitHub / 开源项目推荐”里的 agent、framework、github、github.com 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.30 按 GitHub 项目动作处理。 个人相关度：0.77，研究相关度：0.87。
- 建议动作：克隆运行
- 命中关键词：agent、benchmark、framework、github、github.com、long-context、open-source、release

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

- [Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets](https://arxiv.org/abs/2612.47674v1)
  - 学校 / 实验室：Harbin Institute of Technology
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent 运行时 / RL 基础设施 / 调度，personal 0.87
  - 建议行动：read_pdf
- [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.87
  - 建议行动：watch
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](https://bair.berkeley.edu/blog/2026/12/02/peel/)
  - 学校 / 实验室：UC Berkeley
  - 类型：blog
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.84
  - 建议行动：watch
- [PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps](https://arxiv.org/abs/2612.43639)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.83
  - 建议行动：watch
- [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.83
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
- 今日新论文继承了什么问题：Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [Elastic Unified-Memory Co-Packing: Bidirectional KV-Sandbox Slab Swapping and Lifecycle-Aware Admission for Local AI Agent Fleets](https://arxiv.org/abs/2612.47674v1)（Agent Runtime / RL Infrastructure / Scheduling；连接词：multimodal）

## 12. 反馈感知推荐

- No explicit feedback signal yet; using cold-start research profile.

## 13. 来源健康状态

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（23 条） - 时间预算已耗尽 after 23 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch

## 14. 采集说明

- 生成时间：2026-12-31T02:59:26.545614+00:00
- 来源数量：32
- 原始条目数：690
- 去重后条目数：573
- API 请求总数：2
- 各供应商 API 请求数：deepseek:1, kimi:1
- 缓存命中：0
- 缓存未命中：6
- Benchmark 附录：reports/appendix/2026-12-31-benchmarks.md

- 报告路径：reports/daily/2026/12/2026-12-31.md
- 上一份报告链接：reports/daily/2026/12/2026-12-30.md
