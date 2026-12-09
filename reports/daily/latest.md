# AI Research Radar - 2026-12-09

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
- 必读数量：3（VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models；MobileMambaV2: Scaling Multi-Receptive Visual Mamba Networks；XnYGZip: GPU-Native Spatial Coding for Error-Bounded Point Cloud Compression）
- 略读数量：8（BAIR at NeurIPS 2026；Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning；Teaching LLMs to Update Beliefs for Efficient Long-Horizon Interaction；AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent；vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics）
- 关注数量：12（BAIR at CoRL 2026；2026 BAIR Graduate Showcase；How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference；Adaptive Parallel Reasoning: The Next Paradigm in Efficient Inference Scaling；Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation）
- 关键词：agent、attention、inference、agentic、VLA、github、language model、planning
- 判断：今日主线：模型压缩的关注点从单纯变小转向保留推理结构、排序一致性和部署可用性。

## 1. 核心研究方向

### 1.1 AI 系统 / HPC / 分布式训练与推理

#### 必读
- 无。

#### 略读
- 无。

#### 关注
- [Blaze: Portable ML Compilation From Plain Loops for Humans and Agents](https://arxiv.org/abs/2612.13627v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.84；全局热度=0.43；炒作风险=0.00）
- [OverDrive: Fast and Fresh Serving of Vision-Language Driving Programs on Camera Streams](https://arxiv.org/abs/2612.13518v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.43；炒作风险=0.00）
- [Engineering Markov Blankets for Clinical Triage: Triadic Active Inference Analysis of Interactive Scheduling Artifacts](https://arxiv.org/abs/2612.13629v1) （关注；AI 系统 / HPC / 分布式训练与推理；个人相关度=0.83；全局热度=0.42；炒作风险=0.00）

### 1.2 GPU 中心 I/O / 网络 / 存储

#### 必读
##### 1. [XnYGZip: GPU-Native Spatial Coding for Error-Bounded Point Cloud Compression](https://arxiv.org/abs/2612.12789v1)
- 阅读优先级：必读
- 来源：arXiv Systems/HPC/GPU Data Path（一手来源；角色=论文来源）
- 发布时间：2026-12-08T09:16:11+00:00
- 主方向：GPU 中心 I/O / 网络 / 存储
- 次级标签：AI 系统 / HPC / 分布式训练与推理、AI 基础设施压缩 / 可靠性、Agent 运行时 / RL 基础设施 / 调度、具身智能 / VLA / 世界模型
- 依据层级：仅摘要
- 评分：个人相关度=0.85，全局热度=0.49，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.44、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：XnYGZip: GPU-Native Spatial Coding for Error-Bounded Point Cloud Compression：研究论文，方向为“GPU 中心 I/O / 网络 / 存储”；主要线索：GPU compression、HPC、compression、cs.DC。
- 问题：它关注“GPU 中心 I/O / 网络 / 存储”里的 GPU compression、HPC、compression、cs.DC 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 GPU compression、HPC、compression、cs.DC；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：必读 编辑优先级：0.81 今天安排深读。 个人相关度：0.85，研究相关度：1.00。
- 建议动作：读 PDF
- 命中关键词：GPU compression、HPC、compression、cs.DC、cs.PF、data path、gpu、redundancy

#### 略读
- 无。

#### 关注
- [Streaming Speech Generation over CXL Shared Memory](https://arxiv.org/abs/2612.13683v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.82；全局热度=0.41；炒作风险=0.00）
- [Toward Self-Evolving AI Agents: Wireless Digital Twins as Training Grounds](https://arxiv.org/abs/2612.13520v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.80；全局热度=0.44；炒作风险=0.00）
- [Deployment-Efficiency Claims in Federated IoT Intrusion Detection: Evidence, Complexity, and Cost Trade-offs](https://arxiv.org/abs/2612.11430v1) （关注；GPU 中心 I/O / 网络 / 存储；个人相关度=0.77；全局热度=0.39；炒作风险=0.00）

### 1.3 AI 基础设施压缩 / 可靠性

#### 必读
- 无。

#### 略读
- 无。

#### 关注
- [Predicting transport-induced latency thresholds in post-quantum TLS 1.3 and QUIC handshakes](https://arxiv.org/abs/2612.12600v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.77；全局热度=0.40；炒作风险=0.00）
- [Label noise improves implicit regularization in linear networks for matrix sensing](https://arxiv.org/abs/2612.13581v1) （关注；AI 基础设施压缩 / 可靠性；个人相关度=0.73；全局热度=0.41；炒作风险=0.00）

### 1.4 Agent 运行时 / RL 基础设施 / 调度

#### 必读
- 无。

#### 略读
##### 1. [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://arxiv.org/abs/2612.13684v1)
- 阅读优先级：略读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-08T18:56:50+00:00
- 主方向：Agent 运行时 / RL 基础设施 / 调度
- 次级标签：Agent / 推理 / 推理时扩展 / 规划、具身智能 / VLA / 世界模型、NLP、GitHub / 开源项目
- 依据层级：仅摘要
- 评分：个人相关度=0.83，全局热度=0.46，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent：研究论文，方向为“Agent 运行时 / RL 基础设施 / 调度”；主要线索：agent、corpus、cs.AI、cs.CL。
- 问题：它关注“Agent 运行时 / RL 基础设施 / 调度”里的 agent、corpus、cs.AI、cs.CL 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 agent、corpus、cs.AI、cs.CL；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：略读 编辑优先级：0.80 今天快速扫读。 个人相关度：0.83，研究相关度：0.88。
- 建议动作：快速扫读
- 命中关键词：agent、corpus、cs.AI、cs.CL、dataset、dialogue、github、llm agent

#### 关注
- [Training Language Models to Orchestrate Their Own Exploration](https://arxiv.org/abs/2612.13552v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.83；全局热度=0.42；炒作风险=0.00）
- [Reference-Free Skill-Based Self-Evolution for Professional Work](https://arxiv.org/abs/2612.13587v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.82；全局热度=0.42；炒作风险=0.00）
- [Execution-Verified Multiagent Pipelines for Natural Language Visualization Code Generation](https://arxiv.org/abs/2612.13330v1) （关注；Agent 运行时 / RL 基础设施 / 调度；个人相关度=0.78；全局热度=0.42；炒作风险=0.00）

### 1.5 具身智能 / VLA / 世界模型

#### 必读
##### 1. [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611v1)
- 阅读优先级：必读
- 来源：arXiv AI/ML/NLP/Vision/Robotics（一手来源；角色=论文来源）
- 发布时间：2026-12-08T18:02:58+00:00
- 主方向：具身智能 / VLA / 世界模型
- 次级标签：Agent / 推理 / 推理时扩展 / 规划、其他亮点、CV、NLP
- 依据层级：仅摘要
- 评分：个人相关度=0.93，全局热度=0.42，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.88
- 是什么：VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models：研究论文，方向为“具身智能 / VLA / 世界模型”；主要线索：VLA、VLM、annotation、cs.CV。
- 问题：它关注“具身智能 / VLA / 世界模型”里的 VLA、VLM、annotation、cs.CV 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 VLA、VLM、annotation、cs.CV；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：必读 编辑优先级：0.83 今天安排深读。 个人相关度：0.93，研究相关度：1.00。
- 建议动作：读 PDF
- 命中关键词：VLA、VLM、annotation、cs.CV、cs.RO、github、language model、nlp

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

##### 2. [vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics](https://arxiv.org/abs/2612.13120v1)
- 阅读优先级：略读
- 来源：arXiv Systems/HPC/GPU Data Path（一手来源；角色=论文来源）
- 发布时间：2026-12-08T13:02:58+00:00
- 主方向：具身智能 / VLA / 世界模型
- 次级标签：AI 系统 / HPC / 分布式训练与推理、GPU 中心 I/O / 网络 / 存储、其他亮点、Benchmark / 数据集 / 评测
- 依据层级：仅摘要
- 评分：个人相关度=0.82，全局热度=0.52，可信度=1.00，证据强度=1.00，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.22、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.22
- 是什么：vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics：研究论文，方向为“具身智能 / VLA / 世界模型”；主要线索：HPC、VLA、attention、cs.PF。
- 问题：它关注“具身智能 / VLA / 世界模型”里的 HPC、VLA、attention、cs.PF 等问题。
- 方法 / 贡献：摘要可确认它提出或引入了 HPC、VLA、attention、cs.PF；具体训练设置、指标和消融细节需读原文确认。
- 为什么对 George 重要：阅读优先级：略读 编辑优先级：0.80 今天快速扫读。 个人相关度：0.82，研究相关度：1.00。
- 建议动作：快速扫读
- 命中关键词：HPC、VLA、attention、benchmark、cs.PF、cs.RO、data path、inference

#### 关注
- [BAIR at CoRL 2026](https://bair.berkeley.edu/blog/2026/11/09/bair-at-corl-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.98；全局热度=0.44；炒作风险=0.00）
- [2026 BAIR Graduate Showcase](https://bair.berkeley.edu/blog/2026/07/01/grads-2026/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.97；全局热度=0.41；炒作风险=0.00）
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](https://bair.berkeley.edu/blog/2026/12/02/peel/) （关注；具身智能 / VLA / 世界模型；个人相关度=0.85；全局热度=0.47；炒作风险=0.00）

## 2. 支撑性 AI 基础方向

### 上下文 / 记忆
- [LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://arxiv.org/abs/2612.11533) （关注；上下文压缩 / 长上下文 / 记忆；个人相关度=0.65；全局热度=0.43；炒作风险=0.00）

### 通用 Agent / 推理
- [Adaptive Parallel Reasoning: The Next Paradigm in Efficient Inference Scaling](https://bair.berkeley.edu/blog/2026/05/08/adaptive-parallel-reasoning/) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.85；全局热度=0.38；炒作风险=0.00）
- [Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought](https://arxiv.org/abs/2612.07018) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.74；全局热度=0.47；炒作风险=0.00）
- [StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation](https://arxiv.org/abs/2612.11333) （关注；Agent / 推理 / 推理时扩展 / 规划；个人相关度=0.73；全局热度=0.52；炒作风险=0.00）

### 强化学习
- [Theoretical Limits of Language Model Alignment](https://machinelearning.apple.com/research/theoretical-limits-alignment) （归档；RL；个人相关度=0.45；全局热度=0.29；炒作风险=0.00）

### 模型架构
- [Unlimited OCR Works](https://arxiv.org/abs/2606.23050) （归档；模型架构；个人相关度=0.45；全局热度=0.41；炒作风险=0.00）
- [Supercharging transformer residual connections](https://research.google/blog/supercharging-transformer-residual-connections/) （归档；模型架构；个人相关度=0.44；全局热度=0.40；炒作风险=0.00）

### 多模态 / VLM / 计算机视觉
- [Code Any Shape: Feedforward 3D Program Generation from a Single Image](https://arxiv.org/abs/2612.11712) （关注；CV；个人相关度=0.68；全局热度=0.54；炒作风险=0.00）
- [DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer](https://arxiv.org/abs/2612.12225) （归档；CV；个人相关度=0.62；全局热度=0.50；炒作风险=0.00）

### NLP
- [WüNLP at COILD-INDIC-MT 2026: LoRA-Tuned LLMs for Direct Indic-Indic Translation and the Cost of Romanization](https://arxiv.org/abs/2612.13565v1) （关注；NLP；个人相关度=0.68；全局热度=0.42；炒作风险=0.00）
- [The Mismeasure of Toxicity: Most Published Scores Cannot Be Identified, Reproduced, or Validated](https://arxiv.org/abs/2612.13623v1) （关注；NLP；个人相关度=0.64；全局热度=0.43；炒作风险=0.00）

### 开放世界 / 持续学习
- 无。

### 模型蒸馏
- [MiniMax-H3 on Ascend NPUs: Comprehensive Optimization for Efficient Deployment](https://arxiv.org/abs/2612.09934) （关注；模型蒸馏 / 模型压缩；个人相关度=0.81；全局热度=0.47；炒作风险=0.00）
- [Quantization Everywhere with Rotated Fourier Surrogate](https://arxiv.org/abs/2612.00568) （关注；模型蒸馏 / 模型压缩；个人相关度=0.78；全局热度=0.47；炒作风险=0.00）
- [DoZero: Tiny Portuguese Embedding Models Trained from Scratch](https://arxiv.org/abs/2612.13444v1) （关注；模型蒸馏 / 模型压缩；个人相关度=0.77；全局热度=0.43；炒作风险=0.00）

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
##### 1. [ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training](https://arxiv.org/abs/2612.09708)
- 阅读层级：关注
- 来源：Hugging Face Daily Papers
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 2. [Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](https://arxiv.org/abs/2612.13673v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 3. [TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images](https://arxiv.org/abs/2612.13699v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 4. [AI4Sci-Bench: End-To-End Science Tasks for AI Agents](https://arxiv.org/abs/2612.13502v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

##### 5. [Noesis: Enterprise Knowledge Retrieval Without Confabulation -- Conversations, Cross-Domain Synthesis, and Numerical Reasoning at Any Model Scale](https://arxiv.org/abs/2612.13449v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估 agent 规划、执行或环境交互能力。
- 适合用于什么研究：适合用于 agent evaluation / memory / long-horizon planning 相关实验。
- 可否作为实验基准：可以优先评估是否作为实验基准。
- 建议行动：use_as_eval

### Interesting Benchmarks
##### 1. [FORGE-Bench: Factory-Oriented Reasoning and Generation Evaluation for Industrial Video Generation](https://arxiv.org/abs/2612.13637v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：save

##### 2. [VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms](https://arxiv.org/abs/2612.13613v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 3. [PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding](https://arxiv.org/abs/2612.13404v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：save

##### 4. [Multitask, Every Region, All at Once: Region-Conditioned Simulation-Based Inference with Signal Detection and Region Evaluation at Colliders](https://arxiv.org/abs/2612.13657v1)
- 阅读层级：关注
- 来源：arXiv AI/ML/NLP/Vision/Robotics
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

##### 5. [Benchmarking the Maturity of Large Language Models for O-RAN: Knowledge, Network-State Interpretation, and Intent-Driven Control with Simulator-Verified Scoring](https://arxiv.org/abs/2612.12787v1)
- 阅读层级：关注
- 来源：arXiv Systems/HPC/GPU Data Path
- 证据来源：仅摘要
- benchmark 评估什么能力：评估摘要中描述的任务能力；具体指标需打开原文确认。
- 适合用于什么研究：适合用于评测协议、指标设计或负样本构造参考；是否纳入实验需看任务贴合度。
- 可否作为实验基准：暂不作为核心基准，先保存评测协议和指标设计。
- 建议行动：skim

### Other Benchmarks
- 其余 7 个只进入附录标题列表：reports/appendix/2026-12-09-benchmarks.md

## 5. GitHub / 开源项目

### New / Recently Active Projects
##### 1. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- 阅读优先级：克隆运行
- 来源：GitHub AI Research Projects（聚合来源；角色=代码可操作性来源）
- 发布时间：2026-12-09T06:54:48+00:00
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
- 发布时间：2026-12-09T06:58:58+00:00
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
- 评分：个人相关度=0.65，全局热度=0.59，可信度=0.89，证据强度=0.69，炒作风险=0.00，反馈=0.00
- 项目相关性：skyfs=0.00、schedagent=0.00、verl_infrastructure=0.00、embodied_intelligence=0.00
- 是什么：datawhalechina/hello-agents：开源项目，方向为“GitHub / 开源项目推荐”；主要线索：RAG、agent、agentic、github。
- 问题：它关注“GitHub / 开源项目推荐”里的 RAG、agent、agentic、github 等问题。
- 方法 / 贡献：这是代码仓库条目；优先检查 README、示例、许可证和是否有可复现实验入口。
- 为什么对 George 重要：阅读优先级：克隆运行 编辑优先级：0.25 按 GitHub 项目动作处理。 个人相关度：0.65，研究相关度：0.62。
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

- [Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning](https://arxiv.org/abs/2612.11154)
  - 学校 / 实验室：Hugging Face
  - 类型：paper
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.86
  - 建议行动：skim
- [Adaptive Parallel Reasoning: The Next Paradigm in Efficient Inference Scaling](https://bair.berkeley.edu/blog/2026/05/08/adaptive-parallel-reasoning/)
  - 学校 / 实验室：UC Berkeley
  - 类型：dataset
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：Agent / 推理 / 推理时扩展 / 规划，personal 0.85
  - 建议行动：watch
- [How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference](https://bair.berkeley.edu/blog/2026/12/02/peel/)
  - 学校 / 实验室：UC Berkeley
  - 类型：blog
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.85
  - 建议行动：watch
- [Fantastic ML Discoveries and Where to Find Them](https://bair.berkeley.edu/blog/2026/12/05/fantasticml/)
  - 学校 / 实验室：UC Berkeley
  - 类型：dataset
  - 为什么值得关注：institution_signal 0.96，authority_score 0.96
  - 与我的研究方向关系：具身智能 / VLA / 世界模型，personal 0.82
  - 建议行动：watch
- [Giving robots a better feel for object manipulation](https://www.csail.mit.edu/news/giving-robots-better-feel-object-manipulation-0)
  - 学校 / 实验室：MIT
  - 类型：blog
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

### 1. [Tree of Thoughts](https://arxiv.org/abs/2305.10601)（2023）
- 作者：Shunyu Yao、Dian Yu、Jeffrey Zhao、Izhak Shafran、Thomas L. Griffiths、Yuan Cao、Karthik Narasimhan
- topic_tags：agents、planning
- 关联方向：Agent / Reasoning / Inference-time Scaling / Planning
- 为什么经典：Tree of Thoughts 把单一路径 CoT 扩展为可搜索、可回溯的思维树，适合连接今天关于自适应并行推理、搜索式规划和 agent reasoning 的工作。
- 今日新论文继承了什么问题：VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models 继承了经典 agent 论文中的问题：如何把推理、行动、工具调用和环境反馈组织成可检查的轨迹。
- 它挑战了什么经典假设：它挑战固定单轨迹、人工指定控制流或只看任务成功率的假设，转向并行、自适应和轨迹级评估。
- 它推进到什么新场景：新场景扩展到长程规划、agentic RL、支付/网页/GUI workflow 与并行推理执行。
- 相关今日条目：
  - [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611v1)（Embodied Intelligence / VLA / World Models；连接词：planning、reasoning）

### 2. [Transformer-XL](https://arxiv.org/abs/1901.02860)（2019）
- 作者：Zihang Dai、Zhilin Yang、Yiming Yang、Jaime Carbonell、Quoc V. Le、Ruslan Salakhutdinov
- topic_tags：context_compression、long_context、model_architecture
- 关联方向：Context Compression / Long Context / Memory、Model Architecture
- 为什么经典：它系统化处理长距离依赖和跨片段记忆，适合回看今天关于长上下文、状态压缩和记忆复用的新工作。
- 今日新论文继承了什么问题：XnYGZip: GPU-Native Spatial Coding for Error-Bounded Point Cloud Compression 延续了经典工作里的核心问题：有限上下文、外部记忆与状态复用如何支撑更长程的推理。
- 它挑战了什么经典假设：它挑战的是静态检索、固定窗口或只读记忆的假设，转向会随新证据更新的工作记忆和缓存管理。
- 它推进到什么新场景：新场景从语言建模推进到 agent memory、动态 workflow 和长上下文服务系统。
- 预备知识：熟悉 Transformer 自注意力和语言模型训练。
- 相关今日条目：
  - [XnYGZip: GPU-Native Spatial Coding for Error-Bounded Point Cloud Compression](https://arxiv.org/abs/2612.12789v1)（GPU-Centric I/O / Networking / Storage；连接词：memory）

## 12. 反馈感知推荐

- No explicit feedback signal yet; using cold-start research profile.

## 13. 来源健康状态

- OpenReview：错误（0 条） - 返回内容为空或不是合法 JSON: line 1 column 1 (char 0)
- GitHub AI Research Projects：time budget exhausted（23 条） - 时间预算已耗尽 after 23 items
- The Batch by DeepLearning.AI：错误（0 条） - 403 Client Error: Forbidden for url: https://www.deeplearning.ai/the-batch
- Latent Space：0 items（0 条） - fetch completed with 0 items

## 14. 采集说明

- 生成时间：2026-12-09T07:03:05.037134+00:00
- 来源数量：31
- 原始条目数：672
- 去重后条目数：551
- API 请求总数：5
- 各供应商 API 请求数：deepseek:4, kimi:1
- 缓存命中：0
- 缓存未命中：4
- Benchmark 附录：reports/appendix/2026-12-09-benchmarks.md

- 报告路径：reports/daily/2026/12/2026-12-09.md
- 上一份报告链接：reports/daily/2026/12/2026-12-08.md
