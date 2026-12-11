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

## 4 Long Video Generation

### 4.1 Memory Mechanisms

- **ARMem: Autoregressive Latent Memory for Streaming Video Generation** (2026-12-08)  
  [Paper](https://arxiv.org/pdf/2612.12341) | [Code](https://github.com/wangruoyu02/ARMem)  
  **TL;DR:** Jointly denoises video and memory tokens to carry a compact, evolving memory across video segments.

### 4.2 Autoregressive Training

- **Self Gradient Forcing: Native Long Video Extrapolation** (2026-07-22)  
  [Paper](https://arxiv.org/pdf/2607.20368) | [Project](https://zhuang2002.github.io/SelfGradientForcing/) | [Code](https://github.com/zhuang2002/Self_Gradient_Forcing)  
  **TL;DR:** Recomputes historical keys and values in a second pass so losses on later frames train how earlier chunks are encoded.

- **SGF+: Decoupling Gradient Flows for Autoregressive Video Generation** (2026-10-07)  
  [Paper](https://arxiv.org/pdf/2610.10429) | [Project](https://zihan-su.github.io/self-gradient-forcing-plus/) | [Code](https://github.com/Zihan-Su/Self_Gradient_Forcing_Plus)  
  **TL;DR:** Trains separate parameters for context writing and denoising under the same generation objective to reduce gradient interference.
