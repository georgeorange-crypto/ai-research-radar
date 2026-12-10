# AI Research Radar - 2026-12-10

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

- Most important direction: AI Systems / HPC / Distributed Training & Inference
- Must Read count: 3 (Authorizing Agent Tool Calls on Clean Model State; FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs; RobotDLSS: Sim-to-Real Rendering from Reference Images)
- Skim count: 8 (BAIR at NeurIPS 2026; Teaching LLMs to Update Beliefs for Efficient Long-Horizon Interaction; WaDi: Weight Direction-aware Distillation for Few-step Visual Generation; Minute-Scale Forecasting of AI Data-Center Power and Cooling Load Using GPU-Level Telemetry; Training at Long Context via an Adaptive-Size Refreshable Memory)
- Watch count: 12 (BAIR at CoRL 2026; 2026 BAIR Graduate Showcase; From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail; Invisible in Space, Visible in Time: Motion Vision CAPTCHA against GUI Agents; MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving)
- Keywords: agent, nlp, robotics, framework, cs.LG, cs.AI, image, long-horizon
- Judgement: 今日主线: 模型压缩的关注点从单纯变小转向保留推理结构, 排序一致性和部署可用性.

## 1. Core Research Tracks

### 1.1 AI Systems / HPC / Distributed Training & Inference

#### Must Read
##### 1. [Authorizing Agent Tool Calls on Clean Model State](https://arxiv.org/abs/2612.15274v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-09T16:39:27+00:00
- Primary track: AI Systems / HPC / Distributed Training & Inference
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, GPU-Centric I/O / Networking / Storage, Embodied Intelligence / VLA / World Models, Compression / Reliability for AI Infrastructure
- Grounding level: abstract only
- Scores: personal=0.86, global=0.44, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Authorizing Agent Tool Calls on Clean Model State: 研究论文, 方向为“AI Systems / HPC / Distributed Training & Inference”; 主要线索: agent, cs.LG, cs.OS, framework.
- Problem: 它关注“AI Systems / HPC / Distributed Training & Inference”里的 agent, cs.LG, cs.OS, framework 等问题.
- Method/contribution: 摘要可确认它偏向评测或数据构建; 具体任务定义, 指标和样本规模需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.81 schedule deep read today. personal: 0.86, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: agent, cs.LG, cs.OS, framework, language model, nlp, release, robotics

#### Skim
- 无。

#### Watch
- [MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving](https://arxiv.org/abs/2612.09588) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.85；全局热度=0.46；炒作风险=0.00）
- [MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design](https://arxiv.org/abs/2612.15467v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.84；全局热度=0.44；炒作风险=0.00）
- [Proof or Hack? Hacks are Contagious, Intelligence is Less So](https://arxiv.org/abs/2612.15466v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.42；炒作风险=0.00）

### 1.2 GPU-Centric I/O / Networking / Storage

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [Poppins: Why Move So Many Bytes? Accelerating Serverless LLM Cold Starts with Lossless Compressio](https://arxiv.org/abs/2612.15109v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.83；全局热度=0.41；炒作风险=0.00）
- [Life in the Fast Lane: Scaling Agent Sandboxes with Cross-Node Fan-Out](https://arxiv.org/abs/2612.14394v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.82；全局热度=0.41；炒作风险=0.00）
- [Streaming Speech Generation over CXL Shared Memory](https://arxiv.org/abs/2612.13683v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.82；全局热度=0.38；炒作风险=0.00）

### 1.3 Compression / Reliability for AI Infrastructure

#### Must Read
##### 1. [FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs](https://arxiv.org/abs/2612.15379v1)
- Reading tier: MUST_READ
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-09T17:52:40+00:00
- Primary track: Compression / Reliability for AI Infrastructure
- Secondary tags: AI Systems / HPC / Distributed Training & Inference, Embodied Intelligence / VLA / World Models, Agent Runtime / RL Infrastructure / Scheduling, 模型蒸馏 / 压缩 / 高效训练
- Grounding level: abstract only
- Scores: personal=0.85, global=0.51, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs: 研究论文, 方向为“Compression / Reliability for AI Infrastructure”; 主要线索: cs.AI, cs.AR, cs.LG, fault injection.
- Problem: 它关注“Compression / Reliability for AI Infrastructure”里的 cs.AI, cs.AR, cs.LG, fault injection 等问题.
- Method/contribution: 摘要可确认它提出或引入了 cs.AI, cs.AR, cs.LG, fault injection; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.82 schedule deep read today. personal: 0.85, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: cs.AI, cs.AR, cs.LG, fault injection, language model, nlp, quantization, resilience

#### Skim
- 无。

#### Watch
- [KVBytePack: Diagnosing Byte-Level Prompt-Cache Breaks and Modeling Byte-Exact KV-Cache Compression](https://arxiv.org/abs/2612.14019v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.82；全局热度=0.51；炒作风险=0.00）
- [Decomposition-Adaptive 2-FWL: Efficient Graph Representation Learning via Cut Vertices and Separation Pairs](https://arxiv.org/abs/2612.15180v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.81；全局热度=0.41；炒作风险=0.00）
- [On the Physical Emulability of RIS-Assisted Over-the-Air Neural Computation](https://arxiv.org/abs/2612.15405v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.79；全局热度=0.42；炒作风险=0.00）

### 1.4 Agent Runtime / RL Infrastructure / Scheduling

#### Must Read
- 无。

#### Skim
- 无。

#### Watch
- [From Predicting to Deciding:A Causal Agentic Framework for Conversational Intervention Analysis in Retail](https://arxiv.org/abs/2612.15411v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.86；全局热度=0.45；炒作风险=0.00）
- [OTKnow: Measuring Closed-Book Factual Knowledge of Operational Technology Devices in LLMs](https://arxiv.org/abs/2612.15217v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.84；全局热度=0.42；炒作风险=0.00）
- [Learning to Share, Not to Reason: What Recursive Collective Intelligence Teaches LLM Agent Groups](https://arxiv.org/abs/2612.15369v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.82；全局热度=0.42；炒作风险=0.00）

### 1.5 Embodied Intelligence / VLA / World Models

#### Must Read
##### 1. [RobotDLSS: Sim-to-Real Rendering from Reference Images](https://arxiv.org/abs/2612.14021)
- Reading tier: MUST_READ
- Source: Hugging Face Daily Papers (aggregator; role=paper_source)
- Published: 2026-12-08T16:56:12+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: CV, Benchmark / 数据集 / 评测, 其他亮点, GitHub / 开源项目
- Grounding level: abstract only
- Scores: personal=0.85, global=0.50, credibility=0.87, evidence=0.85, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.44
- What it is: RobotDLSS: Sim-to-Real Rendering from Reference Images: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: diffusion, github, image, manipulation.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 diffusion, github, image, manipulation 等问题.
- Method/contribution: 摘要可确认它提出或引入了 diffusion, github, image, manipulation; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: MUST_READ editorial_priority: 0.73 schedule deep read today. personal: 0.85, relevance: 1.00.
- Suggested action: read_pdf
- Matched keywords: diffusion, evaluation, github, image, manipulation, robot, robot learning, robotics

#### Skim
##### 1. [BAIR at NeurIPS 2026](https://bair.berkeley.edu/blog/2026/12/04/bair-at-neurips-2026/)
- Reading tier: SKIM
- Source: BAIR Blog (primary; role=机构权威来源)
- Published: 2026-12-04T09:00:00+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent / 推理 / 推理时扩展 / 规划, AI Systems / HPC / Distributed Training & Inference, 上下文压缩 / 长上下文 / 记忆, CV
- Grounding level: full text
- Scores: personal=1.00, global=0.50, credibility=1.00, evidence=0.95, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=1.00
- What it is: BAIR at NeurIPS 2026 是一篇围绕 Embodied Intelligence / VLA / World Models 的研究或技术文章; 当前本地摘要依据全文抓取内容和关键词进行归纳, 核心线索包括: AI systems, RAG, VLA, agent.
- Problem: 它关注 Embodied Intelligence / VLA / World Models 中尚未被充分解决的建模, 推理, 系统或评测问题; 具体问题需要结合原文上下文进一步确认.
- Method/contribution: 它的贡献需要按正文脉络理解: 先界定问题, 再给出方法, 系统设计, 实验观察或研究范式, 而不是只用关键词归类.
- Why important to George: 该来源具备全文依据, 适合用作当天判断 Embodied Intelligence / VLA / World Models 方向变化的实质材料; personal=1.00, relevance=1.00.
- Suggested action: skim
- Matched keywords: AI systems, RAG, VLA, agent, agent benchmark, agentic, ai systems, alignment

##### 2. [Minute-Scale Forecasting of AI Data-Center Power and Cooling Load Using GPU-Level Telemetry](https://arxiv.org/abs/2612.15332v1)
- Reading tier: SKIM
- Source: arXiv AI/ML/NLP/Vision/Robotics (primary; role=paper_source)
- Published: 2026-12-09T17:19:04+00:00
- Primary track: Embodied Intelligence / VLA / World Models
- Secondary tags: Agent Runtime / RL Infrastructure / Scheduling, AI Systems / HPC / Distributed Training & Inference, Compression / Reliability for AI Infrastructure, Benchmark / 数据集 / 评测
- Grounding level: abstract only
- Scores: personal=0.83, global=0.54, credibility=1.00, evidence=1.00, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Minute-Scale Forecasting of AI Data-Center Power and Cooling Load Using GPU-Level Telemetry: 研究论文, 方向为“Embodied Intelligence / VLA / World Models”; 主要线索: cs.AI, cs.LG, framework, nlp.
- Problem: 它关注“Embodied Intelligence / VLA / World Models”里的 cs.AI, cs.LG, framework, nlp 等问题.
- Method/contribution: 摘要可确认它提出或引入了 cs.AI, cs.LG, framework, nlp; 具体训练设置, 指标和消融细节需读原文确认.
- Why important to George: Reading tier: SKIM editorial_priority: 0.81 今天快速扫读. personal: 0.83, relevance: 0.90.
- Suggested action: skim
- Matched keywords: cs.AI, cs.LG, dataset, framework, nlp, robotics

#### Watch
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [2026 BAIR Graduate Showcase](https://bair.berkeley.edu/blog/2026/07/01/grads-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling](https://arxiv.org/abs/2612.15202v1) （关注；具身智能 / VLA / 世界模型；个人相关度=0.85；全局热度=0.42；炒作风险=0.00）

## 2. Supporting AI Foundations

### Context / Memory
- [LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training](https://arxiv.org/abs/2612.03679) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.78；全局热度=0.42；炒作风险=0.00）
- [ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA](https://arxiv.org/abs/2612.14415) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.78；全局热度=0.47；炒作风险=0.00）
- [FastFrames: Video Generation at Interactive Latency](https://machinelearning.apple.com/research/fastframes-video-generation) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.66；全局热度=0.34；炒作风险=0.00）

### Generic Agents / Reasoning
- [Invisible in Space, Visible in Time: Motion Vision CAPTCHA against GUI Agents](https://arxiv.org/abs/2609.27461) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.86；全局热度=0.50；炒作风险=0.00）
- [Adaptive Parallel Reasoning: The Next Paradigm in Efficient Inference Scaling](https://bair.berkeley.edu/blog/2026/05/08/adaptive-parallel-reasoning/) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.85；全局热度=0.38；炒作风险=0.00）
- [An Adaptive Multi-Agent Framework for Decentralized Bounding-Box Fusion in Object Detection](https://arxiv.org/abs/2612.15425v1) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.83；全局热度=0.43；炒作风险=0.00）

### Reinforcement Learning
- [A^2-R1: Aesthetics Censorship Circumvention via Reinforcement Learning](https://arxiv.org/abs/2612.14375) （归档；RL；个人相关度=0.47；全局热度=0.46；炒作风险=0.00）

### Model Architecture
- [Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets](https://arxiv.org/abs/2612.14317) （归档；模型架构；个人相关度=0.44；全局热度=0.46；炒作风险=0.00）
- [Supercharging transformer residual connections](https://research.google/blog/supercharging-transformer-residual-connections/) （归档；模型架构；个人相关度=0.44；全局热度=0.40；炒作风险=0.00）

### Multimodal / VLM / CV
- [CausalViT: A Native Causal Vision Encoder at Million-Token Scale](https://arxiv.org/abs/2612.11463) （归档；CV；个人相关度=0.66；全局热度=0.49；炒作风险=0.00）
- [SAMTok-v2: A Flexible-Prompt Object Tokenizer with Dense Grounded Data at Scale](https://arxiv.org/abs/2612.14240) （归档；CV；个人相关度=0.65；全局热度=0.53；炒作风险=0.00）

### NLP
- [HyperLean: Learning to Extract and Compose from Multi-Corpus Lean 4 Proof Hypergraphs](https://arxiv.org/abs/2612.15368v1) （关注；NLP；个人相关度=0.67；全局热度=0.54；炒作风险=0.00）
- [Pac{ì}MT: Advancing Machine Translation for Underserved Eastern Lombard](https://arxiv.org/abs/2612.15190v1) （关注；NLP；个人相关度=0.63；全局热度=0.42；炒作风险=0.00）

### Open-World / Continual Learning
- [Robust Open Vocabulary Anomaly Segmentation Across Domain and Semantic Shifts](https://arxiv.org/abs/2612.15289v1) （关注；新类学习 / 开放世界学习；个人相关度=0.83；全局热度=0.41；炒作风险=0.00）

### Model Distillation
- [Can a Language Model Lose Its Global Workspace Without Changing Its Behavior?](https://arxiv.org/abs/2612.15303v1) （关注；模型蒸馏 / 模型压缩；个人相关度=0.74；全局热度=0.49；炒作风险=0.00）
- [WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales](https://arxiv.org/abs/2612.15097) （关注；模型蒸馏 / 模型压缩；个人相关度=0.70；全局热度=0.53；炒作风险=0.00）
- [On the Efficiency of Structured Pruning in Small Language Model Pretraining](https://machinelearning.apple.com/research/efficiency-structured-pruning) （关注；模型蒸馏 / 模型压缩；个人相关度=0.67；全局热度=0.29；炒作风险=0.00）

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
##### 1. [RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring](https://arxiv.org/abs/2612.15479v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work](https://arxiv.org/abs/2612.15352v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [RoboExam: A Shared-Task Benchmark for Robotic Components and Systems](https://arxiv.org/abs/2612.15228v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 4. [Cooperation Bench: Tools Are Easy, People Are Hard](https://arxiv.org/abs/2612.15271v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 5. [Physics-based Analytical+Neural Model of Current-based CiM Arrays for Rapid DNN Accuracy Evaluation and Design Space Exploration](https://arxiv.org/abs/2612.14123v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. [A Benchmark for Zero-Shot Temporal Action Detection with Multimodal Large Language Models](https://arxiv.org/abs/2612.15254v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于多模态泛化或跨域评测设计参考。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：save

##### 2. [H2RBoxGeo: Weakly Supervised Rotated Box Learning for Cross-View Object Geo-Localization](https://arxiv.org/abs/2612.15206v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [Evaluating Vector Search at Fixed Retrieval Quality: A Cross-Architecture CPU Benchmark of ANN Libraries](https://arxiv.org/abs/2612.14076v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 4. [SpectroBench: Can Vision-Language Models Read and Draw Voice?](https://arxiv.org/abs/2612.15377v1)
- 阅读层级：关注
- Source: arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：save

##### 5. [Practical Evaluation of Distributed Multi-Party Online Gaming with Multi-Access Edge Computing](https://arxiv.org/abs/2612.15146v1)
- 阅读层级：关注
- Source: arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

### Other Benchmarks
- 其余 10 个只进入附录标题列表：reports/appendix/2026-12-10-benchmarks.md

## 5. GitHub / Open Source Projects

### New / Recently Active Projects
##### 1. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-10T10:36:14+00:00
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
- Published: 2026-12-10T10:38:44+00:00
- Primary track: GitHub / 开源项目推荐
- Secondary tags: Agent / 推理 / 推理时扩展 / 规划, 上下文压缩 / 长上下文 / 记忆, Agent Runtime / RL Infrastructure / Scheduling, 工具库
- Grounding level: repo README
- Scores: personal=0.74, global=0.62, credibility=0.89, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: langgenius/dify: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: RAG, agent, agentic, framework.
- Problem: 它关注“GitHub / 开源项目推荐”里的 RAG, agent, agentic, framework 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 克隆运行 editorial_priority: 0.32 按 GitHub 项目动作处理. personal: 0.74, relevance: 0.79.
- Suggested action: clone_and_run
- Matched keywords: RAG, agent, agentic, framework, github, github.com, open-source, repository

##### 3. [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)
- Reading tier: clone_and_run
- Source: GitHub AI Research Projects (aggregator; role=code_actionability)
- Published: 2026-12-07T04:14:19+00:00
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
- Scores: personal=0.66, global=0.51, credibility=0.88, evidence=0.69, hype_risk=0.00, feedback=0.00
- Project relevance: skyfs=0.00, schedagent=0.00, verl_infrastructure=0.00, embodied_intelligence=0.00
- What it is: Paritok-official/paritok-4b-v1: 开源项目, 方向为“GitHub / 开源项目推荐”; 主要线索: agent, agentic, compression, context window.
- Problem: 它关注“GitHub / 开源项目推荐”里的 agent, agentic, compression, context window 等问题.
- Method/contribution: 这是代码仓库条目; 优先检查 README, 示例, 许可证和是否有可复现实验入口.
- Why important to George: Reading tier: 研读代码 editorial_priority: 0.17 按 GitHub 项目动作处理. personal: 0.66, relevance: 0.69.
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

- [Invisible in Space, Visible in Time: Motion Vision CAPTCHA against GUI Agents](https://arxiv.org/abs/2609.27461)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.86
  - 建议行动：watch
- [MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving](https://arxiv.org/abs/2612.09588)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：AI 系统 / HPC / 分布式训练与推理，personal 0.85
  - 建议行动：watch
- [RobotDLSS: Sim-to-Real Rendering from Reference Images](https://arxiv.org/abs/2612.14021)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.85
  - 建议行动：read_pdf
- [Adaptive Parallel Reasoning: The Next Paradigm in Efficient Inference Scaling](https://bair.berkeley.edu/blog/2026/05/08/adaptive-parallel-reasoning/)
  - 学校 / 实验室：UC Berkeley
  - 类型：dataset
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.85
  - 建议行动：watch
- [WaDi: Weight Direction-aware Distillation for Few-step Visual Generation](https://arxiv.org/abs/2612.12549)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：模型蒸馏 / 模型压缩，personal 0.84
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

### 1. [Transformer-XL](https://arxiv.org/abs/1901.02860)（2019）
- 作者：Zihang Dai、Zhilin Yang、Yiming Yang、Jaime Carbonell、Quoc V. Le、Ruslan Salakhutdinov
- topic_tags：context_compression、long_context、model_architecture
- 关联方向：Context Compression / Long Context / Memory、Model Architecture
- 为什么经典：它系统化处理长距离依赖和跨片段记忆，适合回看今天关于长上下文、状态压缩和记忆复用的新工作。
- 今日新论文继承了什么问题：Authorizing Agent Tool Calls on Clean Model State；FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs 延续了经典工作里的核心问题：有限上下文、外部记忆与状态复用如何支撑更长程的推理。
- 它挑战了什么经典假设：它挑战的是静态检索、固定窗口或只读记忆的假设，转向会随新证据更新的工作记忆和缓存管理。
- 它推进到什么新场景：新场景从语言建模推进到 agent memory、动态 workflow 和长上下文服务系统。
- 预备知识：熟悉 Transformer 自注意力和语言模型训练。
- 相关今日条目：
  - [Authorizing Agent Tool Calls on Clean Model State](https://arxiv.org/abs/2612.15274v1)（AI Systems / HPC / Distributed Training & Inference；连接词：memory）
  - [FR-FP4: Designing a Fault-Resilient FP4 Quantization for LLMs](https://arxiv.org/abs/2612.15379v1)（Compression / Reliability for AI Infrastructure；连接词：memory）

### 2. [Megatron-LM](https://arxiv.org/abs/1909.08053)（2019）
- 作者：Mohammad Shoeybi、Mostofa Patwary、Raul Puri、Patrick LeGresley、Jared Casper、Bryan Catanzaro
- topic_tags：ai_systems、model_architecture
- 关联方向：Model Architecture、Other Highlights
- 为什么经典：Megatron-LM 是大模型并行训练系统的代表工作，适合放在今天 AI systems、serving、inference 和训练基础设施新闻旁边重读。
- 今日新论文继承了什么问题：Authorizing Agent Tool Calls on Clean Model State 与这篇经典论文共享一个概念问题，而不仅是关键词重合。
- 它挑战了什么经典假设：需要阅读新论文后确认它是否改变了经典论文中的数据、模型或评估假设。
- 它推进到什么新场景：暂时把它作为背景坐标，用来判断新工作是否只是换任务，还是确实推进了方法边界。
- 相关今日条目：
  - [Authorizing Agent Tool Calls on Clean Model State](https://arxiv.org/abs/2612.15274v1)（AI Systems / HPC / Distributed Training & Inference；连接词：serving）

## 12. Feedback-Aware Recommendations

- No explicit feedback signal yet; using cold-start research profile.

## 13. Source Health

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（22 条） - 时间预算已耗尽 after 22 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch

## 14. Collection Notes

- Generated at: 2026-12-10T10:43:57.421125+00:00
- Source count: 32
- Raw item count: 686
- Dedup item count: 565
- API requests total: 7
- API requests by provider: deepseek:6, kimi:1
- Cache hits: 0
- Cache misses: 6
- Benchmark appendix: reports/appendix/2026-12-10-benchmarks.md

- Report path: reports/daily/2026/12/2026-12-10.md
- 上一份报告链接：reports/daily/2026/12/2026-12-09.md
