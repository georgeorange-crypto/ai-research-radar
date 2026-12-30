# AI Research Radar - 2026-12-30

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

- Most important direction: Agent Runtime / RL Infrastructure / Scheduling
- Must Read count: 3 (HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents; LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining; Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill)
- Skim count: 8 (BaseQuant: High-Fidelity Quantisation for Local LLM Inference; BAIR at CDC 2026; Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in Agentic RL; Learning Continually from Inference Compute; TetraBack: Identifying and Correcting Optimization Bias in Microscaled 4-bit Training)
- Watch count: 12 (BAIR at NeurIPS 2026; BAIR at CoRL 2026; MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction; PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents; How Much Context Do 3D Object Detectors Need? An Oracle-Based Sensitivity Analysis)
- Keywords: nlp, robotics, cs.AI, agentic, agent, framework, language model, attention
- Judgement: 今日主线: 围绕《HistBound: Checking and Enforcing Authorization History Scop》展开, 建议从其问题设定和可复现实验切入.

## 1. Core Research Tracks

### 1.1 AI Systems / HPC / Distributed Training & Inference

#### Must Read
##### 1. [Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill](https://arxiv.org/abs/2612.44169v1)
- Reading tier: MUST_READ
- Source: arXiv Systems/HPC/GPU Data Path (primary; role=paper_source)
- Published: 2026-12-28T03:19:47+00:00
- Primary track: AI Systems / HPC / Distributed Training & Inference
- Secondary tags: Compression / Reliability for AI Infrastructure, Agent Runtime / RL Infrastructure / Scheduling, GPU-Centric I/O / Networking / Storage, Embodied Intelligence / VLA / World Models
- Grounding level: abstract only
- Scores: personal=0.85, global=0.47, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.44, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill: 研究论文, 方向为“AI Systems / HPC / Distributed Training & Inference”; 主要线索: GPU cluster, HPC, PCIe, attention.
- Problem: 它关注“AI Systems / HPC / Distributed Training & Inference”里的 GPU cluster, HPC, PCIe, attention 等问题.
- Method/contribution: 摘要可确认它提出或引入了 GPU cluster, HPC, PCIe, attention; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.79 schedule deep read today. personal: 0.85, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: GPU cluster, HPC, PCIe, attention, checkpointing, cluster, cs.DC, cs.LG

#### Skim
##### 1. [TetraBack: Identifying and Correcting Optimization Bias in Microscaled 4-bit Training](https://arxiv.org/abs/2612.45839v1)
- Reading tier: SKIM
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-29T03:11:49+00:00
- Primary track: AI Systems / HPC / Distributed Training & Inference
- Secondary tags: Embodied Intelligence / VLA / World Models, Compression / Reliability for AI Infrastructure, Agent Runtime / RL Infrastructure / Scheduling, Learning Methods / Optimization / Representation Learning
- Grounding level: abstract only
- Scores: personal=0.80, global=0.51, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: TetraBack: Identifying and Correcting Optimization Bias in Microscaled 4-bit Training: 研究论文, 方向为“AI Systems / HPC / Distributed Training & Inference”; 主要线索: cs.LG, gradient, inference, moe.
- Problem: 它关注“AI Systems / HPC / Distributed Training & Inference”里的 cs.LG, gradient, inference, moe 等问题.
- Method/contribution: 摘要可确认它提出或引入了 cs.LG, gradient, inference, moe; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: SKIM editorial_priority: 0.80 今天快速扫读. personal: 0.80, relevance: 0.86.
- Suggested action: skim
- Matched keywords: cs.LG, gradient, inference, moe, nlp, optimization, quantization, robotics

#### Watch
- [Learning From Its Own Critique: Dynamic Rich-Feedback Alignment in Multi-Turn Dialog](https://arxiv.org/abs/2612.45732v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.41；炒作风险=0.00）
- [A Tutorial on Multi-Objective Optimization for Modern Machine Learning: Foundations, Recent Advances, and Emerging Applications](https://arxiv.org/abs/2612.45749v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.41；炒作风险=0.00）
- [What Survives Preemption? Validating LLM Post-Training Recovery Across Accelerators](https://arxiv.org/abs/2612.45686v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.39；炒作风险=0.00）

### 1.2 GPU-Centric I/O / Networking / Storage

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [umt: Allocation-Aware RDMA Transport and Zero-Staging Characterization for Unified-Memory Accelerator SoCs](https://arxiv.org/abs/2612.44428v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.83；全局热度=0.39；炒作风险=0.00）
- [Shallow-Recompute, Deep-Offload: The Telescoping Value Law and Contiguous Split Architecture for Multi-Tier LLM Prefix Caching](https://arxiv.org/abs/2612.43473v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.81；全局热度=0.38；炒作风险=0.00）
- [RACO-DAM: Hybrid Stochastic-Metaheuristic CO2 Well Placement and Injection Optimisation, Johansen Formation](https://arxiv.org/abs/2612.45243v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.77；全局热度=0.39；炒作风险=0.00）

### 1.3 Compression / Reliability for AI Infrastructure

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [ENS-LLM-IDS: Ensembles of Large Language Models for Network Intrusion Detection](https://arxiv.org/abs/2612.45647v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.82；全局热度=0.40；炒作风险=0.00）
- [Energy-efficient SDN routing with deep learning for data center networks](https://arxiv.org/abs/2612.45731v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.81；全局热度=0.41；炒作风险=0.00）
- [MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://arxiv.org/abs/2612.45943v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.79；全局热度=0.41；炒作风险=0.00）

### 1.4 Agent Runtime / RL Infrastructure / Scheduling

#### Must Read
##### 1. [HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents](https://arxiv.org/abs/2612.45906v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-29T04:23:12+00:00
- Primary track: Agent Runtime / RL Infrastructure / Scheduling
- Secondary tags: Compression / Reliability for AI Infrastructure, Embodied Intelligence / VLA / World Models, Agent / 推理 / 推理时扩展 / 规划, NLP
- Grounding level: abstract only
- Scores: personal=0.85, global=0.43, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents: 研究论文, 方向为“Agent Runtime / RL Infrastructure / Scheduling”; 主要线索: agent, cs.AI, fault injection, framework.
- Problem: 它关注“Agent Runtime / RL Infrastructure / Scheduling”里的 agent, cs.AI, fault injection, framework 等问题.
- Method/contribution: 摘要可确认它提出或引入了 agent, cs.AI, fault injection, framework; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.80 schedule deep read today. personal: 0.85, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: agent, benchmark, cs.AI, fault injection, framework, language model, llm agent, nlp

#### Skim
- 无。

#### Watch
- [ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation](https://arxiv.org/abs/2612.45895v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.80；全局热度=0.42；炒作风险=0.00）
- [CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation](https://arxiv.org/abs/2612.45872v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.79；全局热度=0.41；炒作风险=0.00）

### 1.5 Embodied Intelligence / VLA / World Models

#### Must Read
##### 1. [LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining](https://arxiv.org/abs/2612.45830v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-29T03:02:20+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent / 推理 / 推理时扩展 / 规划, 其他亮点, CV, AI Systems / HPC / Distributed Training & Inference
- Grounding level: abstract only
- Scores: personal=0.88, global=0.54, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: attention, cs.RO, inference, long-horizon.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 attention, cs.RO, inference, long-horizon 等问题.
- Method/contribution: 摘要可确认它提出或引入了 attention, cs.RO, inference, long-horizon; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.83 schedule deep read today. personal: 0.88, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: attention, cs.RO, inference, long-horizon, nlp, policy, robot, robotics

#### Skim
##### 1. [BaseQuant: High-Fidelity Quantisation for Local LLM Inference](https://arxiv.org/abs/2612.45785v1)
- Reading tier: SKIM
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-29T02:18:24+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, AI Systems / HPC / Distributed Training & Inference, Compression / Reliability for AI Infrastructure, Agent / 推理 / 推理时扩展 / 规划
- Grounding level: abstract only
- Scores: personal=0.83, global=0.53, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: BaseQuant: High-Fidelity Quantisation for Local LLM Inference: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: agentic, cs.AI, cs.CL, cs.LG.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 agentic, cs.AI, cs.CL, cs.LG 等问题.
- Method/contribution: 方法细节未在摘要中充分展开, 细节需读原文确认.
- Why important to George: Reading tier: SKIM editorial_priority: 0.81 今天快速扫读. personal: 0.83, relevance: 0.92.
- Suggested action: skim
- Matched keywords: agentic, cs.AI, cs.CL, cs.LG, inference, nlp, robotics

#### Watch
- [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.99；全局热度=0.45；炒作风险=0.00）
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377) （关注；具身智能 / VLA / 世界模型；个人相关度=0.86；全局热度=0.50；炒作风险=0.00）

## 2. Supporting AI Foundations

### Context / Memory
- [TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models](https://arxiv.org/abs/2612.46070) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.64；全局热度=0.47；炒作风险=0.00）

### Generic Agents / Reasoning
- [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.87；全局热度=0.45；炒作风险=0.00）
- [Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2612.37570) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.83；全局热度=0.42；炒作风险=0.00）
- [Real Returns, Misleading Lessons: Experience Mirage in Financial LLM Agents](https://arxiv.org/abs/2612.45911v1) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.79；全局热度=0.44；炒作风险=0.00）

### Reinforcement Learning
- [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo/) （关注；RL；个人相关度=0.81；全局热度=0.45；炒作风险=0.00）

### Model Architecture
- [Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers](https://arxiv.org/abs/2612.41896) （归档；模型架构；个人相关度=0.51；全局热度=0.45；炒作风险=0.00）
- [One Model to Rig Them All: Diverse Skeleton Rigging with UniRig](https://arxiv.org/abs/2504.12451) （归档；模型架构；个人相关度=0.46；全局热度=0.42；炒作风险=0.00）

### Multimodal / VLM / CV
- [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/) （关注；CV；个人相关度=0.74；全局热度=0.43；炒作风险=0.00）
- [Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference](https://arxiv.org/abs/2612.45136) （关注；CV；个人相关度=0.68；全局热度=0.52；炒作风险=0.00）

### NLP
- [PREVENT: Preventing Premature Handoff in Service Agents](https://arxiv.org/abs/2612.45922v1) （关注；NLP；个人相关度=0.67；全局热度=0.42；炒作风险=0.00）
- [PanGlyph: Expanding VLMs to the long tail of writing systems](https://arxiv.org/abs/2612.45915v1) （关注；NLP；个人相关度=0.66；全局热度=0.42；炒作风险=0.00）

### Open-World / Continual Learning
- 无。

### Model Distillation
- [OMNIVIA Technical Report](https://arxiv.org/abs/2612.45296) （关注；模型蒸馏 / 模型压缩；个人相关度=0.73；全局热度=0.50；炒作风险=0.00）
- [LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation](https://arxiv.org/abs/2612.42984) （关注；模型蒸馏 / 模型压缩；个人相关度=0.71；全局热度=0.45；炒作风险=0.00）
- [Contextual Person Search with Extended Identity](https://arxiv.org/abs/2612.44197) （关注；模型蒸馏 / 模型压缩；个人相关度=0.67；全局热度=0.48；炒作风险=0.00）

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
##### 1. [ReKey: Benchmarking and Learning Agentic Keyframe Reflection for Video Generation](https://arxiv.org/abs/2612.45908v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [When Offline Evaluation Picks the Wrong In-Context Agent](https://arxiv.org/abs/2612.45616v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [TeamworkBench: A Paradigm-Agnostic Benchmark for Multi-Agent Collaboration in Minecraft](https://arxiv.org/abs/2612.45869v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 4. [Can Image Models Animate on Cue? A Benchmark and Agentic Workflow for GIF Generation](https://arxiv.org/abs/2612.44940)
- 阅读层级：关注
- Source: Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 5. [MVAA: A Global Benchmark for Mitral Valve Segmentation Across Multi-modality Cardiac Imaging](https://arxiv.org/abs/2612.45707v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. [Rethinking Progress in Attribute-Missing Graph Clustering: A Benchmark and a Simple Scalable Framework](https://arxiv.org/abs/2612.45764v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 2. [Visually Similar, Materially Different: A Dataset for Robot Material Discrimination and Manipulation](https://arxiv.org/abs/2612.45925v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [JEPA's Last Exam: Benchmarking Decision-Relevant Distinctions in World Models](https://arxiv.org/abs/2612.45727v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 4. [Identical Schedules with Different Accuracy: Evaluation of Time Quantum Prediction for Round Robin Scheduling Using Cluster Traces](https://arxiv.org/abs/2612.45606v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 5. [Liquid-Metal Reconfigurable Intelligent Surfaces With Per-Element 2-D Beam Steering: A Full-Wave-Informed 3GPP System-Level Evaluation](https://arxiv.org/abs/2612.44422v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

### Other Benchmarks
- 其余 13 个只进入附录标题列表：reports/appendix/2026-12-30-benchmarks.md

## 5. GitHub / Open Source Projects

### New / Recently Active Projects
##### 1. [langgenius/dify](https://github.com/langgenius/dify)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-30T02:51:11+00:00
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
- Published: 2026-12-28T23:34:23+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 上下文压缩 / 长上下文 / 记忆, Agent Runtime / RL Infrastructure / Scheduling, 工具库
- Grounding level: repo README
- Scores: personal=0.65, global=0.59, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Shubhamsaboo/awesome-llm-apps: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: RAG, agent, github, github.com.
- Problem: 它关注“GitHub / 开源项目推荐”里的 RAG, agent, github, github.com 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.25 按 GitHub 项目动作处理. personal: 0.65, relevance: 0.62.
- Suggested action: clone_and_run
- Matched keywords: RAG, agent, github, github.com, open source, open-source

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

##### 3. [rednote-machine-learning/RedKnot](https://github.com/rednote-machine-learning/RedKnot)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-29T12:46:41+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, 上下文压缩 / 长上下文 / 记忆, AI Systems / HPC / Distributed Training & Inference, Benchmark / 数据集 / 评测, 工具库
- Grounding level: repo README
- Scores: personal=0.78, global=0.62, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: rednote-machine-learning/RedKnot: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: agent, framework, github, github.com.
- Problem: 它关注“GitHub / 开源项目推荐”里的 agent, framework, github, github.com 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.33 按 GitHub 项目动作处理. personal: 0.78, relevance: 0.87.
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

- [LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining](https://arxiv.org/abs/2612.45830v1)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.88
  - 建议行动：read_pdf
- [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.87
  - 建议行动：watch
- [PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.86
  - 建议行动：watch
- [HOIDirector: Unified Co-Generation of Motion and Videos for Hand-Object Interaction](https://arxiv.org/abs/2612.42892)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.84
  - 建议行动：watch
- [Gamma-Zero (γ_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation](https://arxiv.org/abs/2612.44265)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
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
- 今日新论文继承了什么问题：LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining；Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining](https://arxiv.org/abs/2612.45830v1)（Embodied Intelligence / VLA / World Models；连接词：inference）
  - [Revisiting Execution and Persistence Granularity for Hybrid LLM Prefill](https://arxiv.org/abs/2612.44169v1)（AI Systems / HPC / Distributed Training & Inference；连接词：inference、serving）

### 2. [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)（2022）
- 作者：Shunyu Yao、Jeffrey Zhao、Dian Yu、Nan Du、Izhak Shafran、Karthik Narasimhan、Yuan Cao
- topic_tags：agents、planning
- 关联方向：Agent / Reasoning / Inference-time Scaling / Planning
- 为什么经典：ReAct 把推理轨迹和行动轨迹放在同一循环中，是今天 tool use、web agent、GUI agent 和长程任务规划的经典起点。
- 今日新论文继承了什么问题：LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining；HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents 继承了经典 agent 论文中的问题：如何把推理、行动、工具调用和环境反馈组织成可检查的轨迹。
- 它挑战了什么经典假设：它挑战固定单轨迹、人工指定控制流或只看任务成功率的假设，转向并行、自适应和轨迹级评估。
- 它推进到什么新场景：新场景扩展到长程规划、agentic RL、支付/网页/GUI workflow 与并行推理执行。
- 预备知识：熟悉 prompting、chain-of-thought 和基础强化学习任务表述。
- 相关今日条目：
  - [LongcheerVLA-1: Gaze-Regularized Cross-Tower Conditioning for Vision-Language-Action Pretraining](https://arxiv.org/abs/2612.45830v1)（Embodied Intelligence / VLA / World Models；连接词：long-horizon）
  - [HistBound: Checking and Enforcing Authorization History Scopes for Persistent LLM Agents](https://arxiv.org/abs/2612.45906v1)（Agent Runtime / RL Infrastructure / Scheduling；连接词：llm agent）

## 12. Feedback-Aware Recommendations

- No explicit feedback signal yet; using cold-start research profile.

## 13. Source Health

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（24 条） - 时间预算已耗尽 after 24 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch

## 14. Collection Notes

- Generated at: 2026-12-30T02:58:39.218222+00:00
- Source count: 32
- Raw item count: 691
- Dedup item count: 575
- API requests total: 2
- API requests by provider: deepseek:1, kimi:1
- Cache hits: 0
- Cache misses: 6
- Benchmark appendix: reports/appendix/2026-12-30-benchmarks.md

- Report path: reports/daily/2026/12/2026-12-30.md
- 上一份报告链接：reports/daily/2026/12/2026-12-29.md
