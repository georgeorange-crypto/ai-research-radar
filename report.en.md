# AI Research Radar - 2026-12-25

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
- Must Read count: 2 (LiveDraft: Speculative Revision for Streaming Vision-Language Inference; When Models Prefer What Humans Strongly Reject: Revision in Open-Ended Domains)
- Skim count: 8 (Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs; BAIR at CDC 2026; Learning Continually from Inference Compute; Local Large Language Models on a Consumer Mac Approach Cloud Accuracy but Lag on Long Contexts; When Value Differences Lose Precision in Continuous-Time Reinforcement Learning)
- Watch count: 12 (BAIR at NeurIPS 2026; BAIR at CoRL 2026; MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction; Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation; Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE)
- Keywords: nlp, agent, cs.CL, framework, language model, cs.LG, long-horizon, planning
- Judgement: 今日主线: 围绕《LiveDraft: Speculative Revision for Streaming Vision-Languag》展开, 建议从其问题设定和可复现实验切入.

## 1. Core Research Tracks

### 1.1 AI Systems / HPC / Distributed Training & Inference

#### Must Read
##### 1. [When Models Prefer What Humans Strongly Reject: Revision in Open-Ended Domains](https://arxiv.org/abs/2612.40127v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-24T00:55:27+00:00
- Primary track: AI Systems / HPC / Distributed Training & Inference
- Secondary tags: Embodied Intelligence / VLA / World Models, Compression / Reliability for AI Infrastructure, Agent Runtime / RL Infrastructure / Scheduling, NLP
- Grounding level: abstract only
- Scores: personal=0.86, global=0.44, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: When Models Prefer What Humans Strongly Reject: Revision in Open-Ended Domains: 研究论文, 方向为“AI Systems / HPC / Distributed Training & Inference”; 主要线索: AI systems, ai systems, cs.CL, cs.LG.
- Problem: 它关注“AI Systems / HPC / Distributed Training & Inference”里的 AI systems, ai systems, cs.CL, cs.LG 等问题.
- Method/contribution: 摘要可确认它提出或引入了 AI systems, ai systems, cs.CL, cs.LG; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.81 schedule deep read today. personal: 0.86, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: AI systems, ai systems, cs.CL, cs.LG, dataset, evaluation, language model, nlp

#### Skim
- 无。

#### Watch
- [Spikes as Needed: Energy-Efficient and Noise-Robust Distributed Neuromorphic Encoding](https://arxiv.org/abs/2612.40014v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.40；炒作风险=0.00）
- [Hardening Neural Networks for Space](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.46；炒作风险=0.00）
- [Scalable Decentralized Training on Heterogeneous GPU Clusters](https://arxiv.org/abs/2612.39911v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.39；炒作风险=0.00）

### 1.2 GPU-Centric I/O / Networking / Storage

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE](https://arxiv.org/abs/2612.37744) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.85；全局热度=0.45；炒作风险=0.00）
- [SluiceKV: Coordinating KV Cache I/O and GPU Admission in LLM Serving](https://arxiv.org/abs/2612.39579v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.80；全局热度=0.50；炒作风险=0.00）
- [Error Bounds Choose the Representation in Scientific Data Compression](https://arxiv.org/abs/2612.40040v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.77；全局热度=0.38；炒作风险=0.00）

### 1.3 Compression / Reliability for AI Infrastructure

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](https://arxiv.org/abs/2612.39741) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.81；全局热度=0.50；炒作风险=0.00）
- [SatToken: Reliability-Aware Token Communication for LEO Satellite-Ground Collaborative Inference](https://arxiv.org/abs/2612.39223v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.77；全局热度=0.38；炒作风险=0.00）
- [Align to Cooperate: AI-RAN Coordination for Multi-Robot Spatial Alignment](https://arxiv.org/abs/2612.39240v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.76；全局热度=0.38；炒作风险=0.00）

### 1.4 Agent Runtime / RL Infrastructure / Scheduling

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [Surrogate-Guided Measured Search for Cost-Efficient LLM Serving Configurations](https://arxiv.org/abs/2612.40066v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.85；全局热度=0.41；炒作风险=0.00）
- [Agentic AI in Project Management](https://arxiv.org/abs/2612.40131v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.78；全局热度=0.42；炒作风险=0.00）
- [Exact Information States for Bounded-Budget Multi-Agent Recovery and Fault-Support Attribution](https://arxiv.org/abs/2612.40230v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.74；全局热度=0.42；炒作风险=0.00）

### 1.5 Embodied Intelligence / VLA / World Models

#### Must Read
##### 1. [LiveDraft: Speculative Revision for Streaming Vision-Language Inference](https://arxiv.org/abs/2612.40183v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-24T02:16:31+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, CV, NLP, Agent / 推理 / 推理时扩展 / 规划
- Grounding level: abstract only
- Scores: personal=0.85, global=0.43, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: LiveDraft: Speculative Revision for Streaming Vision-Language Inference: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: GUI agent, VLM, cs.AI, cs.CL.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 GUI agent, VLM, cs.AI, cs.CL 等问题.
- Method/contribution: 摘要可确认它提出或引入了 GUI agent, VLM, cs.AI, cs.CL; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.80 schedule deep read today. personal: 0.85, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: GUI agent, VLM, cs.AI, cs.CL, cs.CV, framework, github, inference

#### Skim
##### 1. [When Value Differences Lose Precision in Continuous-Time Reinforcement Learning](https://arxiv.org/abs/2612.40149v1)
- Reading tier: SKIM
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-24T01:28:18+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, AI Systems / HPC / Distributed Training & Inference, Compression / Reliability for AI Infrastructure, GPU-Centric I/O / Networking / Storage
- Grounding level: abstract only
- Scores: personal=0.81, global=0.50, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: When Value Differences Lose Precision in Continuous-Time Reinforcement Learning: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: cs.AI, cs.LG, implementation, network.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 cs.AI, cs.LG, implementation, network 等问题.
- Method/contribution: 方法细节未在摘要中充分展开, 细节需读原文确认.
- Why important to George: Reading tier: SKIM editorial_priority: 0.80 今天快速扫读. personal: 0.81, relevance: 0.92.
- Suggested action: skim
- Matched keywords: cs.AI, cs.LG, implementation, network, nlp, reinforcement learning, robotics

#### Watch
- [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.99；全局热度=0.45；炒作风险=0.00）
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation](https://arxiv.org/abs/2612.37032) （关注；具身智能 / VLA / 世界模型；个人相关度=0.85；全局热度=0.49；炒作风险=0.00）

## 2. Supporting AI Foundations

### Context / Memory
- [DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction](https://arxiv.org/abs/2612.35478) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.71；全局热度=0.49；炒作风险=0.00）
- [Session Master Kit: Running a Long-Lived Autonomous Loop](https://arxiv.org/abs/2612.39690) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.69；全局热度=0.49；炒作风险=0.00）

### Generic Agents / Reasoning
- [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.87；全局热度=0.45；炒作风险=0.00）
- [PiP-X revisited: Online global feedback motion planning in dynamic workspaces using forward reachable funnels](https://arxiv.org/abs/2612.40079v1) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.83；全局热度=0.39；炒作风险=0.00）
- [AI Agents Need Persistent Awareness, Not Just External Memory](https://machinelearning.apple.com/research/persistent-awareness-external-memory) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.74；全局热度=0.30；炒作风险=0.00）

### Reinforcement Learning
- [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo/) （关注；RL；个人相关度=0.81；全局热度=0.45；炒作风险=0.00）

### Model Architecture
- [SAM 3D Body: Robust Full-Body Human Mesh Recovery](https://arxiv.org/abs/2602.15989) （归档；模型架构；个人相关度=0.55；全局热度=0.42；炒作风险=0.00）
- [What Attention Attends to in Hyperbolic PDE Operator Learning with PITT](https://arxiv.org/abs/2612.39322) （归档；模型架构；个人相关度=0.50；全局热度=0.47；炒作风险=0.00）

### Multimodal / VLM / CV
- [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/) （关注；CV；个人相关度=0.74；全局热度=0.43；炒作风险=0.00）
- [OmniSpeak: Holistic Speaker Grounding of Who, Where, and When in the Wild](https://arxiv.org/abs/2612.35372) （归档；CV；个人相关度=0.66；全局热度=0.46；炒作风险=0.00）

### NLP
- [Make: Distributionally Robust Knowledge Editing under Multi-Agent Context Shift](https://arxiv.org/abs/2612.40208v1) （关注；NLP；个人相关度=0.64；全局热度=0.41；炒作风险=0.00）
- [GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval on a Standard Search Engine](https://arxiv.org/abs/2612.40121v1) （关注；NLP；个人相关度=0.58；全局热度=0.40；炒作风险=0.00）

### Open-World / Continual Learning
- 无。

### Model Distillation
- [Domain Robust, Fast, And Compact Neural Language Models](https://arxiv.org/abs/2612.39947v1) （关注；模型蒸馏 / 模型压缩；个人相关度=0.81；全局热度=0.40；炒作风险=0.00）
- [LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](https://arxiv.org/abs/2612.06318) （关注；模型蒸馏 / 模型压缩；个人相关度=0.68；全局热度=0.44；炒作风险=0.00）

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
##### 1. [QuickGameBench: Benchmarking AI Systems That See, Think, and Act in Realtime](https://arxiv.org/abs/2612.40075v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [Motion-Equivariant Pseudo-Video Augmentation: Video-Style Generalization from a Single Static Polyp Dataset](https://arxiv.org/abs/2612.39286)
- 阅读层级：关注
- Source: Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [RushHour: A Recovery Framework and Correctness Benchmark for LLM-Based Repair of HPC Workflows](https://arxiv.org/abs/2612.38027v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 4. [Iris Safety Evaluations: Benchmarking Refusal Behavior Across Content Harms](https://arxiv.org/abs/2612.40053v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 5. [EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works](https://arxiv.org/abs/2612.34004)
- 阅读层级：关注
- Source: Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. ["Draw Me the Moon that Looks Like a Boat": Evaluating Visual Simile Canonicity in Text-to-Image Models](https://arxiv.org/abs/2612.39991v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 2. [Supernova: Scaling Vector Search Evaluation to 10 Billion Vectors](https://arxiv.org/abs/2612.37646v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric Space](https://arxiv.org/abs/2612.39846v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 4. [NeuROAM: A Dataset for Large-Scale, Heterogeneous, Multi-Robot SLAM with Real Communication Measurements](https://arxiv.org/abs/2612.40204v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 5. [ASTRA-6D: A dual-scale synthetic and laboratory dataset for monocular and stereo spacecraft pose estimation](https://arxiv.org/abs/2612.40239v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

### Other Benchmarks
- 其余 9 个只进入附录标题列表：reports/appendix/2026-12-25-benchmarks.md

## 5. GitHub / Open Source Projects

### New / Recently Active Projects
##### 1. [langgenius/dify](https://github.com/langgenius/dify)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-25T02:39:16+00:00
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
- Published: 2026-12-24T03:47:16+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 上下文压缩 / 长上下文 / 记忆, Benchmark / 数据集 / 评测, Agent Runtime / RL Infrastructure / Scheduling, 其他亮点, 工具库
- Grounding level: repo README
- Scores: personal=0.67, global=0.62, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Shubhamsaboo/awesome-llm-apps: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: RAG, agent, eval, github.
- Problem: 它关注“GitHub / 开源项目推荐”里的 RAG, agent, eval, github 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.28 按 GitHub 项目动作处理. personal: 0.67, relevance: 0.65.
- Suggested action: clone_and_run
- Matched keywords: RAG, agent, eval, github, github.com, open source, open-source, security

##### 3. [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-16T08:31:49+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 上下文压缩 / 长上下文 / 记忆, Agent / 推理 / 推理时扩展 / 规划, Agent Runtime / RL Infrastructure / Scheduling, 工具库
- Grounding level: repo README
- Scores: personal=0.62, global=0.51, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: datawhalechina/hello-agents: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: RAG, agent, agentic, github.
- Problem: 它关注“GitHub / 开源项目推荐”里的 RAG, agent, agentic, github 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.16 按 GitHub 项目动作处理. personal: 0.62, relevance: 0.62.
- Suggested action: clone_and_run
- Matched keywords: RAG, agent, agentic, github, github.com, open-source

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

##### 3. [HaiyangZheng/OWDFA-CAL](https://github.com/HaiyangZheng/OWDFA-CAL)
- Reading tier: study_code
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-10-27T13:16:28+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 工具库
- Grounding level: repo README
- Scores: personal=0.55, global=0.33, credibility=0.83, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: HaiyangZheng/OWDFA-CAL: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: framework, github, github.com, open-source.
- Problem: 它关注“GitHub / 开源项目推荐”里的 framework, github, github.com, open-source 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 研读代码 editorial_priority: 0.06 按 GitHub 项目动作处理. personal: 0.55, relevance: 0.57.
- Suggested action: study_code
- Matched keywords: framework, github, github.com, open-source

### Evergreen Toolkits
##### 1. [pieeg-club/EEG-with-JetsonNano](https://github.com/pieeg-club/EEG-with-JetsonNano)
- Reading tier: save
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-10-29T12:03:55+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 其他亮点, 工具库
- Grounding level: repo README
- Scores: personal=0.55, global=0.42, credibility=0.84, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: pieeg-club/EEG-with-JetsonNano: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: github, github.com, open-source, safety.
- Problem: 它关注“GitHub / 开源项目推荐”里的 github, github.com, open-source, safety 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 保存 editorial_priority: 0.08 按 GitHub 项目动作处理. personal: 0.55, relevance: 0.52.
- Suggested action: save
- Matched keywords: github, github.com, open-source, safety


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
- [Video Editing is a Coding Problem: Editing Videos via 3D Scene Programs](https://arxiv.org/abs/2612.39604)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.86
  - 建议行动：skim
- [Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation](https://arxiv.org/abs/2612.37032)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.85
  - 建议行动：watch
- [Roll-JEPA: Compressing the World Without Losing Control](https://arxiv.org/abs/2612.37438)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.84
  - 建议行动：watch
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](https://bair.berkeley.edu/blog/2026/12/02/peel/)
  - 学校 / 实验室：UC Berkeley
  - 类型：blog
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.84
  - 建议行动：watch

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
- 今日新论文继承了什么问题：When Models Prefer What Humans Strongly Reject: Revision in Open-Ended Domains；LiveDraft: Speculative Revision for Streaming Vision-Language Inference 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [When Models Prefer What Humans Strongly Reject: Revision in Open-Ended Domains](https://arxiv.org/abs/2612.40127v1)（AI Systems / HPC / Distributed Training & Inference；连接词：ai systems）
  - [LiveDraft: Speculative Revision for Streaming Vision-Language Inference](https://arxiv.org/abs/2612.40183v1)（Embodied Intelligence / VLA / World Models；连接词：inference）

### 2. [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020)（2021）
- 作者：Alec Radford、Jong Wook Kim、Chris Hallacy、Aditya Ramesh、Gabriel Goh、Sandhini Agarwal、Girish Sastry、Amanda Askell 等
- topic_tags：cv、nlp、learning_methods
- 关联方向：CV、NLP、Learning Methods / Optimization / Representation Learning
- 为什么经典：CLIP 是视觉语言对齐和开放词表识别的重要基线，适合连接今天的 open-vocabulary、multimodal 和 representation learning 工作。
- 今日新论文继承了什么问题：LiveDraft: Speculative Revision for Streaming Vision-Language Inference 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [LiveDraft: Speculative Revision for Streaming Vision-Language Inference](https://arxiv.org/abs/2612.40183v1)（Embodied Intelligence / VLA / World Models；连接词：vision-language）

## 12. Feedback-Aware Recommendations

- No explicit feedback signal yet; using cold-start research profile.

## 13. Source Health

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（26 条） - 时间预算已耗尽 after 26 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch

## 14. Collection Notes

- Generated at: 2026-12-25T02:46:32.728095+00:00
- Source count: 32
- Raw item count: 692
- Dedup item count: 575
- API requests total: 2
- API requests by provider: deepseek:1, kimi:1
- Cache hits: 0
- Cache misses: 6
- Benchmark appendix: reports/appendix/2026-12-25-benchmarks.md

- Report path: reports/daily/2026/12/2026-12-25.md
- 上一份报告链接：reports/daily/2026/12/2026-12-24.md
