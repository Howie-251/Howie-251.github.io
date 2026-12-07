---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span id="about" class="home-anchor"></span>

I am a first-year M.S. student at the [John Hopcroft Center for Computer Science](https://jhc.sjtu.edu.cn/) and the [School of Computer Science](https://www.cs.sjtu.edu.cn/), [Shanghai Jiao Tong University](https://www.sjtu.edu.cn/), advised by [Prof. Shuai Li](https://shuaili8.github.io/). My research focuses on reinforcement learning and post-training for large language models, especially reward modeling, LLM reasoning, agent evaluation, and AI for Science.

I am currently working on LLM-powered assistant evaluation and RLHF-style reward modeling in real-world decision systems. These experiences shape my broader interest in scalable feedback, evaluation, and alignment for foundation models. I am seeking research internship opportunities related to foundation models, post-training, reward modeling, LLM reasoning, and agents.

[CV](/files/ZuhaoZhang_CV.pdf) · [Email](mailto:zhzhang5@sjtu.edu.cn) · [GitHub](https://github.com/Howie-251)

<span id="experiences" class="home-anchor"></span>

## Experiences

**MiniMax**  
*Pretrain Group*  
*Aug. 2026 - Present*

- **Pretrain Benchmark**: rewrote post-training benchmark traces into step- and atomic-granularity evaluations to improve pretrain-posttrain correlation; step level is multiple-choice, atomic level scores thinking and key results.
- **Pretrain OOD validation set (code trace)**: converted trace data into atomic continuations to provide a loss signal for downstream agentic coding during pretraining, scoring only the tokens of core snippets.
- **Data pipeline**: rebuilt the small-source pipeline, delivering **607.33B** pure-text tokens in total and recovering/adding **500B+** tokens (**>82%** of total output); built a data dashboard comparing data before/after processing and across pipeline versions; added an Agent Review fallback that flags bad cases and issues per-source review reports; proposed MinHash intra-document paragraph deduplication with a general parameter set that is nearly **500x** faster with low false positives.
- **Scaling law search**: established reliable LR / WD / GBS settings for ladder experiments, and extrapolated from the ladder to guide parameter choices for big runs.

**IBG Marketplace, DiDi**  
*Algorithm Transaction Strategy (CCF Gaia Scholar), advised by Zihao Lu*  
*Mar. 2026 - Aug. 2026*

- Developed an RLHF-style reward modeling pipeline for personalized order-hold policy optimization in ride-hailing marketplaces.
- Modeled human reward signals and online feedback as optimizable reward targets, improving order-hold effectiveness while reducing reliance on exhaustive policy search.
- Validated and launched the strategy, improving dispatch success rate by **0.2%**; the policy has been deployed in **Mexico** and **Brazil**.

**CTO-Emerald-Nova-Agent, Ant Group**  
*Research Intern in GUI Agent / LLM Assistant Evaluation, advised by Chenyi Zhuang*  
*Oct. 2025 - Mar. 2026*

- Led **MiniAppBench** and **MiniAppEval**, an LLM-powered assistant benchmark and static/dynamic evaluation framework for interactive HTML MiniApps.
- Built an internal **Reward Server** and evaluation pipeline adopted by model training and evaluation workflows.
- Contributed to **AWorld** by fixing MCP tool-calling issues in high-concurrency online environments, improving training and evaluation efficiency.

<span id="publications" class="home-anchor"></span>

## Publications

**MiniMax-M4: Scaling Model Intelligence Under Compute Constraints**  
*Technical Report*  
[Technical Report (PDF)](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)

**MiniAppBench: Evaluating the Shift from Text to Interactive HTML Responses in LLM-Powered Assistants**  
**Zuhao Zhang**, Yuyue Cheng, Yuante Li, Chengyi Zhuang, Linjian Mo, Shuai Li  
*ICML 2026 Spotlight* (Oral Pending)  
[Project Page](https://miniappbench.github.io/)

**MathRSI: A Self-Improving Agent Harness for Mathematical Discovery and Proof**  
*ICML 2027, in submission*  
[Project Page](https://lisresearchgroup.github.io/math-rsi/)

**ALIGN-HOLD: Experience Alignment for Real-Time Hold Control in Large-Scale Ride-Hailing Matching at DiDi**  
*KDD 2027*  
[Paper](https://arxiv.org/pdf/2609.09685)

**ERiC: Entropic Robust Inference-in-the-Loop Control for Irreversible Decisions under Structural Uncertainty**  
**Zuhao Zhang**, Zhijie Wang, Shuai Li, Meng Jin, Xinbing Wang  
*AAAI 2027*

<span id="projects" class="home-anchor"></span>

## Projects

**LLM-Based Scientific Discovery: An Evolutionary Framework for Searching High-Dimensional Error-Correcting Codes**  
*In preparation, Shanghai AI Laboratory / Shanghai Innovation Institute*  
*Dec. 2025 - Present*

- Built a Math Agent framework for code self-evolution to search high-dimensional error-correcting codes and approach theoretical bounds.
- Found a **[31, 16, 7]** optimal linear code through code-evolution search; currently exploring still-unverified theoretical upper bounds.

<span id="education" class="home-anchor"></span>

## Education

**Shanghai Jiao Tong University**  
M.S. student, Computer Science and Technology, John Hopcroft Center for Computer Science  
*Sep. 2025 - Mar. 2028 (expected)*  
Advisor: [Prof. Shuai Li](https://shuaili8.github.io/)

**Tongji University**  
B.Eng. in Computer Science and Technology  
*Sep. 2021 - Jun. 2025*  
GPA: **4.77/5.00**; Rank: **21/130**

<span id="awards" class="home-anchor"></span>

## Awards

- National Scholarship, Shanghai Jiao Tong University.
- Top Honors for the Graduation Thesis at Tongji University (**Top 0.2%**).
- Tongji University Academic Scholarship - First-class, 2024 (**Top 5%**).
- Tongji University Academic Scholarship - First-class, 2023 (**Top 5%**).
- Tongji University Academic Scholarship - First-class, 2022 (**Top 5%**).

<span id="teaching" class="home-anchor"></span>

## Teaching

- Teaching Assistant, Advanced Language Program Design (Honor Class), Tongji University: Fall 2024, Fall 2023, Fall 2022; Spring 2024, Spring 2023.
