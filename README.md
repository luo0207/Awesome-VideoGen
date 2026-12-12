# Awesome-VideoGen

A curated collection of research papers, frameworks, and resources on **Video Generation**.

This collection is updated continuously. Suggestions and pull requests are welcome.

---

## Table of Contents
- [1 Architecture & Representation](#1-architecture--representation)
  - [1.1 Pixel-Space Video Generation](#11-pixel-space-video-generation)
- [2 Efficient Generation & Acceleration](#2-efficient-generation--acceleration)
  - [2.1 Diffusion Distillation](#21-diffusion-distillation)
- [3 World Models & Interactive Agents](#3-world-models--interactive-agents)
  - [3.1 Coding World Models](#31-coding-world-models)
  - [3.2 Game Agents](#32-game-agents)
  - [3.3 Agentic Scene Generation](#33-agentic-scene-generation)
  - [3.4 Memory Mechanisms](#34-memory-mechanisms)
- [4 Long Video Generation](#4-long-video-generation)
  - [4.1 Memory Mechanisms](#41-memory-mechanisms)
  - [4.2 Autoregressive Training](#42-autoregressive-training)

---

## 1 Architecture & Representation

### 1.1 Pixel-Space Video Generation

- **[PixVid] Back to Pixels: Lifting Latent Video Diffusion into Pixel Space** (2026-11-12)  
  [Paper](https://arxiv.org/pdf/2611.17336) | [Project](https://chenshuo20.github.io/PixVid/)  
  **TL;DR:** Lifts latent video diffusion into pixel space for high-resolution, controllable, low-latency generation.

## 2 Efficient Generation & Acceleration

### 2.1 Diffusion Distillation

- **eDMD: Endpoint Distribution Matching for Few-Step Diffusion Distillation** (2026-11-12)  
  [Paper](https://arxiv.org/pdf/2611.17194) | [Code](https://github.com/Westlake-AGI-Lab/eDMD)  
  **TL;DR:** Matches final-output distributions to improve few-step diffusion distillation.

## 3 World Models & Interactive Agents

### 3.1 Coding World Models

- **CoCode-World: Shared 3D Proxy Representation for Multi-Player World Models** (2026-11-11)  
  [Paper](https://arxiv.org/pdf/2611.15602) | [Project](https://iapple233.github.io/CCW/) | [Code](https://github.com/IApple233/CoCode-World)  
  **TL;DR:** Uses programmable 3D proxies to jointly generate consistent two-player views.

- **WorldDraft: If Code Builds the World, Can Video Models Just Render It?** (2026-11-12)  
  [Paper](https://arxiv.org/pdf/2611.16217) | [Project](https://haroldchen19.github.io/WorldDraft-site/) | [Code](https://github.com/KevinHuge/WorldDraft)  
  **TL;DR:** Benchmarks and improves video models as renderers of code-built 4D worlds.

### 3.2 Game Agents

- **Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent** (2026-11-13)  
  [Paper](https://arxiv.org/pdf/2611.18397) | [Project](https://mihoyo-gamer.github.io/) | [Code](https://github.com/RainBowLuoCS/Gamer)  
  **TL;DR:** Combines memory, sparse reasoning, and reinforcement learning for long-horizon real-time gameplay.

### 3.3 Agentic Scene Generation

- **SceneAgent: A Multi-Agent Framework for Portable Game Scene Generation** (2026-11-13)  
  [Paper](https://arxiv.org/pdf/2611.17821) | [Project](https://xingyi-li.github.io/sceneagent/)  
  **TL;DR:** Builds portable game scenes with coordinated agents and reusable layout and content skills.

### 3.4 Memory Mechanisms

- **WorldCrafter: Consistent Video World Model with Implicit 3D-aware Memory** (2026-09-21)  
  [Paper](https://arxiv.org/pdf/2609.24984) | [Project](https://drexubery.github.io/WorldCrafter/) | [Code](https://github.com/TencentARC/WorldCrafter)  
  **TL;DR:** Uses the target camera pose to read memory tokens from past views, helping the model recover scene details when revisiting a location.

## 4 Long Video Generation

### 4.1 Memory Mechanisms

- **ARMem: Autoregressive Latent Memory for Streaming Video Generation** (2026-12-08)  
  [Paper](https://arxiv.org/pdf/2612.12341) | [Code](https://github.com/wangruoyu02/ARMem)  

  <details>
  <summary><strong>TL;DR:</strong> Jointly denoises video and memory tokens to carry a compact, evolving memory across video segments.</summary>

  1. **用递归更新的 memory 表示中间历史。** 每个 chunk 读取旧 memory，同时生成当前视频和新 memory，再把新 memory 传给下一个 chunk。
  2. **用身份重建 loss 鼓励 memory 保留人物身份。** 给同一人物的人体或头部裁剪图 latent 加噪，以旧 memory 为唯一的历史条件，训练模型恢复裁剪图。这个辅助任务在第一阶段按概率启用。

  </details>

### 4.2 Autoregressive Training

- **Self Gradient Forcing: Native Long Video Extrapolation** (2026-07-22)  
  [Paper](https://arxiv.org/pdf/2607.20368) | [Project](https://zhuang2002.github.io/SelfGradientForcing/) | [Code](https://github.com/zhuang2002/Self_Gradient_Forcing)  

  <details>
  <summary><strong>TL;DR:</strong> Recomputes historical keys and values in a second pass so losses on later frames train how earlier chunks are encoded.</summary>

  1. **解决的问题。** Self Forcing 把历史 KV cache 当作固定输入。后续 chunk 的 loss 能训练当前 chunk 怎么读历史，但沿缓存这条路径，梯度传不回之前把 clean latent 写成 K、V 的计算。SGF 在第二遍重算历史 K、V，补上了这条路径。
  2. **实现方法。** 第一遍按顺序生成，不建反向计算图，保存生成的 clean context 和选定去噪步的 noisy latent。第二遍固定 clean context，重新计算历史 K、V，并用保存的 noisy latent 并行计算各 chunk 在选定步的预测。这样，后续 loss 能训练历史 KV 的写入，同时省去对整条串行生成过程的反传。

  </details>

- **SGF+: Decoupling Gradient Flows for Autoregressive Video Generation** (2026-10-07)  
  [Paper](https://arxiv.org/pdf/2610.10429) | [Project](https://zihan-su.github.io/self-gradient-forcing-plus/) | [Code](https://github.com/Zihan-Su/Self_Gradient_Forcing_Plus)  

  <details>
  <summary><strong>TL;DR:</strong> Trains separate parameters for context writing and denoising under the same generation objective to reduce gradient interference.</summary>

  1. **梯度冲突。** SGF 用同一套参数写入历史 KV cache 和对当前 chunk 去噪。SGF+ 的作者发现，这两条路径对共享参数的梯度经常指向相互冲突的方向。
  2. **参数拆分。** SGF+ 给历史 KV 写入和当前 chunk 去噪各用一套参数。主实验使用两套完整的学生 DiT 参数，仍用同一个生成 loss 联合训练。

  </details>
