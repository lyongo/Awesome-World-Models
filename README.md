
# Awesome World Models [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources and papers on **World Models** — covering the latest advances in **foundational video generation models**, **causal and interactive video world models**, **unified generation & understanding**, **long-term video generation**, **physics-aware generation**, and **distillation and acceleration** for interactive applications.

---

## 🌍 Introduction

The term **world model** has gained remarkable traction in recent years, yet it remains **overloaded**: different communities use it to mean different things.  

At a high level, a world model can be understood in two complementary paradigms:

- **Internal world understanding models**: abstract models that predict high-level outcomes and enable reasoning in a semantic space, similar to how the human brain forms internal mental models.  
- **External world simulation models**: detailed models that aim to simulate reality at the pixel or physics level, like a high-fidelity virtual environment.  

Both perspectives are valid and can complement each other. For example, embodied agents may use an **internal predictive model** for planning while relying on an **external simulator** for interaction and training.

---

## From Video Generation to Video World Models

Recent advances in **video generation** (e.g., Kuaishou’s *Keling*, OpenAI’s *Sora*, Google’s *Veo3*) demonstrate the ability to create photorealistic, temporally coherent video. Yet, such models remain **passive generators**: they lack causality, interactivity, persistence, and physical grounding — all essential for true *video world models*.  

A genuine **Video World Model** should therefore be:

- **Causal** — future frames depend only on past context.  
- **Interactive** — responsive to agent or user actions.  
- **Persistent** — capable of sustaining long, coherent sequences.  
- **Real-time** — supporting responsive simulation at interactive speed.  
- **Physics-aware** — adhering to physical laws and causal dynamics.  

---

## 📑 Contents

- [Video Foundation Models](#video-foundation-models)  
- [Video World Models](#video-world-models)  
- [Unified Generation & Understanding](#unified-generation--understanding)  
- [Long Video Generation](#long-video-generation)  
- [Physics-aware Generation](#physics-aware-generation)  
- [Real-time Video Generation — Distillation & Acceleration](#real-time-video-generation--distillation--acceleration)  

---

## 🎥 Video Foundation Models
> Base generative models for video, serving as backbones for downstream world modeling tasks.

| Date | Name | Title | Paper / Blog | Code |
|:-:|:-:|:-|:-:|:-:|
| 2025-07 | **Wan2.2** | *Wan: Open and Advanced Large-Scale Video Generative Models*| [arxiv](https://arxiv.org/abs/2503.20314) | [code](https://github.com/Wan-Video/Wan2.2) |
| 2025-05 | **Magi-1** | *MAGI-1: Autoregressive Video Generation at Scale*| [arxiv](https://arxiv.org/abs/2505.13211) | [code](https://github.com/SandAI-org/MAGI-1) |
| 2025-02 | **Cosmos** | *Cosmos World Foundation Model Platform for Physical AI*| [arxiv](https://arxiv.org/abs/2501.03575) | [code](https://github.com/nvidia-cosmos) |
| 2025-02 | **StepVideo** | *Step-Video-T2V Technical Report: The Practice, Challenges, and Future of Video Foundation Model*| [arxiv](https://arxiv.org/abs/2502.10248) | [code](https://github.com/stepfun-ai/Step-Video-T2V) |
| 2024-12 | **Veo 3** | *Google DeepMind’s next-gen video generator* | [blog](https://deepmind.google/models/veo) | - |
| 2024-12 | **HunyuanVideo** | *HunyuanVideo: A Systematic Framework For Large Video Generation Model*| [arxiv](https://arxiv.org/abs/2412.03603) |[code](https://github.com/Tencent-Hunyuan/HunyuanVideo) |
| 2024-10 | **MovieGen** | *Movie Gen: A Cast of Media Foundation Models*| [arxiv](https://arxiv.org/abs/2410.13720) | - |
| 2024-08 | **CogVideoX** | *CogVideoX: Text-to-Video Diffusion Models with An Expert Transformer* | [arxiv](https://arxiv.org/abs/2408.06072) | [code](https://github.com/zai-org/CogVideo) |
| 2024-02 | **Sora** | *Video generation models as world simulators* | [blog](https://openai.com/research/video-generation-models-as-world-simulators) | - |
<!-- | 2024-06 | **Keling** | *-*| [arxiv](http://kling.kuaishou.com/) | - | -->
<!-- | 2024-01 | **Lumiere** | *Lumiere: A Space-Time Diffusion Model for Video Generation*  | [arxiv](https://arxiv.org/abs/2401.12945) | - | -->
<!-- 
| 2024 | **Show-1** | *Long-form Text-to-Video Generation* | [paper](https://arxiv.org/abs/2405.02637) | [code](https://github.com/showlab/show-1) | -->

---

## 🌐 Video World Models
> Models that explicitly learn environment dynamics and causal structures through video prediction.

| Date | Name | Title | Paper / Blog | Code |
|:-:|:-:|:-|:-:|:-:|
| 2025-08 | **Yan** | *Yan: Foundational Interactive Video Generation* | [paper](https://arxiv.org/abs/2508.08601) | - |
| 2025-08 | **Matrix-Game 2.0** | *Matrix-Game 2.0: An Open-Source, Real-Time, and Streaming Interactive World Model*  | [paper](https://arxiv.org/abs/2508.13009) | - |
| 2025-08 | **MineWorld** | *MineWorld: a Real-Time and Open-Source Interactive World Model on Minecraft*  | [paper](https://arxiv.org/abs/2504.08388) | - |
| 2025-08 | **Genie3** | *Genie 3: A new frontier for world models* (Google DeepMind) | [paper](https://deepmind.google/discover/blog/genie-3-a-new-frontier-for-world-models/2) | - |
| 2018-03 | **World Models** | *World Models* (Ha & Schmidhuber) | [paper](https://arxiv.org/abs/1803.10122) | [code](https://github.com/hardmaru/world-models) |

<!-- | 2020 | **Dreamer** | *Dream to Control: Learning Behaviors by Latent Imagination* | [paper](https://arxiv.org/abs/1912.01603) | [code](https://github.com/google-research/dreamer) | -->

---


## 🔄 Unified Generation & Understanding
> Toward models that integrate both generative and perceptual abilities in a single framework.

| Date | Name | Title | Paper | Code |
|:-:|:-:|:-|:-:|:-:|
| 2025-06 | **Show-o2** | *Improved Native Unified Multimodal Models* | [paper](https://arxiv.org/abs/2506.15564) | [code](https://github.com/showlab/Show-o/tree/main/show-o2) |
| 2025-05 | **MMaDA** | *MMaDA: Multimodal Large Diffusion Language Models* | [paper](https://arxiv.org/abs/2505.15809) | [code](https://github.com/Gen-Verse/MMaDA) |
| 2025-05 | **BAGEL** | *Emerging Properties in Unified Multimodal Pretraining* | [paper](https://arxiv.org/abs/2505.14683) | [code](https://github.com/ByteDance-Seed/Bagel) |
| 2024-09 | **Emu3** | *Emu3: Next-Token Prediction is All You Need* | [paper](https://arxiv.org/abs/2409.18869) | [code](https://github.com/baaivision/Emu3) |
| 2024-09 | **VILA-U** | *VILA-U: a Unified Foundation Model Integrating Visual Understanding and Generation* | [paper](https://arxiv.org/abs/2409.04429) | [code](https://github.com/mit-han-lab/vila-u) |
| 2024-08 | **Show-o1** | *One Single Transformer to Unify Multimodal Understanding and Generation* | [paper](https://arxiv.org/pdf/2408.12528) | [code](https://github.com/showlab/Show-o) |
| 2024-08 | **Transfusion** | *Transfusion: Predict the Next Token and Diffuse Images with One Multi-Modal Model* | [paper](https://arxiv.org/abs/2408.11039) | [code]() |
| 2024-05 | **Chameleon** | *Chameleon: Mixed-Modal Early-Fusion Foundation Models* | [paper](https://arxiv.org/abs/2405.09818) | [code](https://github.com/facebookresearch/chameleon) |

<!-- | 2025 | **GPT-4o** | ** | [blog](https://openai.com/index/hello-gpt-4o/) | - |
| 2025 | **Nano Banana** | *Google DeepMind's image editing model* | [blog](https://gemini.google/overview/image-generation/) |-|
| 2025-08 | **Qwen-Imange** | *Qwen-Image Technical Report* | [paper](https://arxiv.org/abs/2508.02324) | [code](https://github.com/QwenLM/Qwen-Image) | -->
---


## 🕒 Long Video Generation
> Models focusing on long-term, minute-scale, temporally consistent video synthesis.

| Date | Name | Title | Paper | Code |
|:-:|:-:|:-|:-:|:-:|
| 2025-08 | **MOC** | *Mixture of Contexts for Long Video Generation* | [paper](https://arxiv.org/abs/2508.21058) | - |
| 2025-06 | **Context-as-Memory** | *Context as Memory: Scene-Consistent Interactive Long Video Generation with Memory Retrieval* | [paper](https://arxiv.org/abs/2506.03141) | [code](https://github.com/KwaiVGI/Context-as-Memory) |
| 2025-06 | **Self-Forcing** | *Self Forcing: Bridging the Train-Test Gap in Autoregressive Video Diffusion* | [paper](https://arxiv.org/abs/2506.08009) | [code](https://github.com/guandeh17/Self-Forcing) |
| 2024-05 | **FIFO-Diffusion** | *FIFO-Diffusion: Generating Infinite Videos from Text Without Training* | [paper](https://arxiv.org/abs/2405.11473) | [code](https://github.com/jjihwan/FIFO-Diffusion_public) |
| 2024-12 | **Causvid** | *From Slow Bidirectional to Fast Autoregressive Video Diffusion Models* | [paper](https://arxiv.org/abs/2412.07772) | [code](https://github.com/tianweiy/CausVid) |
| 2024-07 | **Diffusion-Forcing** | *Diffusion Forcing: Next-token Prediction Meets Full-Sequence Diffusion* | [paper](https://arxiv.org/abs/2407.01392) | [code](https://github.com/buoyancy99/diffusion-forcing) |


---

## ⚖️ Physics-aware Generation
> Enhancing video models with physical realism and causal correctness.

| Date | Name | Title | Paper | Code |
|:-:|:-:|:-|:-:|:-:|
| 2024-11 | **Phyworld** | *How Far is Video Generation from World Model: A Physical Law Perspective* | [paper](http://arxiv.org/abs/2411.02385) | [code](https://github.com/phyworld/phyworld) |
| 2025-01 | **Physics-IQ** | *How Far is Video Generation from World Model: A Physical Law Perspective* | [paper](http://arxiv.org/abs/2501.09038) | [code](https://github.com/google-deepmind/physics-IQ-benchmark) |
| 2025-03 | **WISA** | *WISA: World Simulator Assistant for Physics-Aware Text-to-Video Generation* | [paper](https://arxiv.org/pdf/2503.08153) | [code](https://github.com/360CVGroup/WISA) |
<!-- | 2023 | **QI .,etc** | *Synthetic Video Enhances Physical Fidelity in Video Synthesis* | [paper](https://arxiv.org/pdf/2503.20822) | - | -->
<!-- | 2024 | **** | ** | [paper]() | [code]() | -->

---


## ⚡ Real-time Video Generation — Distillation & Acceleration
> Techniques to accelerate inference, distill large models, and achieve real-time deployment.

| Date | Name | Title | Paper | Code |
|:-:|:-:|:-|:-:|:-:|
| 2025-05 | **MeanFlow** | *Mean Flows for One-step Generative Modeling* | [paper](https://arxiv.org/abs/2505.13447) | [code](https://github.com/Gsunshine/meanflow) |
| 2023-11 | **DMD** | *One-step Diffusion with Distribution Matching Distillation* | [paper](https://arxiv.org/abs/2311.18828) | [code](https://github.com/tianweiy/DMD2) |



## 📚 Resources

Background materials, surveys, blogs, and talks related to **world models**:

* 📝 **Blog**: [Towards Video World Models](https://www.xunhuang.me/blogs/world_model.html) — by [Xun Huang](https://www.xunhuang.me/)
- [WorldModelsAtlas: dataset selection guide and blank research record](https://worldmodelsatlas.site/ai-dataset-atlas) - Source-linked guidance for distinguishing robot-action, egocentric-video and navigation data, with blank CSV/HTML records for task, version, split, terms and evaluation choices.
---

## 📌 Contributing

Contributions are welcome! 🎉
If you want to add a new paper, dataset, or resource:

1. Fork this repository
2. Add your entry in the appropriate section
3. Submit a Pull Request

---