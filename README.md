[![Can Zhang · 张灿 — CANN. Multimodal AI researcher seeking full-time roles in 2027. Explore VESTA, RESUME and COSTA.](./docs/cann.gif)](https://aub123.github.io/aub123/)

**[Find the brightest frame or count every flash ↗](https://aub123.github.io/aub123/)** &nbsp; · &nbsp; [Google Scholar](https://scholar.google.com/citations?user=emvhyLsAAAAJ&hl=en) &nbsp; · &nbsp; [Email](mailto:alexlessend@gmail.com)

**2027 届全职求职中** &nbsp; / &nbsp; 多模态大模型 · 长视频理解 · 智能体

I'm **Can Zhang (张灿)**, a master's student at Beijing University of Chemical Technology and a research intern at Baidu. I graduate in 2027 and am looking for full-time research or engineering roles in multimodal AI.

**If a signal flashes three times in an hour of video, how can an agent find all three without watching every frame?** I study how models decide where to look, what to remember and when to question the evidence.

## Selected research

| | Research question | What I found |
| --- | --- | --- |
| [**VESTA**](https://arxiv.org/abs/2608.31005) · arXiv 2026 | Where should a video agent look? | Routing questions to focused, recall or contrastive search improved Video-MME-v2 accuracy by **2.7 points** over VideoARM. |
| [**RESUME**](https://arxiv.org/abs/2609.39563) · arXiv 2026 | What changed between frames? | Updating visual state with motion vectors and residuals improved scores by **5.1 points on TOMATO** and **3.9 on MVBench** over LLaVA-Video-7B. |
| [**COSTA**](https://openaccess.thecvf.com/content/CVPR2026F/html/Zhang_COSTA_Collaborative_Open-Set_Test-Time_Adaptation_Through_Robust_Prototype_Learning_CVPRF_2026_paper.html) · CVPR 2026 Findings | Can a model adapt while recognizing unfamiliar classes? | I coupled prototype learning with out-of-distribution detection and evaluated the method on **36 datasets**. |

<details>
<summary><strong>Four more papers on adaptation, generalization and noisy labels</strong></summary>

- [AIM — Augmentation-Invariant Memory for Robust Open-set Test-Time Adaptation](https://doi.org/10.1109/IJCNN69854.2026.11729088) · IJCNN 2026
- [Multi-Cache Enhanced Prototype Learning for Test-Time Generalization of Vision-Language Models](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_Multi-Cache_Enhanced_Prototype_Learning_for_Test-Time_Generalization_of_Vision-Language_Models_ICCV_2025_paper.html) · ICCV 2025
- [Mitigating Cache Noise in Test-Time Adaptation for Large Vision-Language Models](https://doi.org/10.1109/ICME59968.2025.11209257) · ICME 2025
- [Double-Shrink — Enhancing Model Robustness under SDN Noise by Reducing Uncertain Confidence](https://doi.org/10.1109/ICME59968.2025.11209463) · ICME 2025

</details>

## Research engineering

At **Baidu**, I work on how video agents find evidence and remember what changes over time. I built tools for searching video and speech, along with a platform that verified about 260,000 training trajectories against execution logs. I also study how coding agents debug software by comparing runs with and without a hint about where the bug is.

At **TeleAI** (China Telecom AI Research Institute), I built systems for pretraining and fine-tuning vision-language models across multiple machines. When a 235B training run stalled, I compared logs across GPUs to trace the communication failure. I also used controlled experiments to diagnose instability during reinforcement learning and adapted a model to spot violations in urban inspection footage.
