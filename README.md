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

Across two research internships, I built a video agent training data platform, trained **7B–235B vision-language models**, and designed benchmarks to measure how agents use tools.

### Baidu · Long-video understanding and agent evaluation

*Research Intern · Multimodal Pretraining · Feb 2026 – present*

- **Video agent training data.** I independently built a platform that produced **about 260,000 verified multi-turn trajectories**, from task creation to release. I ran MCP video tools in isolated sandboxes, checked each trajectory against execution logs and reran affected tasks after detecting answer leakage.
- **Long-video retrieval.** For [VESTA](https://arxiv.org/abs/2608.31005), I built three search strategies over a shared visual and speech index. The agent tracks timestamps and conflicting evidence to decide where to look next. Without additional training, it scored **50.3 on Video-MME-v2** and **68.7 on LVBench**.
- **Efficient video inference.** I trained [RESUME](https://arxiv.org/abs/2609.39563) to update visual memory from motion vectors and residuals. It reduced **time to first token by 32.8%** and covered **about 7× as much video** as frame-by-frame encoding under the same token budget.
- **Coding agent evaluation.** SWE-Craft success rates varied by **9.8 percentage points** across reruns. I designed paired tasks to isolate the cost of locating a bug. A single function-level hint cut exploration steps by **26.1%** and tool calls by **26.9%**. I reproduced the effect in two agent frameworks.

<details>
<summary>Keyframe selection, data quality and math evaluation</summary>

- **Keyframe selection.** I segmented videos using optical flow and pixel differences, then selected complementary frames based on relevance, novelty and uncertainty.
- **Data and evaluation.** I validated image and video datasets with sample replays, unit tests and visual checks. I integrated **2,818 College Math problems across seven topics** into ERNIE-Eval and fixed scoring errors caused by stalled SymPy simplification.

</details>

### China Telecom AI Research Institute · Multimodal training

*Multimodal Pretraining · Oct 2025 – Jan 2026 · Outstanding Intern*

- **Distributed training.** I built training pipelines for TeleMM-7B and Qwen3-VL at 30B and 235B. Comparing NCCL logs across ranks helped me resolve a communication hang. I completed **31,250 fine-tuning steps on 1 million examples** for the 235B model on **128 A800 GPUs across 16 nodes**.
- **Reinforcement learning.** When GRPO reward and entropy collapsed together around step 125, I ran three controlled data experiments to isolate the cause. After the fix, the 7B model reached **88.7 on OCRBench** and **61.7 on MMStar** at step 200.

<details>
<summary>Domain adaptation and multimodal reasoning data</summary>

- **Urban inspection.** I fine-tuned RBDash-v2-7B with LoRA on about 7,000 examples across seven categories. I mapped free-form predictions to per-class confusion matrices and measured **over 85% overall detection accuracy** on the test set.
- **Reasoning data.** For **1.1 million candidate examples**, I designed a workflow for selecting hard cases, generating reasoning traces, filtering duplicates and checking consistency. I measured generation time at roughly 20 seconds per example with a 235B model and estimated the cost of scaling production.

</details>

### Research projects · Video agent memory and edge–cloud inference

- **Learning to use evidence.** I paired short-term visual memory with searchable event summaries and speech. Rewarding the agent for retrieving and using evidence raised its **tool-use rate from 3.07% to 99.80%**.
- **Bandwidth-limited video reasoning.** I designed a protocol for an edge device to send only question-relevant evidence to the cloud. It averaged **54.2% accuracy across four long-video benchmarks**, 3.9 points above a cascade and 4.5 points above edge-only inference.

[Explore the research demos](https://aub123.github.io/aub123/#story) · [View my engineering experience](https://aub123.github.io/aub123/#experience)

**Tools** &nbsp; Python · PyTorch · Megatron · verl · Ray · MS-Swift · Docker
