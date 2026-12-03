# Video Frame Selection Survey

[![Findings of EACL 2027](https://img.shields.io/badge/Findings-EACL%202027-red.svg)](#survey)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A curated list of papers, code, datasets, and resources on **video frame selection** for vision-language models.

Video frame selection is the task of identifying the most informative or task-relevant subset of frames from a video, enabling efficient processing by vision-language models, video QA systems, and video-language pipelines.

> Companion to our survey *A Survey on Video Frame Selection for Vision-Language Models*, Findings of EACL 2027.

**82 frame-selection methods surveyed** across **31 benchmarks**, organized along two disjoint axes (query-agnostic vs. query-aware; training-free vs. learning):

```
Query-Agnostic                                Query-Aware
  ├── Classical                                  ├── Training-Free
  │     (Uniform, Katna)                         │     ├── Encoder-Based Scoring
  │                                              │     │     ├── Relevance only (Top-k, QAV)
  ├── Feature-Based                              │     │     ├── Stochastic diversity (Q-Frame, BOLT, AdaQ)
  │     (MaxInfo, KeyScore, InfoShot, MEDR,      │     │     ├── Optimization-based diversity
  │      AdaFrame, EARS, ChronoForge,            │     │     │     (MDP³, LDDR, Nar-KFC, AGFS, GIFT, FORGE, CSES, MEC, MarKey,
  │      CodecSelect)                            │     │     │      FramePack-U, LoHi, HAS, TESS, Lembas, CITE)
  └── Learned                                    │     │     ├── Segmentation-based
        (PEEK, SVMemAgent, LFS)                  │     │     │     (EFS, WFS-SB, F2C, QCA, VisualRouter, GCR, RIDGE, APS)
                                                 │     │     ├── Adaptive exploration
                                                 │     │     │     (AKS, AdaRD-key, FOCUS, FORTE)
                                                 │     │     ├── Internal-attention scoring
                                                 │     │     │     (DAFS)
                                                 │     │     └── Automatic discovery & routing
                                                 │     │           (AutoSkill)
                                                 │     └── Generative reasoning
                                                 │           ├── Query routing & decomposition
                                                 │           │     (DIG, HiMu, Q-Gate, TCS, VSLS,
                                                 │           │      ToolMerge, ReMem, CueKFS, RACER,
                                                 │           │      HypoKFS, AdaAlloc)
                                                 │           ├── Cascaded pipelines
                                                 │           │     (LVNet, ProVCA, A.I.R., ProbFaS, TBW)
                                                 │           └── Temporal grounding & consensus
                                                 │                 (Moment Sampling, CoS, SeViCES, OTFS)
                                                 └── Learning
                                                       ├── Supervised
                                                       │     (M-LLM Selector, QA-KFS, QCEKS,
                                                       │      FrameScout, GenS, VideoITG, FrameOracle,
                                                       │      ReQuest, VEI, LoopSeek)
                                                       └── Reinforcement learning
                                                             (Frame-Voyager, K-frames, ReFoCUS,
                                                              HORNet,
                                                              Bayesian GRPO, ViaRL, MSJoE)

Appendix: Agentic Reasoning Systems (VideoAgent, VideoZoomer, LOVE-R1, FrameMind, ReAgent-V,
          VideoRouter, VidHarness, LazySloth, VTree, VideoNexus)
Orthogonal: Visual Compression Methods (token pruning, frame redundancy, temporal pruning)
```

---

## Contents

- [Survey](#survey)
- [Papers](#papers)
  - [Query-Agnostic: Classical](#query-agnostic-classical)
  - [Query-Agnostic: Feature-Based](#query-agnostic-feature-based)
  - [Query-Agnostic: Learned](#query-agnostic-learned)
  - [Query-Aware, Training-Free: Encoder](#query-aware-training-free-encoder)
  - [Query-Aware, Training-Free: Generative](#query-aware-training-free-generative)
  - [Query-Aware: Learning](#query-aware-learning)
  - [Pre-VLM Learned Samplers (Historical)](#pre-vlm-learned-samplers-historical-context)
  - [Agentic Reasoning Systems (Appendix)](#agentic-reasoning-systems-appendix)
  - [Visual Compression Methods (Orthogonal)](#visual-compression-methods-orthogonal)
  - [Auxiliary Frame Selection](#auxiliary-frame-selection)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [Related Surveys & Empirical Studies](#related-surveys--empirical-studies)
- [Contributing](#contributing)

---

## Survey

- **A Survey on Video Frame Selection for Vision-Language Models**, *Findings of EACL 2027*

```bibtex
@inproceedings{jain2027survey,
  title     = {A Survey on Video Frame Selection for Vision-Language Models},
  author    = {Jain, Arihant and Dong, Chaosheng},
  booktitle = {Findings of the Association for Computational Linguistics: EACL 2027},
  year      = {2027}
}
```

---

## Papers

### Query-Agnostic: Classical

Pre-deep-learning baselines based on fixed intervals or low-level visual cues.

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| – | Uniform sampling (every ⌊T/K⌋-th frame), the default in widely used VLMs | – | – |
| 2019 | [Katna: Tool for Automating Video Keyframe Extraction, Video Compression, Image Autocrop and Smart Image Resize Tasks](https://github.com/keplerlab/katna) | KeplerLab | [Code](https://github.com/keplerlab/katna) |

### Query-Agnostic: Feature-Based

Score frames using deep visual features (CLIP, CNN embeddings) and select a maximally diverse or informative subset, without conditioning on the query.

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [MaxInfo: A Training-Free Key-Frame Selection Method Using Maximum Volume](https://arxiv.org/abs/2502.03183) | arXiv | [Code](https://github.com/FusionBrainLab/MaxInfo) |
| 2025 | [KeyScore: From Captions to Keyframes for Multimodal Frame Scoring](https://arxiv.org/abs/2510.06509) | arXiv | – |
| 2025 | [ChronoForge-RL: Chronological Forging through RL for Enhanced Video Understanding](https://arxiv.org/abs/2509.15800) | arXiv | – |
| 2026 | [InfoShot: Shot-Aware Frame Sampling for Video Understanding](https://arxiv.org/abs/2603.17374) | arXiv | [Code](https://github.com/mengyu02/InfoShot) |
| 2026 | [MEDR: Query-Independent Frame Selection via Multi-Signal Event Modeling and Dynamic Rescoring](https://arxiv.org/abs/2608.15058) | arXiv | – |
| 2026 | [AdaFrame: Hierarchical Multimodal Deduplication with Adaptive Information Budgeting for Cost-Efficient Video Advertisement Analysis](https://arxiv.org/abs/2610.19127) | arXiv | – |
| 2026 | [EARS: Evidence-Aware Retrieval via Sound and Motion for Budgeted Video Reasoning](https://arxiv.org/abs/2610.35536) | arXiv | [Code](https://github.com/mikeslin-ir/EARS) |
| 2026 | [CodecSelect: Codec-guided Selection Cheaply Removes Redundant Frames for Video LMMs](https://arxiv.org/abs/2611.36681) | arXiv | [Project](https://lucazanella.github.io/codecselect/) |

---

### Query-Agnostic: Learned

Train a selector on offline supervision, but keep it query-free at inference (no query or text encoder needed at test time).

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2026 | [PEEK: Picking Essential Frames via Efficient Knowledge Distillation](https://arxiv.org/abs/2605.31029) | arXiv | [Code](https://github.com/momentslab/peek) |
| 2026 | [SVMemAgent: A Streaming Video Memory Agent for Query-Agnostic Online Frame Selection](https://arxiv.org/abs/2609.18540) | arXiv | – |
| 2026 | [LFS: Learnable Frame Selector for Event-Aware and Temporally Diverse Video Captioning](https://arxiv.org/abs/2601.14594) | arXiv | – |

---

### Query-Aware, Training-Free: Encoder

Score each candidate frame with a frozen vision-language encoder (CLIP, SigLIP, BLIP, DINO), then select K frames by balancing **relevance** (query-frame similarity) and **diversity** (coverage of selected frames).

#### Relevance only

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2024 | [Top-k (KeyVideoLLM): Towards Large-scale Video Keyframe Selection](https://arxiv.org/abs/2407.03104) | arXiv | [Code](https://github.com/haolpku/KeyVideoLLM) |
| 2026 | [Query-Aligned Video Frame Selection for Long Video Understanding](https://arxiv.org/abs/2609.31668) | arXiv | – |

#### Stochastic diversity

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [Q-Frame: Query-aware Frame Selection and Multi-Resolution Adaptation for Video-LLMs](https://arxiv.org/abs/2506.22139) | ICCV | [Code](https://github.com/xiaomi-research/q-frame) |
| 2025 | [BOLT: Boost Large VLMs Without Training for Long-form Video Understanding](https://arxiv.org/abs/2503.21483) | CVPR | [Code](https://github.com/sming256/BOLT) |
| 2026 | [AdaQ: Towards Fast and Effective Long Video Understanding via Adaptive Quasi-Gaussian Sampling](https://arxiv.org/abs/2606.24187) | arXiv (NeurIPS submission) | [Code](https://github.com/Zkayovo-xmu/AdaQ) |

#### Optimization-based diversity

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [MDP³: A Training-free Approach for List-wise Frame Selection in Video-LLMs](https://arxiv.org/abs/2501.02885) | arXiv | [Code](https://github.com/sunh-23/MDP3) |
| 2026 | [LDDR: Linear-DPP-Based Dynamic-Resolution Frame Sampling for Video MLLMs](https://arxiv.org/abs/2605.11477) | arXiv | [Code](https://github.com/JingfengSteven/LDDR) |
| 2026 | [Nar-KFC: Threading Keyframe with Narratives for Long Video Understanding](https://arxiv.org/abs/2505.24158) | ICLR | [Code](https://github.com/bofang98/Nar-KFC) |
| 2026 | [AGFS: Adaptive Greedy Frame Selection for Long Video Understanding](https://arxiv.org/abs/2603.20180) | arXiv | – |
| 2026 | [GIFT: Global Irreplaceability Frame Targeting for Efficient Video Understanding](https://arxiv.org/abs/2603.25072) | CVPR | – |
| 2026 | [FORGE: Frame Orthogonality in Relevance Geometry for Long-Form Video Understanding](https://arxiv.org/abs/2607.25266) | arXiv | – |
| 2026 | [CSES: Coverage-Driven Adaptive Keyframe Selection for Video Understanding](https://arxiv.org/abs/2608.00714) | arXiv | – |
| 2026 | [One Ranking, Any Budget: Matryoshka Evidence-to-Context Frame Selection for Long-Video Understanding (MEC)](https://arxiv.org/abs/2608.05707) | arXiv | – |
| 2026 | [MarKey: Marginal Utility Guided Greedy Keyframe Selection for Long Video Understanding](https://arxiv.org/abs/2609.15408) | arXiv | – |
| 2026 | [Elephant in the Fridge: Constant-Memory Frame Packing for Long Video Understanding (FramePack-U)](https://arxiv.org/abs/2610.16118) | NeurIPS | [Code](https://github.com/ZelD0n/framepack-U) |
| 2026 | [LoHi: Rethinking Long-Video Efficiency: A Joint Allocation Perspective on Frames, Pixels, and Front-End Latency](https://arxiv.org/abs/2610.04318) | NeurIPS | [Project](https://sixundong.com/projects/lohi) |
| 2026 | [HAS: Hierarchical Adaptive Frame Sampling for Video Understanding](https://arxiv.org/abs/2611.34544) | arXiv | – |
| 2026 | [TESS: Query-Guided Temporal Event-Structured Frame Selection for Long-Video Understanding](https://arxiv.org/abs/2611.32410) | arXiv | [Code](https://anonymous.4open.science/r/TESS_code) |
| 2026 | [Efficient Video Retrieval Augmented Generation via Token Allocation (Lembas)](https://arxiv.org/abs/2611.32938) | arXiv | – |
| 2026 | [CITE: Complementary and Irreplaceable Temporal Evidence for Keyframe Selection](https://arxiv.org/abs/2611.40440) | arXiv | [Code](https://github.com/HamadYA/CITE) |

#### Segmentation-based selection

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [F2C: From Frames to Clips: Training-free Adaptive Key Clip Selection](https://arxiv.org/abs/2510.02262) | arXiv | – |
| 2026 | [EFS: Event-Anchored Frame Selection for Effective Long-Video Understanding](https://arxiv.org/abs/2603.00983) | arXiv | – |
| 2026 | [WFS-SB: Wavelet-based Frame Selection by Detecting Semantic Boundary for Long Video Understanding](https://arxiv.org/abs/2603.00512) | CVPR | [Code](https://github.com/MAC-AutoML/WFS-SB) |
| 2026 | [QCA: Query- and Content-Aware Keyframe Selection for Long Video Understanding](https://arxiv.org/abs/2607.00983) | arXiv | [Code](https://github.com/hktk07/QCA) |
| 2026 | [VisualRouter: Query-Grounded Visual Sampling for Long Video Understanding](https://arxiv.org/abs/2607.28463) | arXiv | – |
| 2026 | [Ground, Cover, and Refine: Evidence-Centric Frame Selection for Long-Video QA (GCR)](https://arxiv.org/abs/2608.01660) | arXiv | – |
| 2026 | [RIDGE: Region-Informed Derivative-Guided Evidence Selection for Long Video Understanding](https://arxiv.org/abs/2608.29958) | Findings of EMNLP | [Code](https://github.com/Xssq999/RIDGE) |
| 2026 | [APS: Adaptive Partitioning-Based Frame Selection for Long Video Understanding](https://arxiv.org/abs/2611.24079) | arXiv | – |

#### Adaptive exploration

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [AKS: Adaptive Keyframe Sampling for Long Video Understanding](https://arxiv.org/abs/2502.21271) | CVPR | [Code](https://github.com/ncTimTang/AKS) |
| 2025 | [AdaRD-key: Adaptive Relevance-Diversity Keyframe Selection for Long Video Understanding](https://arxiv.org/abs/2510.02778) | arXiv | – |
| 2026 | [FOCUS: Frame-Optimistic Confidence Upper-bound Selection for Long Video Understanding](https://arxiv.org/abs/2510.27280) | ICLR | [Code](https://github.com/NUS-HPC-AI-Lab/FOCUS) |
| 2026 | [FORTE: Adaptive Scoring and Exact Keyframe Selection for Long-Video Question Answering](https://arxiv.org/abs/2610.00573) | arXiv | – |

#### Internal-attention scoring

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2026 | [DAFS: Efficient Frame Selection for Long Videos at Test Time with Attention-Based MLLM Selectors](https://arxiv.org/abs/2607.15689) | arXiv | – |

#### Automatic discovery and routing of selectors

Rather than fixing one selection strategy, an LLM agent discovers a toolbox of executable selectors and a text-only router sends each query to one of them. No parameters are updated, but labelled source data is used for discovery.

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2026 | [One Skill Does Not Fit All: Automatic Discovery and Taxonomy-Guided Routing of Frame-Selection Skills for Long-Video QA (AutoSkill)](https://arxiv.org/abs/2609.12517) | arXiv | [Code](https://github.com/lwpyh/autoskill_pipeline) |

---

### Query-Aware, Training-Free: Generative

Use LLMs / VLMs / detectors to reason about the query at higher computational cost. Three-stage pipeline: query transformation → evidence generation → composition.

#### Query routing and decomposition

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [VSLS (Logic-in-Frames): Dynamic Keyframe Search via Visual Semantic-Logical Verification](https://arxiv.org/abs/2503.13139) | arXiv | [Code](https://github.com/guoweiyu/Logic-in-Frames) |
| 2026 | [DIG: Divide, then Ground: Adapting Frame Selection to Query Types for Long-Form Video Understanding](https://arxiv.org/abs/2512.04000) | CVPR | [Code](https://github.com/Jialuo-Li/DIG) |
| 2026 | [HiMu: Hierarchical Multimodal Frame Selection for Long Video Question Answering](https://arxiv.org/abs/2603.18558) | arXiv | – |
| 2026 | [Q-Gate: Query-Modulated Multimodal Keyframe Selection for Long Video Understanding](https://arxiv.org/abs/2604.17422) | arXiv | – |
| 2026 | [TCS (Think-Clip-Sample): Slow-Fast Frame Selection for Video Understanding](https://arxiv.org/abs/2601.11359) | arXiv | – |
| 2026 | [ToolMerge: Decomposing Queries into Tool Calls for Long-Video Keyframe Retrieval](https://arxiv.org/abs/2605.23826) | arXiv | [Code](https://github.com/michalsr/ToolMerge) |
| 2026 | [Reasoning with Memory: A Temporal Granularity-Adaptive Framework for Training-Free Long Video Understanding](https://arxiv.org/abs/2607.24794) | ECCV | – |
| 2026 | [CueKFS: Agentic Cue-Driven Keyframe Selection for Long Video Understanding](https://arxiv.org/abs/2609.31873) | arXiv | – |
| 2026 | [RACER: Reflective Agent Coupling Query Interpretation and Tool-Based Retrieval for Frame Selection in Long Video Understanding](https://arxiv.org/abs/2610.08954) | arXiv | – |
| 2026 | [HypoKFS: Reason First, Retrieve What Matters: Hypothesis-Guided Keyframe Selection for Long Video Understanding](https://arxiv.org/abs/2611.10609) | arXiv | – |
| 2026 | [AdaAlloc: Adaptive Visual Token Allocation for Long-Video Question Answering](https://arxiv.org/abs/2611.09092) | NeurIPS | [Project](https://vision.cs.utexas.edu/projects/adaalloc) |

#### Cascaded pipelines

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2026 | [LVNet: Too Many Frames, Not All Useful: Efficient Strategies for Long-Form Video QA](https://arxiv.org/abs/2406.09396) | EACL | [Code](https://github.com/jongwoopark7978/LVNet) |
| 2026 | [ProVCA: Progressive Video Condensation with MLLM Agent for Long-form Video Understanding](https://arxiv.org/abs/2604.02891) | arXiv | – |
| 2026 | [A.I.R.: Adaptive, Iterative, and Reasoning-based Frame Selection for Video Question Answering](https://arxiv.org/abs/2510.04428) | ICLR | [Project](https://ucf-air.github.io/) |
| 2026 | [ProbFaS: Probabilistic Video Frame Selection for MLLMs via Multi-Fidelity Calibration](https://arxiv.org/abs/2611.34903) | arXiv | – |
| 2026 | [Think Before Watching: Planning to Select Frames for Video Understanding (TBW)](https://arxiv.org/abs/2611.39331) | arXiv | – |

#### Temporal grounding and consensus

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [Moment Sampling in Video LLMs for Long-Form Video QA](https://arxiv.org/abs/2507.00033) | CVPR Workshop | – |
| 2025 | [CoS: Chain-of-Shot Prompting for Long Video Understanding](https://arxiv.org/abs/2502.06428) | arXiv | [Code](https://lwpyh.github.io/CoS) |
| 2025 | [SeViCES: Unifying Semantic-Visual Evidence Consensus for Long Video Understanding](https://arxiv.org/abs/2510.20622) | arXiv | – |
| 2026 | [OTFS: A Principled Optimal Transport Framework for Frame Selection in Long Video Understanding](https://arxiv.org/abs/2610.27692) | NeurIPS | [Code](https://github.com/barry664/OTFS) |

---

### Query-Aware: Learning

Train a parameterized selector on a supervision signal (pseudo-labels, downstream rewards, or ground-truth keyframes).

#### Supervised

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [M-LLM Selector: M-LLM Based Video Frame Selection for Efficient Video Understanding](https://arxiv.org/abs/2502.19680) | CVPR | – |
| 2025 | [GenS: Generative Frame Sampler for Long Video Understanding](https://arxiv.org/abs/2503.09146) | arXiv | [Code](https://github.com/yaolinli/GenS) |
| 2025 | [FrameOracle: Learning What to See and How Much to See in Videos](https://arxiv.org/abs/2510.03584) | arXiv | – |
| 2026 | [QA-KFS: Learning Question-Aware Keyframe Selection with Synthetic Supervision for Video Question Answering](https://arxiv.org/abs/2603.14953) | arXiv | – |
| 2026 | [QCEKS: Query-Conditioned Evidential Keyframe Sampling for MLLM-Based Long-Form Video Understanding](https://arxiv.org/abs/2604.01002) | arXiv | – |
| 2026 | [FrameScout: Scouting Query-Relevant Frames for Long Video Understanding](https://arxiv.org/abs/2610.23975) | NeurIPS | [Code](https://github.com/Hubert-1102/FrameScout) |
| 2026 | [VEI: Video Evidence Indexing: Learning Where to Look from Video Previews for Token-Budgeted Long-Video Question Answering](https://arxiv.org/abs/2610.00757) | arXiv | – |
| 2026 | [VideoITG: Multimodal Video Understanding with Instructed Temporal Grounding](https://arxiv.org/abs/2507.13353) | CVPR | [Code](https://github.com/NVlabs/VideoITG) |
| 2026 | [ReQuest: Rethinking-based Question-Aware Frame Selection for Long-Form Video QA](https://arxiv.org/abs/2607.01737) | ECCV | [Project](https://geppa.github.io/ReQuest) |
| 2026 | [LoopSeek: Decoupling System One Search from System Two Answering for Long Video Understanding](https://arxiv.org/abs/2611.28635) | arXiv | – |

#### Reinforcement learning

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2025 | [Frame-Voyager: Learning to Query Frames for Video Large Language Models](https://arxiv.org/abs/2410.03226) | ICLR | – |
| 2025 | [K-frames: Scene-Driven Any-k Keyframe Selection for Long Video Understanding](https://arxiv.org/abs/2510.13891) | arXiv | – |
| 2025 | [ReFoCUS: Reinforcement-guided Frame Optimization for Contextual Understanding](https://arxiv.org/abs/2506.01274) | arXiv | – |
| 2025 | [ViaRL: Adaptive Temporal Grounding via Visual Iterated Amplification Reinforcement Learning](https://arxiv.org/abs/2505.15447) | arXiv | [Code](https://github.com/xuzq23/ViaRL) |
| 2026 | [HORNet: Task-Guided Frame Selection for Video Question Answering with Vision-Language Models](https://arxiv.org/abs/2603.18850) | arXiv | [Code](https://github.com/ostadabbas/HORNet) |
| 2026 | [From Label Priors to Task Evidence: Long-Video Frame Selection via Bayesian GRPO](https://arxiv.org/abs/2610.25418) | arXiv | [Code](https://github.com/Miraclecsc/Frame_Selection_GRPO) |
| 2026 | [MSJoE: Jointly Evolving MLLM and Sampler for Efficient Long-Form Video Understanding](https://arxiv.org/abs/2602.22932) | CVPR | – |

---

### Pre-VLM learned samplers (historical context)

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2019 | [AdaFrame: Adaptive Frame Selection for Fast Video Recognition](https://arxiv.org/abs/1811.12432) | CVPR | – |
| 2019 | [SCSampler: Sampling Salient Clips from Video for Efficient Action Recognition](https://arxiv.org/abs/1904.04289) | ICCV | – |
| 2022 | [OCSampler: Compressing Videos to One Clip with Single-step Sampling](https://arxiv.org/abs/2201.04388) | CVPR | – |
| 2024 | [EVEREST: Efficient Masked Video Autoencoder by Removing Redundant Spatiotemporal Tokens](https://arxiv.org/abs/2211.10636) | ICML | [Code](https://github.com/sunilhoho/EVEREST) |

---

### Agentic Reasoning Systems (Appendix)

These systems integrate frame selection directly into the VLM's reasoning loop and output answers rather than frame sets. Covered in an appendix of the survey since they are out of the main scope (which focuses on plug-and-play frame selectors).

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2024 | [VideoAgent: Long-form Video Understanding with Large Language Model as Agent](https://arxiv.org/abs/2403.10517) | ECCV | – |
| 2025 | [VideoZoomer: Reinforcement-Learned Temporal Focusing for Long Video Reasoning](https://arxiv.org/abs/2512.22315) | arXiv | [Code](https://github.com/zsgvivo/VideoZoomer) |
| 2025 | [LOVE-R1: Advancing Long Video Understanding with Adaptive Zoom-in via Multi-Step Reasoning](https://arxiv.org/abs/2509.24786) | arXiv | [Code](https://github.com/HumanMLLM/LOVE-R1) |
| 2025 | [FrameMind: Frame-Interleaved Video Reasoning via Reinforcement Learning](https://arxiv.org/abs/2509.24008) | arXiv | [Code](https://framemind.github.io/) |
| 2025 | [ReAgent-V: A Reward-Driven Multi-Agent Framework for Video Understanding](https://arxiv.org/abs/2506.01300) | arXiv | – |
| 2026 | [Beyond Frame Selection: Rethinking Long-Video Understanding with MLLMs (VideoRouter)](https://arxiv.org/abs/2608.05592) | arXiv | – |
| 2026 | [VidHarness: Evolving Agent Harnesses for Cost-Efficient Long Video Understanding](https://arxiv.org/abs/2609.38413) | arXiv | – |
| 2026 | [LazySloth: Bounded LLM-based Lazy Tree Search for Fast Long Video Comprehension](https://arxiv.org/abs/2609.37426) | arXiv | – |
| 2026 | [VTree: Question-Driven Growth of Hierarchical Memory for Agentic Long-Video Understanding](https://arxiv.org/abs/2611.28093) | arXiv | – |
| 2026 | [VideoNexus: Video Perception Beyond the Reasoning Context](https://arxiv.org/abs/2611.21392) | arXiv | – |

---

### Visual Compression Methods (Orthogonal)

Reduce visual cost in ways orthogonal to frame-level selection: token pruning within frames, redundancy removal across selected frames, or temporal-segment pruning. Combine with any frame selector for compounding efficiency gains.

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2024 | [LLaMA-VID: An Image is Worth 2 Tokens in Large Language Models](https://arxiv.org/abs/2311.17043) | ECCV | [Code](https://github.com/dvlab-research/LLaMA-VID) |
| 2024 | [MovieChat: From Dense Token to Sparse Memory for Long Video Understanding](https://arxiv.org/abs/2307.16449) | CVPR | [Code](https://github.com/rese1f/MovieChat) |
| 2025 | [FlexSelect: Flexible Token Selection for Efficient Long Video Understanding](https://arxiv.org/abs/2506.00993) | arXiv | [Code](https://flexselect.github.io/) |
| 2025 | [VISA: Group-wise Visual Token Selection and Aggregation via Graph Summarization](https://arxiv.org/abs/2508.17857) | ACM MM | [Code](https://github.com/mobiushy/VISA) |
| 2025 | [Less is More: Token-Efficient Video-QA via Adaptive Frame-Pruning and Semantic Graph Integration](https://arxiv.org/abs/2508.03337) | arXiv | – |
| 2025 | [LGTTP: Language-Guided Temporal Token Pruning for Efficient VideoLLM Processing](https://arxiv.org/abs/2508.17686) | arXiv | [Code](https://github.com/yogesh-iitj/LGTTP) |
| 2026 | [KTV: Keyframes and Key Tokens Selection for Efficient Training-Free Video LLMs](https://arxiv.org/abs/2602.03615) | arXiv | – |
| 2026 | [Beyond Frame Selection: Generative Latent Evidence Aggregation for Long-Video Understanding (GENEVA)](https://arxiv.org/abs/2607.28516) | arXiv | – |
| 2026 | [Tokenize Moments, Not Frames: Tokenizer-Aware Budget Allocation for Training-Free Video LLM Acceleration (ESSENCE)](https://arxiv.org/abs/2611.26933) | arXiv | [Code](https://github.com/zhkandsrz/ESSENCE) |
| 2026 | [NullTok: Empirical-Null Token Selection for Training-Free Long Video Understanding](https://arxiv.org/abs/2611.23881) | arXiv | – |

---

### Auxiliary Frame Selection

Works that incorporate frame selection as a secondary component within larger systems whose primary contribution lies elsewhere (dataset construction, architecture design, or training methodology).

| Year | Paper | Venue | Code |
|------|-------|-------|------|
| 2024 | [TS-LLaVA: Constructing Visual Tokens through Thumbnail-and-Sampling](https://arxiv.org/abs/2411.11066) | arXiv | [Code](https://github.com/tingyu215/TS-LLaVA) |
| 2025 | [VideoEspresso: A Large-Scale Chain-of-Thought Dataset for Fine-Grained Video Reasoning via Core Frame Selection](https://arxiv.org/abs/2411.14794) | CVPR | [Code](https://github.com/hshjerry/VideoEspresso) |
| 2025 | [Apollo: An Exploration of Video Understanding in Large Multimodal Models](https://arxiv.org/abs/2412.10360) | CVPR | [Project](https://apollo-lmms.github.io/) |
| 2025 | [B-VLLM: A Vision Large Language Model with Balanced Spatio-Temporal Tokens](https://arxiv.org/abs/2412.09919) | ICCV | [Code](https://github.com/zhuqiangLu/B-VLLM) |
| 2025 | [D-CoDe: Scaling Image-Pretrained VLMs to Video via Dynamic Compression](https://arxiv.org/abs/2510.08818) | EMNLP | – |
| 2025 | [ProCLIP: Prompt-aware of Frame Sampling for Efficient Text-Video Retrieval](https://arxiv.org/abs/2507.15491) | arXiv | – |
| 2025 | [EgoVLM: Policy Optimization for Egocentric Video Understanding](https://arxiv.org/abs/2506.03097) | arXiv | – |
| 2026 | [XComp: One Token per Highly Selective Frame: Extreme Compression for Long Video Understanding](https://arxiv.org/abs/2604.14149) | arXiv | – |
| 2026 | [CRAFT: Critic-Refined Adaptive Key-Frame Targeting for Multimodal Video Question Answering](https://arxiv.org/abs/2605.19075) | arXiv | [Code](https://github.com/bhosalems/CRAFT) |
| 2026 | [MemTree3D: Memory Tree Guided Key Frame Querying for Efficient 3D Question Answering](https://arxiv.org/abs/2608.18009) | ECCV | [Code](https://github.com/hsiangwei0903/MemTree3D) |
| 2026 | [MetaSampling: Making Frame Samplers Efficient for Long-Video Question Answering](https://arxiv.org/abs/2609.33998) | arXiv | – |
| 2026 | [Efficient Frame Selection for E-Commerce Video Analysis](https://doi.org/10.1145/3799682.3840161) | CIKM | – |
| 2026 | [RAPID: Codec-Aware Video Decoding for Efficient Long-Video Understanding](https://arxiv.org/abs/2611.30557) | arXiv | – |
| 2026 | [VTG-RAG: Long-Video Reasoning via Query-Adaptive Coarse-to-Fine Sampling and Temporal Graph Retrieval](https://arxiv.org/abs/2611.18746) | arXiv | – |
| 2026 | [CoverMem: Coverage-Constrained Visual Memory for Budgeted Embodied Question Answering](https://arxiv.org/abs/2611.32119) | arXiv | – |
| 2026 | [MoS: Mixture-of-Modality Streaming for Low-Latency Online Video LLM Analytics over Dynamic Networks](https://arxiv.org/abs/2611.33898) | arXiv | – |

---

## Datasets and Benchmarks

The survey catalogues 31 benchmarks across five families. The triple **{MLVU, LongVideoBench, Video-MME (w/o subs)}** is the de-facto evaluation standard in 2025–2026.

### Short-video QA (control / stress-test, ≲ 3 min)

| # | Benchmark | Domain | Duration | #Videos | #QA | Language | Subtitles | Metric | Link |
|---|-----------|--------|----------|---------|-----|----------|-----------|--------|------|
| 1 | NExT-QA | Open | 44 s | 5,440 | 52,044 | EN | ✗ | MCQ Acc | [Link](https://github.com/doc-doc/NExT-QA) |
| 2 | IntentQA | Open | 44 s | 4,303 | 16,297 | EN | ✗ | MCQ Acc | [Link](https://github.com/JoseponLee/IntentQA) |
| 3 | MVBench | Mixed | <1 min | 4,000 | 4,000 | EN | ✗ | MCQ Acc | [Link](https://huggingface.co/datasets/OpenGVLab/MVBench) |
| 4 | ActivityNet-QA | Activity | 180 s | 5,800 | 58,000 | EN | ✗ | GPT-Acc | [Link](https://huggingface.co/datasets/lmms-lab/ActivityNetQA) |
| 5 | MSVD-QA | Open | 10 s | 2,000 | 50,000 | EN | ✗ | GPT-Acc | [Link](https://huggingface.co/datasets/morpheushoc/msvd-qa) |
| 6 | TGIF-QA | Open | <5 s | 72,000 | 165,000 | EN | ✗ | GPT-Acc | [Link](https://github.com/YunseokJANG/tgif-qa) |
| 7 | MSRVTT-QA | Open | 15 s | 10,000 | 243,000 | EN | ✗ | GPT-Acc | [Link](https://huggingface.co/datasets/friedrichor/MSR-VTT) |
| 8 | CinePile | Cinema | 160 s | 148 | 4,941 | EN | ✓ | MCQ Acc | [Link](https://huggingface.co/datasets/tomg-group-umd/cinepile) |

### Long-video QA (main target for frame selection)

| # | Benchmark | Domain | Duration | #Videos | #QA | Language | Subtitles | Metric | Link |
|---|-----------|--------|----------|---------|-----|----------|-----------|--------|------|
| 9 | MLVU | Open | 15 min | 1,730 | 3,102 | EN | ✗ | MCQ Acc | [Link](https://huggingface.co/datasets/MLVU/MVLU) |
| 10 | LongVideoBench | Open | 8 min | 3,763 | 6,678 | EN | ✓ | MCQ Acc | [Link](https://huggingface.co/datasets/longvideobench/LongVideoBench) |
| 11 | Video-MME | Open | 17 min | 900 | 2,700 | EN | ✓ | MCQ Acc | [Link](https://huggingface.co/datasets/lmms-lab/Video-MME) |
| 12 | Video-MME-v2 | Open | 10.4 min | 800 | 3,200 | EN | ✓ | Non-Lin (groups of 4) | [Link](https://huggingface.co/datasets/MME-Benchmarks/Video-MME-v2) |
| 13 | HourVideo | Ego | 45.7 min | 500 | 12,976 | EN | ✗ | MCQ Acc | [Link](https://huggingface.co/datasets/HourVideo/HourVideo) |
| 14 | LVBench | Open | 68 min | 103 | 1,549 | EN | ✗ | MCQ Acc | [Link](https://huggingface.co/datasets/zai-org/LVBench) |
| 15 | EgoSchema | Ego | 3 min | 5,063 | 5,063 | EN | ✗ | MCQ Acc | [Link](https://huggingface.co/datasets/lmms-lab/egoschema) |
| 16 | MovieChat-1K | Cinema | 9.4 min | 1,000 | 13,000 | EN | ✗ | GPT-Acc | [Link](https://huggingface.co/datasets/Enxin/MovieChat-1K-test) |
| 17 | VideoOdyssey | Open | 109 min | 100 | 2,680 | EN | ✓ | MCQ Acc | [Link](https://videoodyssey-project.github.io/) |
| 18 | DramaVQA | Drama | 38.9 h per series | 12 series | 20,000 | EN | ✓ | MCQ Acc | [Link](https://github.com/xinyuehuo/DramaVQA) |

### Explicit keyframe evaluation (intrinsic metrics)

| # | Benchmark | Domain | Duration | #Videos | #QA | Language | Subtitles | Metric | Link |
|---|-----------|--------|----------|---------|-----|----------|-----------|--------|------|
| 19 | LV-Haystack | Ego+Open | 26 min | 988 | 15,092 | EN | ✗ | P/R/F1 | [Link](https://huggingface.co/datasets/LVHaystack/LongVideoHaystack) |
| 20 | KFS-Bench | Mixed | ≤60 min | – | 2,179 | EN | ✗ | KFR/SHR | [Link](https://github.com/NEC-VID/KFS-Bench) |
| 21 | M2M (Molmo-2 Moments) | Open | 19 min | – | 11,673 | EN | ✗ | HIT@k | [Link](https://huggingface.co/datasets/michalsr/molmo2-moments) |
| 22 | ExtremeWhenBench | Open | 75.7 min | 194 | 2,273 | EN | ✗ | mIoU (machine-generated intervals) | [Link](https://github.com/naver-ai/ExtremeWhenBench) |
| 23 | ST-Evidence (E-VQA) | Mixed | 5–200 s | 2,896 | 4,004 | EN | ✗ | Acc, mIoU, J&F | [Link](https://github.com/SalesforceAIResearch/EVQA) |

### Multilingual & cross-cultural

| # | Benchmark | Domain | Duration | #Videos | #QA | Languages / Locales | Subtitles | Metric | Link |
|---|-----------|--------|----------|---------|-----|---------------------|-----------|--------|------|
| 24 | VideoVista-CulturalLingo | Cultural | 4.5 min | 1,389 | 3,134 | EN, ZH | ✗ | MCQ Acc | [Link](https://huggingface.co/datasets/Uni-MoE/VideoVista-CulturalLingo) |
| 25 | ViMUL-Bench | Cultural | varied | 879 | 8,025 | 14 languages | ✗ | MCQ Acc | [Link](https://huggingface.co/datasets/MBZUAI/ViMUL-Bench) |
| 26 | CURVE (first released as MINERVA-Cultural) | Cultural | long | 540 | 2,400 | 18 native locales | ✗ | MCQ Acc | [Link](https://github.com/google-deepmind/neptune) |
| 27 | ChineseVideoBench | Cultural | 1 min | 1,625 | 6,507 | ZH | ✗ | MCQ Acc | [Link](https://arxiv.org/abs/2511.18399) |
| 28 | NARU | Cultural | ~57 min | 155 | 1,481 | Japanese audio | ✗ | MCQ Acc | [Link](https://ma-labo.github.io/naru/) |

### Dense / high-frame-rate (the failure regime of frame reduction)

| # | Benchmark | Domain | Duration | #Videos | #QA | Language | Subtitles | Metric | Link |
|---|-----------|--------|----------|---------|-----|----------|-----------|--------|------|
| 29 | FPS-Bench | High-FPS | 10 s | 554 | 1,000 | EN | ✗ | MCQ Acc | [Link](https://kartiksharma907.github.io/FPSBench/) |
| 30 | FastBench | High-FPS | 45 s | 300 | 306 | EN | ✗ | LLM judge | [Link](https://github.com/Ashone3/FastBench) |
| 31 | Moment-Video | Mixed | 19 s | 1,000 | 1,000 | EN | ✗ | Acc | [Link](https://huggingface.co/datasets/VisionXLab/Moment-Video) |

**Metric legend.** *MCQ Acc* = multiple-choice accuracy. *GPT-Acc* = open-ended answer scored by a GPT/LLM judge. *P/R/F1* = precision, recall, and F1 against ground-truth keyframes. *KFR/SHR* = key-frame and scene-hit rates. *HIT@k* = fraction of queries whose top-k retrieved frames fall in the ground-truth interval.

**Coverage.** No surveyed selector evaluates on the multilingual benchmarks, so frame-selection performance is currently an English-only claim; none evaluates on the dense/high-FPS family either.

---

## Related Surveys & Empirical Studies

### Adjacent surveys (closest, but do not cover modern frame selection)

| Year | Paper | Venue |
|------|-------|-------|
| 2022 | [Video Question Answering: Datasets, Algorithms and Challenges](https://aclanthology.org/2022.emnlp-main.432) | EMNLP |
| 2024 | [Video-Language Understanding: A Survey from Model Architecture, Model Training, and Data Perspectives](https://arxiv.org/abs/2406.05615) | Findings of ACL |
| 2024 | [Foundation Models for Video Understanding: A Survey](https://arxiv.org/abs/2405.03770) | arXiv |
| 2025 | [A Survey of Token Compression for Efficient Multimodal Large Language Models](https://arxiv.org/abs/2507.20198) | arXiv |
| 2026 | [Efficient Inference for Large Vision-Language Models: Bottlenecks, Techniques, and Prospects](https://arxiv.org/abs/2604.05546) | Findings of ACL |

### Pre-VLM video summarization (historical context)

| Year | Paper | Venue |
|------|-------|-------|
| 2014 | [Creating Summaries from User Videos](https://link.springer.com/chapter/10.1007/978-3-319-10584-0_33) | ECCV |
| 2016 | [Video Summarization with Long Short-term Memory](https://arxiv.org/abs/1605.08110) | ECCV |
| 2021 | [DSNet: A Flexible Detect-to-Summarize Network for Video Summarization](https://arxiv.org/abs/2003.10097) | TIP |

### Empirical studies

| Year | Paper | Venue |
|------|-------|-------|
| 2024 | [An Empirical Comparison of Video Frame Sampling Methods for Multi-Modal RAG Retrieval](https://arxiv.org/abs/2408.03340) | arXiv |
| 2025 | [Frame Sampling Strategies Matter: A Benchmark for Small Vision Language Models](https://arxiv.org/abs/2509.14769) | arXiv |
| 2026 | [Evaluation of MLLM-Agnostic Plug-and-Play Keyframe Selection Methods for Long Video Understanding](https://arxiv.org/abs/2609.13250) | arXiv |
| 2026 | [Where Do Reported Long-Video QA Gains Come From? A Controlled Audit of Frame Selection, Evidence Injection, and Expert Routing](https://arxiv.org/abs/2611.07329) | arXiv |
| 2026 | [Meta-Video: Efficient Standardized Evaluation for Video Understanding](https://arxiv.org/abs/2610.18535) | arXiv |
| 2026 | [FrameSelect: A Unified Library for Video Frame Selection and Evaluation](https://openreview.net/forum?id=blSpUkSwiB) | NeurIPS |

---

## Contributing

Contributions are welcome. To add a paper or fix an entry, open an issue or a pull request with the paper link and the taxonomy branch it belongs to. See [CONTRIBUTING](CONTRIBUTING.md) for details.

---

## Support

If you find this resource useful, please consider giving it a ⭐.

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
