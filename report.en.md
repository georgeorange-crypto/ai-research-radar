# AI Research Radar - 2027-01-01

- Profile: George Research Profile v2
- Summary mode: single
- Provider: deepseek
- Model: deepseek-v4-flash

- LLM summary calls: 2
- Estimated cost: RMB 0.0 / 1.0
- Last LLM error: provider=kimi; model=moonshot-v1-8k; base_url=https://api.moonshot.cn/v1; HTTP status=401; error={"error":{"message":"Incorrect API key provided","type":"incorrect_api_key_error"}}
- provider_disabled: deepseek, kimi
- reason: deepseek:insufficient_balance, kimi:unauthorized



## 0. Daily Overview

- Most important direction: Embodied Intelligence / VLA / World Models
- Must Read count: 3 (WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model; AQSpike: Efficient FPGA Hardware Generation for Spiking Neural Networks; A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision)
- Skim count: 8 (OccluAfford: Structure-Aware Affordance Learning for Deformable Object Manipulation under Self-Occlusion; Omni Agents' Last Exam; BAIR at CDC 2026; ReCast: Compressing Recurrent Checkpoints with Three Inputs; Learning Continually from Inference Compute)
- Watch count: 12 (BAIR at NeurIPS 2026; BAIR at CoRL 2026; MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction; ZYT-MoBoT-0.5: A Generalist Robot Mobility System; SMART: Verifiable LLM-Agent Calculations for Interacting Electrons in Low-Dimensional Materials)
- Keywords: framework, evaluation, nlp, attention, open-source, robot, visual, benchmark
- Judgement: 今日主线: 围绕《WeaveWAM: Weaving Public Human and Robotic Data into a Causa》展开, 建议从其问题设定和可复现实验切入.

## 1. Core Research Tracks

### 1.1 AI Systems / HPC / Distributed Training & Inference

#### Must Read
##### 1. [AQSpike: Efficient FPGA Hardware Generation for Spiking Neural Networks](https://arxiv.org/abs/2612.50180v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-31T10:16:19+00:00
- Primary track: AI Systems / HPC / Distributed Training & Inference
- Secondary tags: Embodied Intelligence / VLA / World Models, Compression / Reliability for AI Infrastructure, Agent Runtime / RL Infrastructure / Scheduling, 模型蒸馏 / 压缩 / 高效训练
- Grounding level: abstract only
- Scores: personal=0.89, global=0.53, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: AQSpike: Efficient FPGA Hardware Generation for Spiking Neural Networks: 研究论文, 方向为“AI Systems / HPC / Distributed Training & Inference”; 主要线索: attention, cs.AR, cs.LG, framework.
- Problem: 它关注“AI Systems / HPC / Distributed Training & Inference”里的 attention, cs.AR, cs.LG, framework 等问题.
- Method/contribution: 摘要可确认它提出或引入了 attention, cs.AR, cs.LG, framework; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.84 schedule deep read today. personal: 0.89, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: attention, benchmark, cs.AR, cs.LG, framework, implementation, inference, nlp

#### Skim
- 无。

#### Watch
- [PanAgretti: A Panel-Scale Computing Substrate for Agentic AI Serving](https://arxiv.org/abs/2612.49614v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.42；炒作风险=0.00）
- [Cache Complete Cone Prefill for Local-Attention Decoders](https://arxiv.org/abs/2612.50232v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.42；炒作风险=0.00）
- [Hardening Neural Networks for Space](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.42；炒作风险=0.00）

### 1.2 GPU-Centric I/O / Networking / Storage

#### Must Read
- 无。

#### Skim
##### 1. [ReCast: Compressing Recurrent Checkpoints with Three Inputs](https://arxiv.org/abs/2612.49620v1)
- Reading tier: SKIM
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-31T02:39:38+00:00
- Primary track: GPU-Centric I/O / Networking / Storage
- Secondary tags: Embodied Intelligence / VLA / World Models, Agent Runtime / RL Infrastructure / Scheduling, NLP, 模型架构
- Grounding level: abstract only
- Scores: personal=0.82, global=0.49, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: ReCast: Compressing Recurrent Checkpoints with Three Inputs: 研究论文, 方向为“GPU-Centric I/O / Networking / Storage”; 主要线索: attention, checkpoint, cs.AI, language model.
- Problem: 它关注“GPU-Centric I/O / Networking / Storage”里的 attention, checkpoint, cs.AI, language model 等问题.
- Method/contribution: 摘要可确认它提出或引入了 attention, checkpoint, cs.AI, language model; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: SKIM editorial_priority: 0.80 今天快速扫读. personal: 0.82, relevance: 0.91.
- Suggested action: skim
- Matched keywords: attention, checkpoint, cs.AI, language model, nlp, recurrent, robotics, storage

#### Watch
- [AnchorMap: Loss Detection and Multi-Packet Recovery for Adaptive Packet Spraying](https://arxiv.org/abs/2612.48102v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.81；全局热度=0.38；炒作风险=0.00）
- [Characterizing a Petabyte-Scale ML Artifact Hub: Storage, Access, and Lineage on Hugging Face](https://arxiv.org/abs/2612.49480v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.81；全局热度=0.50；炒作风险=0.00）
- [Spire: Agentic Verification for Stronger Guarantees in Real-World Rust Systems](https://arxiv.org/abs/2612.49650v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.78；全局热度=0.42；炒作风险=0.00）

### 1.3 Compression / Reliability for AI Infrastructure

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [Information Required to Preserve Past Learning](https://arxiv.org/abs/2612.50215v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.77；全局热度=0.42；炒作风险=0.00）
- [Information Freshness With Energy Harvesting and Rateless Coding](https://arxiv.org/abs/2612.49052v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.73；全局热度=0.37；炒作风险=0.00）
- [Information Freshness with Multi-Channel Rateless Codes](https://arxiv.org/abs/2612.47076v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.72；全局热度=0.37；炒作风险=0.00）

### 1.4 Agent Runtime / RL Infrastructure / Scheduling

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [SMART: Verifiable LLM-Agent Calculations for Interacting Electrons in Low-Dimensional Materials](https://arxiv.org/abs/2612.49673v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.85；全局热度=0.42；炒作风险=0.00）
- [EvoCost: Cost-Effective Agents via Harness Self-Evolution](https://arxiv.org/abs/2612.50163v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.82；全局热度=0.43；炒作风险=0.00）
- [ChainIT Agentic Complete Commerce: Runtime Provable Identity, Authority, Compliance, and Governed Execution for AI-Initiated Commerce](https://arxiv.org/abs/2612.50030v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.82；全局热度=0.41；炒作风险=0.00）

### 1.5 Embodied Intelligence / VLA / World Models

#### Must Read
##### 1. [A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision](https://arxiv.org/abs/2612.49644v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-31T02:56:07+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: AI Systems / HPC / Distributed Training & Inference, GPU-Centric I/O / Networking / Storage, 其他亮点, CV
- Grounding level: abstract only
- Scores: personal=0.86, global=0.51, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: cs.PF, cs.RO, framework, inference.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 cs.PF, cs.RO, framework, inference 等问题.
- Method/contribution: 摘要可确认它提出或引入了 cs.PF, cs.RO, framework, inference; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.82 schedule deep read today. personal: 0.86, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: cs.PF, cs.RO, framework, inference, nlp, policy, robot, robotics

#### Skim
##### 1. [OccluAfford: Structure-Aware Affordance Learning for Deformable Object Manipulation under Self-Occlusion](https://arxiv.org/abs/2612.50029v1)
- Reading tier: SKIM
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-31T08:07:37+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Benchmark / 数据集 / 评测, 其他亮点, GitHub / 开源项目, CV
- Grounding level: abstract only
- Scores: personal=0.86, global=0.43, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: OccluAfford: Structure-Aware Affordance Learning for Deformable Object Manipulation under Self-Occlusion: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: cs.CV, cs.RO, framework, github.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 cs.CV, cs.RO, framework, github 等问题.
- Method/contribution: 摘要可确认它提出或引入了 cs.CV, cs.RO, framework, github; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: SKIM editorial_priority: 0.80 今天快速扫读. personal: 0.86, relevance: 1.00.
- Suggested action: skim
- Matched keywords: cs.CV, cs.RO, dataset, evaluation, framework, github, manipulation, nlp

#### Watch
- [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.99；全局热度=0.45；炒作风险=0.00）
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [ZYT-MoBoT-0.5: A Generalist Robot Mobility System](https://arxiv.org/abs/2612.50262v1) （关注；具身智能 / VLA / 世界模型；个人相关度=0.85；全局热度=0.43；炒作风险=0.00）

## 2. Supporting AI Foundations

### Context / Memory
- [The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text and Visual Data for Pretraining and Mid-training](https://arxiv.org/abs/2612.39124) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.72；全局热度=0.43；炒作风险=0.00）
- [DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models](https://arxiv.org/abs/2612.29415) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.66；全局热度=0.39；炒作风险=0.00）

### Generic Agents / Reasoning
- [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.87；全局热度=0.45；炒作风险=0.00）
- [Progress-Aware Action Generation and Selection for Web Agents](https://arxiv.org/abs/2612.49652v1) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.78；全局热度=0.42；炒作风险=0.00）
- [AI Agents Need Persistent Awareness, Not Just External Memory](https://machinelearning.apple.com/research/persistent-awareness-external-memory) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.74；全局热度=0.30；炒作风险=0.00）

### Reinforcement Learning
- [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo/) （关注；RL；个人相关度=0.81；全局热度=0.45；炒作风险=0.00）
- [CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable Rewards](https://arxiv.org/abs/2612.36549) （归档；RL；个人相关度=0.65；全局热度=0.41；炒作风险=0.00）

### Model Architecture
- [One Model to Rig Them All: Diverse Skeleton Rigging with UniRig](https://arxiv.org/abs/2504.12451) （归档；模型架构；个人相关度=0.46；全局热度=0.42；炒作风险=0.00）
- [NVIDIA Releases New AI Models and Developer Tools to Advance Autonomous Vehicle Ecosystem](https://blogs.nvidia.com/blog/autonomous-vehicle-ecosystem-ai-models-developer-tools/) （归档；模型架构；个人相关度=0.44；全局热度=0.36；炒作风险=0.00）

### Multimodal / VLM / CV
- [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/) （关注；CV；个人相关度=0.74；全局热度=0.43；炒作风险=0.00）
- [DofiAvatar: Towards Cost-Efficient and Deployable Real-Time Avatar Generation](https://arxiv.org/abs/2612.47762) （归档；CV；个人相关度=0.68；全局热度=0.51；炒作风险=0.00）

### NLP
- [Teaching LLMs to Know What They Don't Know Before They Try](https://arxiv.org/abs/2612.50123v1) （关注；NLP；个人相关度=0.65；全局热度=0.42；炒作风险=0.00）
- [Goal-Directed Language Generation with Born Machines](https://arxiv.org/abs/2612.50056v1) （关注；NLP；个人相关度=0.61；全局热度=0.41；炒作风险=0.00）

### Open-World / Continual Learning
- 无。

### Model Distillation
- [MovieRoll: A Systematic Framework for Rolling Out Long-Form Videos](https://arxiv.org/abs/2611.21339) （关注；模型蒸馏 / 模型压缩；个人相关度=0.79；全局热度=0.45；炒作风险=0.00）
- [Overthinking Contagion Collapse: Finite-Budget Thinking-Mode Distillation Failure and Zero-Teacher RL Recovery](https://arxiv.org/abs/2612.49677v1) （关注；模型蒸馏 / 模型压缩；个人相关度=0.76；全局热度=0.41；炒作风险=0.00）
- [Weight-Space Programming as Compilation](https://arxiv.org/abs/2612.46094) （关注；模型蒸馏 / 模型压缩；个人相关度=0.71；全局热度=0.47；炒作风险=0.00）

## 3. Cross-Track Connections

- VLA inference latency ↔ GPU serving
- robot rollout ↔ RL infrastructure
- world model simulation ↔ HPC
- KV cache ↔ storage hierarchy
- gradient compression ↔ collective communication
- agent workflow ↔ cluster scheduling
- checkpoint ↔ GDS / distributed storage

## 4. Benchmark / Dataset / Evaluation

### Core Benchmarks for My Research
##### 1. [RoGE: Benchmarking Robot Adaptation in a Changing World](https://arxiv.org/abs/2612.49708v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [TrustContrast: A Minimal-Contrast Benchmark for Over-Refusal and Trust Boundaries in Multi-Agent LLM Systems](https://arxiv.org/abs/2612.50113v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation](https://arxiv.org/abs/2612.47800)
- 阅读层级：关注
- Source: Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 4. [Act Fast, Stop Right: Benchmarking Adaptive Action Batching in GUI Agents](https://arxiv.org/abs/2612.50070v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 5. [FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling and Asynchronous Result Delivery](https://arxiv.org/abs/2612.50110v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. [CounterGround3D: Probing and Improving 3D LMM Grounding with a Counterfactual Intervention Benchmark](https://arxiv.org/abs/2612.50188v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于多模态泛化或跨域评测设计参考。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 2. [E-CONAN Framework for Evaluating Textual Generative Models](https://arxiv.org/abs/2612.50213v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [A Multiclass Dataset For Coronary Artery Segmentation With Segment-Level Anatomical Labels](https://arxiv.org/abs/2612.50256v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 4. [ScheduleBench: Evaluating LLM-Generated Real-Time Schedulers](https://arxiv.org/abs/2612.47509v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 5. [When Identity-Discriminative Features Hurt Vehicle Retrieval:Subspace Calibration Without Target Labels](https://arxiv.org/abs/2612.49642v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

### Other Benchmarks
- 其余 8 个只进入附录标题列表：reports/appendix/2027-01-01-benchmarks.md

## 5. GitHub / Open Source Projects

### New / Recently Active Projects
##### 1. [langgenius/dify](https://github.com/langgenius/dify)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-31T09:52:14+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: Agent / 推理 / 推理时扩展 / 规划, 上下文压缩 / 长上下文 / 记忆, Agent Runtime / RL Infrastructure / Scheduling, 工具库
- Grounding level: repo README
- Scores: personal=0.74, global=0.62, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: langgenius/dify: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: RAG, agent, agentic, framework.
- Problem: 它关注“GitHub / 开源项目推荐”里的 RAG, agent, agentic, framework 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.31 按 GitHub 项目动作处理. personal: 0.74, relevance: 0.77.
- Suggested action: clone_and_run
- Matched keywords: RAG, agent, agentic, framework, github, github.com, open-source, workflow

##### 2. [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-31T19:42:19+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 上下文压缩 / 长上下文 / 记忆, Agent Runtime / RL Infrastructure / Scheduling, 工具库
- Grounding level: repo README
- Scores: personal=0.65, global=0.62, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Shubhamsaboo/awesome-llm-apps: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: RAG, agent, github, github.com.
- Problem: 它关注“GitHub / 开源项目推荐”里的 RAG, agent, github, github.com 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.28 按 GitHub 项目动作处理. personal: 0.65, relevance: 0.62.
- Suggested action: clone_and_run
- Matched keywords: RAG, agent, github, github.com, open source, open-source

##### 3. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2027-01-01T03:02:17+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, 工具库
- Grounding level: repo README
- Scores: personal=0.60, global=0.62, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: NousResearch/hermes-agent: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: agent, github, github.com, open-source.
- Problem: 它关注“GitHub / 开源项目推荐”里的 agent, github, github.com, open-source 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.25 按 GitHub 项目动作处理. personal: 0.60, relevance: 0.52.
- Suggested action: clone_and_run
- Matched keywords: agent, github, github.com, open-source

### Paper-linked Repos
##### 1. [Paritok-official/paritok-4b-v1](https://github.com/Paritok-official/paritok-4b-v1)
- Reading tier: study_code
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-11-17T21:08:11+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 上下文压缩 / 长上下文 / 记忆, Agent / 推理 / 推理时扩展 / 规划, Compression / Reliability for AI Infrastructure, Benchmark / 数据集 / 评测, 工具库
- Grounding level: repo README
- Scores: personal=0.66, global=0.48, credibility=0.88, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Paritok-official/paritok-4b-v1: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: agent, agentic, compression, context window.
- Problem: 它关注“GitHub / 开源项目推荐”里的 agent, agentic, compression, context window 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 研读代码 editorial_priority: 0.14 按 GitHub 项目动作处理. personal: 0.66, relevance: 0.69.
- Suggested action: study_code
- Matched keywords: agent, agentic, compression, context window, evaluation, github, github.com, open-source

##### 2. [deepseek-ai/DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR)
- Reading tier: study_code
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-01-27T03:45:14+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: Agent / 推理 / 推理时扩展 / 规划, AI Systems / HPC / Distributed Training & Inference, Benchmark / 数据集 / 评测, Compression / Reliability for AI Infrastructure, 工具库
- Grounding level: repo README
- Scores: personal=0.65, global=0.45, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: deepseek-ai/DeepSeek-OCR: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: compression, environment, eval, github.
- Problem: 它关注“GitHub / 开源项目推荐”里的 compression, environment, eval, github 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 研读代码 editorial_priority: 0.11 按 GitHub 项目动作处理. personal: 0.65, relevance: 0.69.
- Suggested action: study_code
- Matched keywords: compression, environment, eval, github, github.com, image, inference, open-source

##### 3. [rednote-machine-learning/RedKnot](https://github.com/rednote-machine-learning/RedKnot)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-29T12:46:41+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, 上下文压缩 / 长上下文 / 记忆, AI Systems / HPC / Distributed Training & Inference, Benchmark / 数据集 / 评测, 工具库
- Grounding level: repo README
- Scores: personal=0.77, global=0.59, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: rednote-machine-learning/RedKnot: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: agent, framework, github, github.com.
- Problem: 它关注“GitHub / 开源项目推荐”里的 agent, framework, github, github.com 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.30 按 GitHub 项目动作处理. personal: 0.77, relevance: 0.87.
- Suggested action: clone_and_run
- Matched keywords: agent, benchmark, framework, github, github.com, long-context, open-source, release

### Evergreen Toolkits
- 今日无需要重复推荐的常青工具库。


## 6. Scholar Radar

- Jeff Dean: focus=ai_systems_hpc, distributed_systems, machine_learning_systems; last_verified=2026-07-18
- Richard Sutton: focus=rl, agent_rl_infrastructure; last_verified=2026-07-18
- Torsten Hoefler: focus=ai_systems_hpc, gpu_data_path_storage, compression_reliability; last_verified=2026-07-18
- Pieter Abbeel: focus=embodied_world_models, rl; last_verified=2026-07-18
- Shunyu Yao: focus=agent_rl_infrastructure, agents; last_verified=2026-07-18
- 孙凝晖: focus=ai_systems_hpc, hpc; last_verified=2026-07-18
- 赵海睿: focus=agent_rl_infrastructure, ai_systems_hpc; last_verified=2026-07-18

## 7. University / Lab Radar

- [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.87
  - 建议行动：watch
- [WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model](https://arxiv.org/abs/2612.48085)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.86
  - 建议行动：read_pdf
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](https://bair.berkeley.edu/blog/2026/12/02/peel/)
  - 学校 / 实验室：UC Berkeley
  - 类型：blog
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.84
  - 建议行动：watch
- [Paidex: Dense Interaction Caption is All You Need](https://arxiv.org/abs/2612.44304)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.83
  - 建议行动：watch
- [Omni Agents' Last Exam](https://arxiv.org/abs/2612.48994)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.83
  - 建议行动：skim

## 8. Company Research Radar

- Stanford University: focus=ai, systems, robotics; last_verified=unverified
- MIT: focus=ai_systems_hpc, robotics; last_verified=unverified
- UC Berkeley: focus=systems, ai, robotics; last_verified=unverified
- Carnegie Mellon University: focus=systems, robotics, ai; last_verified=unverified
- Tsinghua University: focus=ai_systems_hpc, ai; last_verified=unverified
- Institute of Computing Technology, CAS: focus=ai_systems_hpc, distributed_systems; last_verified=unverified
- NVIDIA Research: focus=gpu_data_path_storage, ai_systems_hpc, embodied_world_models; last_verified=unverified
- Google DeepMind: focus=ai, embodied_world_models, rl; last_verified=unverified

## 9. Associations / Awards / Fellows / Leadership

### Associations
- ACM: focus=computer_science, ai_systems_hpc; last_verified=2026-07-18
- IEEE: focus=computer_science, electrical_engineering; last_verified=2026-07-18
- IEEE Computer Society: focus=ai_systems_hpc, gpu_data_path_storage; last_verified=2026-07-18
- AAAI: focus=ai, agent_rl_infrastructure; last_verified=2026-07-18
- CCF: focus=computer_science; last_verified=2026-07-18
- USENIX: focus=systems, security, storage; last_verified=2026-07-18
- SIAM: focus=hpc, scientific_computing; last_verified=2026-07-18
- ACL: focus=nlp; last_verified=2026-07-18

### Awards & Notable Papers
- 今日无高相关顶会精选。

## 10. Notable Conference and Journal Papers

- NeurIPS: focus=not specified; last_verified=2026-07-18
- ICML: focus=not specified; last_verified=2026-07-18
- ICLR: focus=not specified; last_verified=2026-07-18
- SOSP: focus=not specified; last_verified=2026-07-18
- OSDI: focus=not specified; last_verified=2026-07-18
- FAST: focus=not specified; last_verified=2026-07-18
- SC: focus=not specified; last_verified=2026-07-18
- SIGCOMM: focus=not specified; last_verified=2026-07-18

## 11. Evergreen Classics

### 1. [Megatron-LM](https://arxiv.org/abs/1909.08053)（2019）
- 作者：Mohammad Shoeybi、Mostofa Patwary、Raul Puri、Patrick LeGresley、Jared Casper、Bryan Catanzaro
- topic_tags：ai_systems、model_architecture
- 关联方向：Model Architecture、Other Highlights
- 为什么经典：Megatron-LM 是大模型并行训练系统的代表工作，适合放在今天 AI systems、serving、inference 和训练基础设施新闻旁边重读。
- 今日新论文继承了什么问题：AQSpike: Efficient FPGA Hardware Generation for Spiking Neural Networks；A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [AQSpike: Efficient FPGA Hardware Generation for Spiking Neural Networks](https://arxiv.org/abs/2612.50180v1)（AI Systems / HPC / Distributed Training & Inference；连接词：inference）
  - [A Budget-Adaptive Deployment Framework for On-Device Vision-Language-Action Models with Mixed Precision](https://arxiv.org/abs/2612.49644v1)（Embodied Intelligence / VLA / World Models；连接词：inference）

### 2. [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)（2021）
- 作者：Edward J. Hu、Yelong Shen、Phillip Wallis、Zeyuan Allen-Zhu、Yuanzhi Li、Shean Wang、Lu Wang、Weizhu Chen
- topic_tags：model_distillation、model_compression、efficient_training
- 关联方向：Model Distillation / Model Compression / Efficient Training
- 为什么经典：LoRA 是低秩适配的代表工作，常被用来理解参数高效训练、压缩部署和小模型微调的工程取舍。
- 今日新论文继承了什么问题：AQSpike: Efficient FPGA Hardware Generation for Spiking Neural Networks 继承了经典压缩/蒸馏工作的问题：如何在更低计算成本下保留教师模型能力。
- 它挑战了什么经典假设：它挑战只做 logits matching 或静态小模型压缩的假设，转向轨迹、扩散过程、排序一致性和部署约束。
- 它推进到什么新场景：新场景扩展到 few-step diffusion、VLM 预训练、量化剪枝和推理服务优化。
- 相关今日条目：
  - [AQSpike: Efficient FPGA Hardware Generation for Spiking Neural Networks](https://arxiv.org/abs/2612.50180v1)（AI Systems / HPC / Distributed Training & Inference；连接词：quantization）

## 12. Feedback-Aware Recommendations

- No explicit feedback signal yet; using cold-start research profile.

## 13. Source Health

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（24 条） - 时间预算已耗尽 after 24 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch

## 14. Collection Notes

- Generated at: 2027-01-01T03:04:53.070443+00:00
- Source count: 32
- Raw item count: 691
- Dedup item count: 575
- API requests total: 2
- API requests by provider: deepseek:1, kimi:1
- Cache hits: 0
- Cache misses: 4
- Benchmark appendix: reports/appendix/2027-01-01-benchmarks.md

- Report path: reports/daily/2027/01/2027-01-01.md
- 上一份报告链接：reports/daily/2026/12/2026-12-31.md
