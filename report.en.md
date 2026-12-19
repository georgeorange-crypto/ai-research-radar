# AI Research Radar - 2026-12-19

- Profile: George Research Profile v2
- Summary mode: single
- Provider: deepseek
- Model: deepseek-v4-flash

- LLM summary calls: 7
- Estimated cost: RMB 0.0 / 1.0
- Last LLM error: provider=deepseek; model=deepseek-v4-flash; base_url=https://api.deepseek.com; HTTP status=n/a; error=Could not parse JSON response:
- provider_disabled: kimi
- reason: unauthorized



## 0. Daily Overview

- Most important direction: Embodied Intelligence / VLA / World Models
- Must Read count: 1 (Juno: a Volumetric Foundation Model for Breast MRI)
- Skim count: 8 (BAIR at NeurIPS 2026; Teaching LLMs to Update Beliefs for Efficient Long-Horizon Interaction; ReAdam: Reformulating Adam for Low-bit Quantization; BAIR at CDC 2026; Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving)
- Watch count: 12 (BAIR at CoRL 2026; Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction; ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation; How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference; Building Agentic Inference Platforms: The Case for Storage)
- Keywords: agent, framework, cs.AI, nlp, robotics, benchmark, detection, alignment
- Judgement: 今日主线: 围绕《Juno: a Volumetric Foundation Model for Breast MRI》展开, 建议从其问题设定和可复现实验切入.

## 1. Core Research Tracks

### 1.1 AI Systems / HPC / Distributed Training & Inference

#### Must Read
- 无。

#### Skim
##### 1. [Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving](https://arxiv.org/abs/2612.29390v1)
- Reading tier: SKIM
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-17T18:50:32+00:00
- Primary track: AI Systems / HPC / Distributed Training & Inference
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, Compression / Reliability for AI Infrastructure, GPU-Centric I/O / Networking / Storage, Embodied Intelligence / VLA / World Models
- Grounding level: abstract only
- Scores: personal=0.81, global=0.52, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.22, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving: 研究论文, 方向为“AI Systems / HPC / Distributed Training & Inference”; 主要线索: KV-cache, admission control, agent, agent serving.
- Problem: 它关注“AI Systems / HPC / Distributed Training & Inference”里的 KV-cache, admission control, agent, agent serving 等问题.
- Method/contribution: 方法细节未在摘要中充分展开, 细节需读原文确认.
- Why important to George: Reading tier: SKIM editorial_priority: 0.78 今天快速扫读. personal: 0.81, relevance: 1.00.
- Suggested action: skim
- Matched keywords: KV-cache, admission control, agent, agent serving, cluster, cs.DC, cs.LG, cs.PF

#### Watch
- [ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation](https://arxiv.org/abs/2612.29305v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.84；全局热度=0.40；炒作风险=0.00）
- [Recurva: Explicit Recursive Self-Improvement via Nested Loops](https://arxiv.org/abs/2612.29132v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.41；炒作风险=0.00）
- [Not All Dot Products Are Equal: The Hidden MMA Arithmetic Design Space Drives Cross-Architecture LLM Inference Gaps](https://arxiv.org/abs/2612.26952v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.82；全局热度=0.50；炒作风险=0.00）

### 1.2 GPU-Centric I/O / Networking / Storage

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [Building Agentic Inference Platforms: The Case for Storage](https://arxiv.org/abs/2612.29155v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.83；全局热度=0.40；炒作风险=0.00）
- [DIC: Decoupling GPU-Initiated Communication from RNIC Control Interfaces](https://arxiv.org/abs/2612.28874v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.82；全局热度=0.39；炒作风险=0.00）
- [WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors](https://arxiv.org/abs/2612.29162v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.80；全局热度=0.39；炒作风险=0.00）

### 1.3 Compression / Reliability for AI Infrastructure

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [Self-Sparsifying Representations in Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2612.29447v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.82；全局热度=0.40；炒作风险=0.00）
- [Contention-Aware On-Device LLM Inference with Quality-Predicted KV Cache Compression](https://arxiv.org/abs/2612.27983v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.77；全局热度=0.39；炒作风险=0.00）
- [Beyond Static Fidelity: Append-Observational Distortion for KV Cache Compression](https://arxiv.org/abs/2612.27765v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.77；全局热度=0.39；炒作风险=0.00）

### 1.4 Agent Runtime / RL Infrastructure / Scheduling

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [Learning to Bargain Through an Allocation-Sensitive Value Bridge](https://arxiv.org/abs/2612.29219v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.80；全局热度=0.39；炒作风险=0.00）
- [Concise by Design: Right-Sizing Agent Communication Networks](https://arxiv.org/abs/2612.28309v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.77；全局热度=0.38；炒作风险=0.00）
- [Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.55；全局热度=0.51；炒作风险=0.00）

### 1.5 Embodied Intelligence / VLA / World Models

#### Must Read
##### 1. [Juno: a Volumetric Foundation Model for Breast MRI](https://arxiv.org/abs/2612.29117v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-17T16:48:03+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, CV, Benchmark / 数据集 / 评测, NLP
- Grounding level: abstract only
- Scores: personal=0.86, global=0.51, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Juno: a Volumetric Foundation Model for Breast MRI: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: cs.AI, cs.CV, detection, image.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 cs.AI, cs.CV, detection, image 等问题.
- Method/contribution: 摘要可确认它提出或引入了 cs.AI, cs.CV, detection, image; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.80 schedule deep read today. personal: 0.86, relevance: 0.96.
- Suggested action: read_pdf
- Matched keywords: benchmark, cs.AI, cs.CV, detection, image, nlp, robotics, segmentation

#### Skim
##### 1. [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/)
- Reading tier: SKIM
- Source: BAIR Blog (primary; role=机构权威来源)
- Published: 2026-12-04T09:00:00+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent / 推理 / 推理时扩展 / 规划, AI Systems / HPC / Distributed Training & Inference, 上下文压缩 / 长上下文 / 记忆, CV
- Grounding level: full text
- Scores: personal=0.99, global=0.45, credibility=1.00, evidence=0.95, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=1.00
- What it is: BAIR at NeurIPS 2026 是一篇围绕 Embodied Intelligence / VLA / World Models 的研究或技术文章; 当前本地摘要依据全文抓取内容和关键词进行归纳, 核心线索包括: AI systems, RAG, VLA, agent.
- Problem: 它关注 Embodied Intelligence / VLA / World Models 中尚未被充分解决的建模, 推理, 系统或评测问题; 具体问题需要结合原文上下文进一步确认.
- Method/contribution: 它的贡献需要按正文脉络理解: 先界定问题, 再给出方法, 系统设计, 实验观察或研究范式, 而不是只用关键词归类.
- Why important to George: 该来源具备全文依据, 适合用作当天判断 Embodied Intelligence / VLA / World Models 方向变化的实质材料; personal=0.99, relevance=1.00.
- Suggested action: skim
- Matched keywords: AI systems, RAG, VLA, agent, agent benchmark, agentic, ai systems, alignment

##### 2. [ReAdam: Reformulating Adam for Low-bit Quantization](https://arxiv.org/abs/2612.29311v1)
- Reading tier: SKIM
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-17T18:18:16+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, Compression / Reliability for AI Infrastructure, AI Systems / HPC / Distributed Training & Inference, Learning Methods / Optimization / Representation Learning
- Grounding level: abstract only
- Scores: personal=0.85, global=0.49, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: ReAdam: Reformulating Adam for Low-bit Quantization: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: compression, cs.AI, cs.LG, github.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 compression, cs.AI, cs.LG, github 等问题.
- Method/contribution: 摘要可确认它提出或引入了 compression, cs.AI, cs.LG, github; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: SKIM editorial_priority: 0.79 今天快速扫读. personal: 0.85, relevance: 0.96.
- Suggested action: skim
- Matched keywords: compression, cs.AI, cs.LG, github, gradient, nlp, optimizer, quantization

#### Watch
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction](https://arxiv.org/abs/2612.28983) （关注；具身智能 / VLA / 世界模型；个人相关度=0.85；全局热度=0.51；炒作风险=0.00）
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](https://bair.berkeley.edu/blog/2026/12/02/peel/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.84；全局热度=0.42；炒作风险=0.00）

## 2. Supporting AI Foundations

### Context / Memory
- [REMORY: Learning Residual Memory for Context Compaction](https://arxiv.org/abs/2610.11287) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.64；全局热度=0.42；炒作风险=0.00）

### Generic Agents / Reasoning
- [WoodCrafter: Functional Design of Wooden Assemblies through Joinery and Physical Reasoning](https://arxiv.org/abs/2612.09051) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.77；全局热度=0.41；炒作风险=0.00）
- [Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis](https://arxiv.org/abs/2612.28290) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.75；全局热度=0.51；炒作风险=0.00）
- [AI Agents Need Persistent Awareness, Not Just External Memory](https://machinelearning.apple.com/research/persistent-awareness-external-memory) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.74；全局热度=0.30；炒作风险=0.00）

### Reinforcement Learning
- [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo/) （关注；RL；个人相关度=0.82；全局热度=0.50；炒作风险=0.00）

### Model Architecture
- [ULoC: A Sparse Foundation Model for the Unified Ladder of Causation](https://arxiv.org/abs/2612.27545) （归档；模型架构；个人相关度=0.53；全局热度=0.48；炒作风险=0.00）
- [Supercharging transformer residual connections](https://research.google/blog/supercharging-transformer-residual-connections/) （归档；模型架构；个人相关度=0.44；全局热度=0.40；炒作风险=0.00）

### Multimodal / VLM / CV
- [Scaling Laws for Rosetta Neurons: Universality, Superposition, and Specialization](https://bair.berkeley.edu/blog/2026/12/14/rosetta-neuron-scaling/) （关注；CV；个人相关度=0.76；全局热度=0.48；炒作风险=0.00）
- [HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds](https://arxiv.org/abs/2612.22396) （关注；CV；个人相关度=0.70；全局热度=0.44；炒作风险=0.00）

### NLP
- [How Often Should ASR Systems Refresh Their Vocabulary? Evidence from Emerging Names and Repeated Rare Words](https://arxiv.org/abs/2612.29323v1) （归档；NLP；个人相关度=0.56；全局热度=0.46；炒作风险=0.00）
- [Scaling Laws for Speech-Only Language Models](https://machinelearning.apple.com/research/scaling-laws-speech-models) （归档；NLP；个人相关度=0.50；全局热度=0.40；炒作风险=0.00）

### Open-World / Continual Learning
- [On Post-Hoc Dimensionality Reduction of Text Embeddings](https://arxiv.org/abs/2612.29450v1) （关注；新类学习 / 开放世界学习；个人相关度=0.65；全局热度=0.37；炒作风险=0.00）

### Model Distillation
- [A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth](https://arxiv.org/abs/2612.28238) （关注；模型蒸馏 / 模型压缩；个人相关度=0.66；全局热度=0.48；炒作风险=0.00）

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
##### 1. [Ageval: Composable and Durable Framework for Evaluating Long-Running Agents](https://arxiv.org/abs/2612.28044)
- 阅读层级：关注
- Source: Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [DECIDE Benchmark: Decision Evaluation in Calls](https://arxiv.org/abs/2612.28106)
- 阅读层级：关注
- Source: Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [Tail2Drive: A Collaborative Benchmark for Long-Tail Driving](https://arxiv.org/abs/2612.29206v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 4. [Performance Evaluation of VibeCodeHPC with a Supervisor LLM](https://arxiv.org/abs/2612.26647v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 5. [Benchmarking Embodied Fluid Intelligence](https://arxiv.org/abs/2612.29393v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. [MisLocus: A single-cell imaging benchmark for protein mislocalization](https://arxiv.org/abs/2612.29218v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 2. [Scheduler-Aware Evaluation of Job Duration Prediction in HPC Scheduling](https://arxiv.org/abs/2612.27045v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [HierGeo: Place-Aware Image-Text Retrieval for Earth Observation](https://arxiv.org/abs/2612.29418v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 4. [MirageBench: When Does Lagged Causal Discovery Survive Latent Confounding?](https://arxiv.org/abs/2612.29138v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 5. [Expert-Reviewed Benchmark and Domain-Specialized LLM for Subsurface Well-Log Interpretation](https://arxiv.org/abs/2612.29327v1)
- 阅读层级：归档
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

### Other Benchmarks
- 其余 8 个只进入附录标题列表：reports/appendix/2026-12-19-benchmarks.md

## 5. GitHub / Open Source Projects

### New / Recently Active Projects
##### 1. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-19T01:31:47+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: AI Systems / HPC / Distributed Training & Inference, Agent Runtime / RL Infrastructure / Scheduling, 工具库
- Grounding level: repo README
- Scores: personal=0.81, global=0.62, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: NousResearch/hermes-agent: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: GPU cluster, agent, cluster, github.
- Problem: 它关注“GitHub / 开源项目推荐”里的 GPU cluster, agent, cluster, github 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.35 按 GitHub 项目动作处理. personal: 0.81, relevance: 0.95.
- Suggested action: clone_and_run
- Matched keywords: GPU cluster, agent, cluster, github, github.com, gpu, open-source

##### 2. [langgenius/dify](https://github.com/langgenius/dify)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-19T00:44:52+00:00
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

##### 3. [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-16T08:31:49+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 上下文压缩 / 长上下文 / 记忆, Agent / 推理 / 推理时扩展 / 规划, Agent Runtime / RL Infrastructure / Scheduling, 工具库
- Grounding level: repo README
- Scores: personal=0.65, global=0.59, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: datawhalechina/hello-agents: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: RAG, agent, agentic, github.
- Problem: 它关注“GitHub / 开源项目推荐”里的 RAG, agent, agentic, github 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.25 按 GitHub 项目动作处理. personal: 0.65, relevance: 0.62.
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

##### 3. [microsoft/MInference](https://github.com/microsoft/MInference)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-11-24T00:44:48+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: 上下文压缩 / 长上下文 / 记忆, 模型架构, AI Systems / HPC / Distributed Training & Inference, 其他亮点, 工具库
- Grounding level: repo README
- Scores: personal=0.65, global=0.51, credibility=0.88, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: microsoft/MInference: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: attention, github, github.com, inference.
- Problem: 它关注“GitHub / 开源项目推荐”里的 attention, github, github.com, inference 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.17 按 GitHub 项目动作处理. personal: 0.65, relevance: 0.65.
- Suggested action: clone_and_run
- Matched keywords: attention, github, github.com, inference, long-context, open-source, release, sparse attention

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

- [Juno: a Volumetric Foundation Model for Breast MRI](https://arxiv.org/abs/2612.29117v1)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.86
  - 建议行动：read_pdf
- [Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction](https://arxiv.org/abs/2612.28983)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.85
  - 建议行动：watch
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](https://bair.berkeley.edu/blog/2026/12/02/peel/)
  - 学校 / 实验室：UC Berkeley
  - 类型：blog
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.84
  - 建议行动：watch
- [Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image Generators](https://bair.berkeley.edu/blog/2026/12/13/fdfo/)
  - 学校 / 实验室：UC Berkeley
  - 类型：dataset
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：RL，personal 0.82
  - 建议行动：watch
- [Giving robots a better feel for object manipulation](https://www.csail.mit.edu/news/giving-robots-better-feel-object-manipulation-0)
  - 学校 / 实验室：MIT
  - 类型：blog
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.81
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

### 1. [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385)（2015）
- 作者：Kaiming He、Xiangyu Zhang、Shaoqing Ren、Jian Sun
- topic_tags：cv、model_architecture
- 关联方向：CV、Model Architecture
- 为什么经典：ResNet 解决了深层网络训练退化问题，是视觉模型架构、残差连接和现代表示学习的基础参照。
- 今日新论文继承了什么问题：Juno: a Volumetric Foundation Model for Breast MRI 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [Juno: a Volumetric Foundation Model for Breast MRI](https://arxiv.org/abs/2612.29117v1)（Embodied Intelligence / VLA / World Models；连接词：detection、segmentation）

## 12. Feedback-Aware Recommendations

- No explicit feedback signal yet; using cold-start research profile.

## 13. Source Health

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（24 条） - 时间预算已耗尽 after 24 items
- Meta AI Blog：0 items（0 条） - fetch completed with 0 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch

## 14. Collection Notes

- Generated at: 2026-12-19T01:34:39.007842+00:00
- Source count: 31
- Raw item count: 675
- Dedup item count: 554
- API requests total: 7
- API requests by provider: deepseek:6, kimi:1
- Cache hits: 0
- Cache misses: 6
- Benchmark appendix: reports/appendix/2026-12-19-benchmarks.md

- Report path: reports/daily/2026/12/2026-12-19.md
- 上一份报告链接：reports/daily/2026/12/2026-12-18.md
