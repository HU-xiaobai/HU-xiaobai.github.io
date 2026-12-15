---
permalink: /
title: ""
excerpt: "Zhanghao Hu: interactive models, personal agents, agent memory, and recursive self-improvement."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class="anchor" id="about-me"></span>
<span class="anchor" id="-about-me"></span>

<h1 id="profile-overview">✨ About Me</h1>

Hi, everyone! I am currently a third-year PhD student (10.2024–) in the [NLP Group at King's College London](https://kclnlp.github.io/). I am fortunate to be supervised by [Dr. Lin Gui](https://sites.google.com/view/lin-gui/about-me) and [Prof. Yulan He](https://sites.google.com/view/yulanhe). I completed my MSc in Artificial Intelligence at the University of Edinburgh and my BEng in Electronics and Electrical Engineering through the joint programme between the University of Edinburgh and North China Electric Power University (NCEPU). I was fortunate to be supervised by [Prof. Frank Keller](https://homepages.inf.ed.ac.uk/keller/) for my MSc and [Dr. Jiabin Jia](https://eng.ed.ac.uk/about/people/dr-jiabin-jia) for my BEng.

My current research focuses on **Interactive and omni-modal models** and **Harness-level recursive self-improvement (RSI)**, with a particular interest in **Personal agents**. I am currently a **Senior Researcher Intern at Today AI**, responsible for **mid-training and post-training of interactive models**. I have led or co-led **8 research works as first/co-first author**, with publications at **NeurIPS, AAAI (Oral), ACL, and LREC-COLING**, among others. Previously, I was a **Qingyun Research Intern at Tencent Yuanbao**.

⭐ I am actively seeking job opportunities. Please feel free to contact me about relevant openings.

<div class="profile-links">
  <a href="mailto:zhanghao.hu@kcl.ac.uk"><i class="fas fa-envelope"></i> Email</a>
  <span class="profile-link-separator" aria-hidden="true">/</span>
  <a href="https://x.com/HZhanghao" target="_blank" rel="noopener noreferrer"><i class="fab fa-twitter"></i> Twitter</a>
  <span class="profile-link-separator" aria-hidden="true">/</span>
  <a href="https://xhslink.cn/o/5za2nfHuc2y" target="_blank" rel="noopener noreferrer"><i class="fas fa-book-open"></i> RedNote</a>
  <span class="profile-link-separator" aria-hidden="true">/</span>
  <a href="https://scholar.google.com/citations?user=trDOsRsAAAAJ" target="_blank" rel="noopener noreferrer">
    <i class="fas fa-graduation-cap"></i> Google Scholar
    <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fhu-xiaobai.github.io%2Fassets%2Fgs_data_shieldsio.json&amp;logo=Google%20Scholar&amp;labelColor=f6f6f6&amp;color=9cf&amp;style=flat&amp;label=citations" alt="Citations">
  </a>
  <span class="profile-link-separator" aria-hidden="true">/</span>
  <a href="https://github.com/HU-xiaobai" target="_blank" rel="noopener noreferrer">
    <i class="fab fa-github"></i> GitHub
    <img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fhu-xiaobai.github.io%2Fassets%2Fstars_data_shieldsio.json&amp;logo=github&amp;logoColor=181717&amp;labelColor=f6f6f6&amp;color=9cf&amp;style=flat&amp;label=stars" alt="Stars">
  </a>
</div>

<span class="anchor" id="research-summary"></span>
<span class="anchor" id="-research-summary"></span>

<h1 id="research-interests">🔍 Research Interests</h1>

My work connects **model training** with the **memory, evaluation, and harnesses** that support effective interaction and improvement through feedback. My current research interests include:

* **Interactive and Omni-Modal Models.** I work on mid-training and post-training for interactive models, with a current focus on personal agents and omni-modal interaction. I am interested in how model capabilities and agent harnesses can work together to support effective, sustained interaction.

* **Harness Self-Improvement and RSI.** I investigate how agents can improve their memory, behaviour, and supporting harnesses through interaction and feedback. My current work explores **harness-level recursive self-improvement** for interactive and omni-modal agents.

* **Agent Memory and Context Management.** I study how agents organise, retrieve, and use experience over time. My work spans efficient QA representations through [EEE-QA (LREC-COLING 2024)](https://aclanthology.org/2024.lrec-main.490/), retrieval and context selection through [EmbQA (ACL 2025)](https://arxiv.org/abs/2503.01606) and [SPS (AAAI 2026 Oral)](https://arxiv.org/abs/2508.05909), and structured long-term memory through [xMemory (NeurIPS 2026)](https://arxiv.org/abs/2602.02007). My current interests include **adaptive memory organisation and utility-driven memory evolution**.

* **Agent Evaluation and Collaboration.** I develop benchmarks for evaluating how agents use memory and fulfil responsibilities in realistic interactions. My recent work includes [GroupAssistBench](https://arxiv.org/abs/2611.04867) for memory-informed group assistance and **CoMateEval** for dynamic multi-party collaboration.

My broader research experience includes **efficient LLM reasoning** ([CODI, EMNLP 2025](https://arxiv.org/abs/2502.21074)), **robustness and hallucination detection** ([OSCR-Attack, ACL Findings 2026](https://aclanthology.org/2026.findings-acl.1235/); [ICML 2026](https://proceedings.mlr.press/v306/qi26d.html)), and **multimodal reasoning and generation** ([VQG, ACL ALVR 2024](https://aclanthology.org/2024.alvr-1.12/); [Human Motion Generation, TPAMI 2025](https://www.techrxiv.org/doi/full/10.36227/techrxiv.172793202.22697340)).

<!-- Keep these HTML lines flush left, without blank lines inside the container. -->
<span class="anchor" id="internships"></span>
<span class="anchor" id="-internships"></span>
<h1 id="industry-experience">💼 Industry Experience</h1>
<div class="industry-compact" markdown="0" style="margin:10px 0 22px;">
<div class="industry-card" aria-labelledby="experience-today-ai" style="margin:0 0 9px;padding:11px 15px;border:1px solid #e1e6ec;border-left:3px solid #527bbd;border-radius:8px;background:#f8fbff;">
<div style="display:flex;flex-wrap:wrap;align-items:baseline;justify-content:space-between;gap:3px 12px;">
<h2 id="experience-today-ai" style="display:flex;flex-wrap:wrap;align-items:center;gap:6px;min-width:0;margin:0!important;padding:0!important;border:0!important;font-size:1em;line-height:1.35;">Today AI <span style="display:inline-block;padding:1px 7px;border-radius:10px;background:#eaf0f8;color:#426392;font-size:0.7em;font-weight:600;line-height:1.5;white-space:nowrap;"></span></h2>
<span style="color:#46515e;font-size:0.85em;font-weight:600;line-height:1.4;">Senior Researcher Intern</span>
</div>
<p style="margin:4px 0 6px!important;color:#687383;font-size:0.82em;line-height:1.45;"><span style="white-space:nowrap;">Nov 2026–Present</span> <span aria-hidden="true" style="margin:0 4px;color:#9aa4b1;">·</span> Interactive Models · Personal Agents · Harness RSI</p>
<ul style="margin:5px 0 0!important;padding-left:19px;">
<li style="margin:0 0 3px;font-size:0.9em;line-height:1.45;">Responsible for <strong>mid-training and post-training</strong> of interactive models.</li>
<li style="margin:0 0 3px;font-size:0.9em;line-height:1.45;">Explore <strong>harness-level RSI</strong> for interactive and omni-modal agents.</li>
<li style="margin:0;font-size:0.9em;line-height:1.45;">Co-led <strong>CoMateEval</strong>, a benchmark for dynamic multi-party collaboration.</li>
</ul>
</div>
<div class="industry-card" aria-labelledby="experience-tencent" style="margin:0 0 9px;padding:11px 15px;border:1px solid #e1e6ec;border-left:3px solid #a9b5c4;border-radius:8px;background:#fff;">
<div style="display:flex;flex-wrap:wrap;align-items:baseline;justify-content:space-between;gap:3px 12px;">
<h2 id="experience-tencent" style="display:flex;flex-wrap:wrap;align-items:center;gap:6px;min-width:0;margin:0!important;padding:0!important;border:0!important;font-size:1em;line-height:1.35;"><a href="https://yuanbao.tencent.com/" target="_blank" rel="noopener noreferrer" style="color:inherit;text-decoration:none;">Tencent Yuanbao</a> <span style="display:inline-block;padding:1px 7px;border-radius:10px;background:#eaf0f8;color:#426392;font-size:0.7em;font-weight:600;line-height:1.5;white-space:nowrap;">Qingyun Program</span></h2>
<span style="color:#46515e;font-size:0.85em;font-weight:600;line-height:1.4;">Research Intern</span>
</div>
<p style="margin:4px 0 6px!important;color:#687383;font-size:0.82em;line-height:1.45;"><span style="white-space:nowrap;">Apr 2026–Nov 2026</span> <span aria-hidden="true" style="margin:0 4px;color:#9aa4b1;">·</span> Agent Memory · Agent Evaluation</p>
<ul style="margin:5px 0 0!important;padding-left:19px;">
<li style="margin:0 0 3px;font-size:0.9em;line-height:1.45;">Developed <a href="https://arxiv.org/abs/2602.02007"><strong>xMemory</strong></a> (<strong>NeurIPS 2026</strong>) and explored <strong>utility-driven memory evolution</strong>. <a href="https://github.com/HU-xiaobai/xMemory">[Code]</a></li>
<li style="margin:0 0 3px;font-size:0.9em;line-height:1.45;">Led <a href="https://arxiv.org/abs/2611.04867"><strong>GroupAssistBench</strong></a>, a benchmark for real-world group assistance. <a href="https://github.com/Tencent/GroupAssistBench">[Code]</a> <a href="https://huggingface.co/datasets/tencent/GroupAssistBench">[Dataset]</a></li>
<li style="margin:0;font-size:0.9em;line-height:1.45;">Applied research insights to the <strong>design and development of Yuanbao's memory system</strong>.</li>
</ul>
</div>
<div class="industry-card" aria-labelledby="experience-01ai" style="margin:0 0 9px;padding:11px 15px;border:1px solid #e1e6ec;border-left:3px solid #a9b5c4;border-radius:8px;background:#fff;">
<div style="display:flex;flex-wrap:wrap;align-items:baseline;justify-content:space-between;gap:3px 12px;">
<h2 id="experience-01ai" style="display:flex;flex-wrap:wrap;align-items:center;gap:6px;min-width:0;margin:0!important;padding:0!important;border:0!important;font-size:1em;line-height:1.35;"><a href="https://www.01.ai/" target="_blank" rel="noopener noreferrer" style="color:inherit;text-decoration:none;">01.AI</a></h2>
<span style="color:#46515e;font-size:0.85em;font-weight:600;line-height:1.4;">Research Intern</span>
</div>
<p style="margin:4px 0 6px!important;color:#687383;font-size:0.82em;line-height:1.45;"><span style="white-space:nowrap;">Apr 2024–Aug 2024</span> <span aria-hidden="true" style="margin:0 4px;color:#9aa4b1;">·</span> Speech Modelling · Multimodal Generation</p>
<ul style="margin:5px 0 0!important;padding-left:19px;">
<li style="margin:0 0 3px;font-size:0.9em;line-height:1.45;">Built data and fine-tuning pipelines for <strong>e-commerce voice cloning</strong>.</li>
<li style="margin:0;font-size:0.9em;line-height:1.45;">Co-authored a <a href="https://www.techrxiv.org/doi/full/10.36227/techrxiv.172793202.22697340"><strong>human motion generation survey</strong></a> in <strong>IEEE TPAMI (2025)</strong>.</li>
</ul>
</div>
</div>

<span class="anchor" id="-news"></span>

<h1 id="news">🔥 News</h1>
<div class="news-list" tabindex="0" aria-label="Recent news">
<ul>
<li title="SoS-RoPE: Structure-Aware and Serialization-Invariant Positional Encoding for Retrieval-Augmented Generation"><b>2026.11</b>: Our work on <b>positional encoding for retrieval-augmented generation</b> was accepted at <b>AAAI</b>.</li>
<li><b>2026.11</b>: I joined <b>Today AI</b> as a <b>Senior Researcher Intern</b>, working on interactive models, personal agents, and harness-level self-improvement.</li>
<li title="Beyond Static Cropping: Layer-Adaptive Visual Localization and Decoding Enhancement"><b>2026.09</b>: Our work on <b>visual grounding in vision-language models</b> was accepted at <b>EACL 2026 Findings</b>.</li>
<li><b>2026.09</b>: <span class="news-authorship" title="First-listed co-first author; equal contribution">[First author]</span> Our work on <b>agent memory</b>, <a href="https://arxiv.org/abs/2602.02007"><b>xMemory</b></a>, was accepted at <b>NeurIPS 2026</b>.</li>
<li title="Beyond Task Boundaries: Instruction-Level Parameter Isolation for Supervised Fine-Tuning"><b>2026.09</b>: Our work on <b>supervised fine-tuning</b> was accepted at <b>EMNLP 2026 (Oral)</b>.</li>
<li title="Detecting Contextual Hallucinations in LLMs with Frequency-Aware Attention"><b>2026.05</b>: Our work on <b>contextual hallucination detection</b> was accepted at <b>ICML 2026</b>.</li>
<li><b>2026.04</b>: I joined <b>Tencent Yuanbao's Qingyun Program</b> as a research intern working on agent memory.</li>
<li><b>2026.04</b>: <span class="news-authorship">[Co-first author]</span> Our work on <b>LLM robustness</b>, <a href="https://aclanthology.org/2026.findings-acl.1235/"><b>OSCR-Attack</b></a>, was accepted at <b>ACL 2026 Findings</b>.</li>
<li><b>2025.11</b>: <span class="news-authorship">[First author]</span> Our work on <b>retrieval and context selection</b>, <a href="https://arxiv.org/abs/2508.05909"><b>SPS</b></a>, was accepted at <b>AAAI 2026 (Oral)</b>.</li>
<li title="CODI: Compressing Chain-of-Thought into Continuous Space via Self-Distillation"><b>2025.08</b>: Our work on <b>efficient LLM reasoning</b> was accepted at <b>EMNLP 2025 Main</b>.</li>
<li title="Human Motion Video Generation: A Survey"><b>2025.07</b>: Our survey on <b>human motion video generation</b> was accepted by <b>IEEE TPAMI (2025)</b>.</li>
<li><b>2025.05</b>: <span class="news-authorship">[First author]</span> Our work on <b>open-domain question answering</b>, <a href="https://arxiv.org/abs/2503.01606"><b>EmbQA</b></a>, was accepted at <b>ACL 2025 Main</b>.</li>
<li><b>2024.10</b>: I started my PhD in the <b>NLP Group at King's College London</b>.</li>
<li><b>2024.06</b>: <span class="news-authorship">[First author]</span> Our work on <b>visual question generation</b>, <a href="https://aclanthology.org/2024.alvr-1.12/"><b>Causal and Temporal Inference in VQG</b></a>, was accepted at <b>ACL ALVR 2024</b>.</li>
<li><b>2024.02</b>: <span class="news-authorship">[Co-first author]</span> Our work on <b>efficient QA representations</b>, <a href="https://aclanthology.org/2024.lrec-main.490/"><b>EEE-QA</b></a>, was accepted at <b>LREC-COLING 2024</b>.</li>
<li><b>2023.12</b>: <span class="news-authorship">[Co-first author]</span> Our work on <b>efficient QA representations</b>, <b>EEE-QA</b>, was accepted at <b>AAAI 2024 Deployable AI</b>.</li>
</ul>
</div>

<span class="anchor" id="publications"></span>
<span class="anchor" id="-publications"></span>
<span class="anchor" id="-selected-publications"></span>

<h1 id="selected-publications">📚 Selected Publications</h1>

<p class="pub-note">
† Equal contribution. * Corresponding author.
Selected and representative works are shown below.
For a complete publication list, please visit my
<a href="https://scholar.google.com/citations?user=trDOsRsAAAAJ" target="_blank" rel="noopener noreferrer">
Google Scholar
</a>.
</p>

<div class="pub-filters">

  <button type="button" class="pub-filter active" data-filter="all" aria-pressed="true">
    All <span class="pub-count" data-count="all">0</span>
  </button>

  <button type="button" class="pub-filter" data-filter="memory" aria-pressed="false">
    Memory & Retrieval <span class="pub-count" data-count="memory">0</span>
  </button>

  <button type="button" class="pub-filter" data-filter="agent" aria-pressed="false">
    Agents & Evaluation <span class="pub-count" data-count="agent">0</span>
  </button>

  <button type="button" class="pub-filter" data-filter="reasoning" aria-pressed="false">
    Reasoning & Reliability <span class="pub-count" data-count="reasoning">0</span>
  </button>

  <button type="button" class="pub-filter" data-filter="multimodal" aria-pressed="false">
    Multimodal <span class="pub-count" data-count="multimodal">0</span>
  </button>

</div>

<!-- ========================================================= -->
<!-- xMemory -->
<!-- ========================================================= -->

<div class="paper-box pub-item leading-paper"
     data-category="memory agent">

<div class="paper-box-image">
<div>
<div class="badge">NeurIPS 2026</div>
<img src="images/xMemory_intro_ql.jpg"
     alt="xMemory">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation**](https://arxiv.org/abs/2602.02007)

**Zhanghao Hu**†, Qinglin Zhu†, Runcong Zhao, Di Liang, Hanqi Yan, Yulan He, Lin Gui

🔥 <span style="color: #d32f2f; font-weight: bold;">Featured on</span> [**X (47.5K views)**](https://x.com/dair_ai/status/2018765444702982395) <span style="color: #d32f2f; font-weight: bold;">and RedNote (28K views:</span> [**Post 1**](https://xhslink.cn/o/AnNLPGP0oI9), [**Post 2**](https://xhslink.cn/o/78rr8wrgNmQ)<span style="color: #d32f2f; font-weight: bold;">), and recommended by the</span> [**Alan Turing Institute's Chief Scientist**](https://www.linkedin.com/posts/jason-mcewen-57300029_artificialintelligence-machinelearning-agenticai-share-7448667194734899200-XkfJ/).

[![GitHub stars](https://img.shields.io/github/stars/HU-xiaobai/xMemory?style=social)](https://github.com/HU-xiaobai/xMemory)
[**Project**](https://zhanghao-xmemory.github.io/Academic-project-page-template/) /
[**Code**](https://github.com/HU-xiaobai/xMemory) /
[**Paper**](https://arxiv.org/abs/2602.02007)

A hierarchical agent-memory framework that decouples correlated interactions into semantic components and aggregates them for structure-aware retrieval beyond conventional top-k RAG.

<span class="featured-by">
  <span class="featured-label">Recommendation:</span>
  <a href="https://www.linkedin.com/posts/jason-mcewen-57300029_artificialintelligence-machinelearning-agenticai-activity-7448667198040141824-jL6S/"><strong>Alan Turing Institute</strong></a> ·
  <a href="https://venturebeat.com/orchestration/how-xmemory-cuts-token-costs-and-context-bloat-in-ai-agents"><strong>VentureBeat</strong></a> ·
  <a href="https://x.com/dair_ai/status/2018765444702982395"><strong>DAIR.AI</strong></a> ·
  <a href="https://www.getmaxim.ai/blog/xmemory-why-top-k-retrieval-breaks-for-agent-memory/"><strong>Maxim AI</strong></a> ·
  <a href="https://www.linkedin.com/posts/jason-mcewen-57300029_artificialintelligence-machinelearning-agenticai-activity-7448667198040141824-jL6S/"><strong>EmergentMind</strong></a>
</span>

</div>
</div>

<!-- ========================================================= -->
<!-- GroupAssistBench -->
<!-- ========================================================= -->

<div class="paper-box pub-item leading-paper"
     data-category="memory agent">

<div class="paper-box-image">
<div>
<div class="badge">arXiv 2026.11</div>
<img src="images/GroupAssisBenchmark_Intro.jpg"
     alt="GroupAssistBench"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**One Assistant, Many Memories: Benchmarking Real-World Group Assistance When Recall Is Not Enough**](https://arxiv.org/abs/2611.04867)

**Zhanghao Hu**†, Linhai Zhang†, Qian Zhao, Qi Zhu, Yuan Hua, Di Liang, Jiasheng Si, Xin Zhao, Yulan He, Zhumin Chen, Lin Gui

[**Paper**](https://arxiv.org/abs/2611.04867) /
[**HF Paper**](https://huggingface.co/papers/2611.04867) /
[**Code**](https://github.com/Tencent/GroupAssistBench) /
[**Dataset**](https://huggingface.co/datasets/tencent/GroupAssistBench) /
[**Project**](https://zhanghao-groupassisbench.github.io/Academic-project-page-template/)

A real-world group-memory benchmark showing that successful recall does not necessarily translate into effective assistance, especially when memories are distributed or conflicting.

</div>
</div>

<!-- ========================================================= -->
<!-- CoMateEval -->
<!-- ========================================================= -->

<div class="paper-box pub-item leading-paper"
     data-category="agent">

<div class="paper-box-image">
<div>
<div class="badge">ICLR 2027 Submission</div>
<img src="images/CoMateSim.png"
     alt="CoMateEval"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

**CoMateEval: Benchmarking LLMs Across Team Roles in Dynamic Multi-Party Collaboration**

Xianjie Wu†, **Zhanghao Hu**†, Tianle Gu†, Wuzhenghong Wen, Xiaohang Xu, Yuhui Wang, Yujia Chen, Naifu Liang, et al.

A benchmark for evaluating how well LLMs fulfil diverse team responsibilities across dynamic multi-party collaborative environments.

</div>
</div>

<!-- ========================================================= -->
<!-- SPS -->
<!-- ========================================================= -->

<div class="paper-box pub-item leading-paper"
     data-category="memory">

<div class="paper-box-image">
<div>
<div class="badge">AAAI 2026 Oral</div>
<img src="images/xcompress.png"
     alt="SPS"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**Beyond Perplexity: Let the Reader Select Retrieval Summaries via Spectrum Projection Score**](https://arxiv.org/abs/2508.05909)

**Zhanghao Hu**, Qinglin Zhu, Siya Qi, Yulan He, Hanqi Yan, Lin Gui

<span class="paper-highlight">
Oral 🌟 around 4% (900 / 23,680)
</span>
/
[**Project**](https://zhanghao-aaai2026-sps.github.io/AAAI2026-SPS/) /
[**Paper**](https://arxiv.org/abs/2508.05909) /
[**Code**](https://github.com/HU-xiaobai/xCompress/tree/main)

A reader-aware metric and inference-time retrieval controller for selecting summaries according to their alignment with downstream LLM representations.

</div>
</div>

<!-- ========================================================= -->
<!-- EmbQA -->
<!-- ========================================================= -->

<div class="paper-box pub-item leading-paper"
     data-category="memory">

<div class="paper-box-image">
<div>
<div class="badge">ACL 2025 Main</div>
<img src="images/EmbQA.jpg"
     alt="EmbQA"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**Beyond Prompting: An Efficient Embedding Framework for Open-Domain Question Answering**](https://arxiv.org/abs/2503.01606)

**Zhanghao Hu**, Hanqi Yan, Qinglin Zhu, Zhenyi Shen, Yulan He, Lin Gui

[**Project**](https://zhanghao-acl25-embqa.github.io/ACL2025-EmbQA/) /
[**Paper**](https://arxiv.org/abs/2503.01606)

An embedding-level framework for refining retrieval and diversifying answer generation without relying on additional prompting.

</div>
</div>

<!-- ========================================================= -->
<!-- EEE-QA -->
<!-- ========================================================= -->

<div class="paper-box pub-item leading-paper"
     data-category="memory">

<div class="paper-box-image">
<div>
<div class="badge">LREC-COLING 2024</div>
<img src="images/eee-qa.png"
     alt="EEE-QA"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**EEE-QA: Exploring Effective and Efficient Question-Answer Representations**](https://aclanthology.org/2024.lrec-main.490/)

**Zhanghao Hu**†, Yijun Yang†, Junjie Xu†, Yifu Qiu, Pinzhen Chen

[**Paper**](https://aclanthology.org/2024.lrec-main.490/)

Studies effective and memory-efficient question-answer representations while maintaining competitive QA performance.

</div>
</div>

<!-- ========================================================= -->
<!-- CODI -->
<!-- ========================================================= -->

<div class="paper-box pub-item extra-pub"
     data-category="reasoning">

<div class="paper-box-image">
<div>
<div class="badge">EMNLP 2025 Main</div>
<img src="images/codi.png"
     alt="CODI"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**CODI: Compressing Chain-of-Thought into Continuous Space via Self-Distillation**](https://arxiv.org/abs/2502.21074)

Zhenyi Shen, Hanqi Yan, Linhai Zhang, **Zhanghao Hu**, Yali Du, Yulan He

[**Paper**](https://arxiv.org/abs/2502.21074)

Compresses explicit chain-of-thought reasoning into continuous latent representations through self-distillation.

</div>
</div>

<!-- ========================================================= -->
<!-- OSCR-Attack -->
<!-- ========================================================= -->

<div class="paper-box pub-item extra-pub"
     data-category="reasoning">

<div class="paper-box-image">
<div>
<div class="badge">ACL 2026 Findings</div>
<img src="images/oscr_attack.png"
     alt="OSCR-Attack"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**OSCR-Attack: One-Shot Character Level Attacks through Self-Optimizing Continuous Relaxation**](https://aclanthology.org/2026.findings-acl.1235/)

Lingyi Kong†, Zhuo Liu†, **Zhanghao Hu**†, Qilong Qiu, Yutao Yang, Jingjing Xue, Zheng Wang, Lin Gui, Feiping Nie

[**Paper**](https://aclanthology.org/2026.findings-acl.1235/)

An efficient character-level adversarial attack that transforms discrete perturbation choices into continuous optimisation for one-shot attacks on LLMs.

</div>
</div>

<!-- ========================================================= -->
<!-- ICML 2026 Hallucination -->
<!-- ========================================================= -->

<div class="paper-box pub-item extra-pub"
     data-category="reasoning">

<div class="paper-box-image">
<div>
<div class="badge">ICML 2026</div>
<img src="images/siya_main.png"
     alt="Contextual Hallucination Detection"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**Detecting Contextual Hallucinations in Large Language Models with Frequency-Aware Attention**](https://proceedings.mlr.press/v306/qi26d.html)

Siya Qi, Yudong Chen, Runcong Zhao, Qinglin Zhu, **Zhanghao Hu**, Wei Liu, Yulan He, Zheng Yuan, Lin Gui

[**Paper**](https://proceedings.mlr.press/v306/qi26d.html)

Detects contextual hallucinations through frequency-aware attention features that capture fragmented and unstable grounding during generation.

</div>
</div>

<!-- ========================================================= -->
<!-- Human Motion Video Generation -->
<!-- ========================================================= -->

<div class="paper-box pub-item extra-pub"
     data-category="multimodal">

<div class="paper-box-image">
<div>
<div class="badge">TPAMI 2025</div>
<img src="images/dance_motion.png"
     alt="Human Motion Video Generation"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**Human Motion Video Generation: A Survey**](https://www.techrxiv.org/doi/full/10.36227/techrxiv.172793202.22697340)

Haiwei Xue, Xiangyang Luo, **Zhanghao Hu**, Xin Zhang, Xunzhi Xiang, Yuqin Dai, et al.

[**Paper**](https://www.techrxiv.org/doi/full/10.36227/techrxiv.172793202.22697340)

A comprehensive taxonomy and survey of human-motion video generation covering the full generation pipeline and major task settings.

</div>
</div>

<!-- ========================================================= -->
<!-- Visual Question Generation -->
<!-- ========================================================= -->

<div class="paper-box pub-item extra-pub"
     data-category="multimodal">

<div class="paper-box-image">
<div>
<div class="badge">ACL ALVR 2024</div>
<img src="images/video_causal.png"
     alt="Visual Question Generation"
     width="100%">
</div>
</div>

<div class="paper-box-text" markdown="1">

[**Causal and Temporal Inference in Visual Question Generation by Utilizing Pre-trained Models**](https://aclanthology.org/2024.alvr-1.12/)

**Zhanghao Hu**, Frank Keller

[**Paper**](https://aclanthology.org/2024.alvr-1.12/)

Uses pretrained vision-language representations to generate questions requiring causal and temporal inference over videos.

</div>
</div>

<div class="show-more-container">
  <button type="button" id="show-more-pubs" class="show-more-pubs" aria-expanded="false">
    Show more publications
  </button>
</div>

<!-- Preserve the former Educations navigation targets. -->
<span class="anchor" id="educations"></span>
<span class="anchor" id="-educations"></span>

<h1 id="education">📖 Education</h1>

- *2024.10–Present*, **PhD in Computer Science**, King's College London. Supervisors: [Dr. Lin Gui](https://sites.google.com/view/lin-gui/about-me) and [Prof. Yulan He](https://sites.google.com/view/yulanhe).

- *2022.09–2023.11*, **MSc in Artificial Intelligence**, University of Edinburgh. Distinction, ranked top ~10%. Supervisor: [Prof. Frank Keller](https://homepages.inf.ed.ac.uk/keller/).

- *2020.09–2022.05*, **Bachelor in Electronics and Electrical Engineering**, University of Edinburgh. First-Class Honours, ranked top ~10%. Supervisor: [Dr. Jiabin Jia](https://eng.ed.ac.uk/about/people/dr-jiabin-jia).

- *2018.09–2020.06*, **Bachelor in Electrical Engineering and Its Automation**, North China Electric Power University (NCEPU). Ranked top ~15%.

<span class="anchor" id="mentee"></span>
<span class="anchor" id="-mentee"></span>

<h1 id="mentoring">🌱 Mentoring</h1>

- **LLM Safety**
    - Lingyi Kong (LLM Security and Attack)
- **Multimodal Alignment**
    - Zipeng Zhu (Image Editing)

<span class="anchor" id="-invited-talks"></span>

<h1 id="invited-talks">💬 Invited Talks</h1>

- 02/2026. <strong> Queen Mary University of London, NLP Group </strong>

<h1 id="professional-service">Professional Service</h1>

  - Volunteer:
    - AAAI 2026
  - Reviewers:
    - NLP: EMNLP 2025, ACL 2026, EMNLP 2026
    - AI/ML: AAAI 2026, ICML 2026, NeurIPS 2026, ICLR 2026, ICLR 2027

<span class="anchor" id="-honors-and-awards"></span>

<h1 id="honors-and-awards">🎖 Honors and Awards</h1>

- *2023.01* IBM Shortlist for Best Project in Machine Learning Practical Course, Ranked 5/103.

- *2022.06* Outstanding Graduate Award, NCEPU

- *2022.05* £3000 Scholarship, University of Edinburgh, For Excellent 2+2 International Students

- *2021.05* £2500 Scholarship, University of Edinburgh, For Excellent 2+2 International Students

- *2020.10* Third Prize Academic Scholarship, NCEPU, Awarded to top 10% of students

- *2019.10* Second Prize Academic Scholarship, NCEPU, Awarded to top 5% of students

<span class="anchor" id="-visitor-analytics"></span>

<h1 id="visitor-analytics">🌍 Visitor Analytics</h1>

<div class="visitor-dashboard">

  <div class="umami-wrapper">
    <iframe
      src="https://cloud.umami.is/share/uk17RfRiaVszncZk"
      class="umami-chart"
      loading="lazy"
      title="Visitor Trends">
    </iframe>
  </div>

</div>

<style>
/* Section links and profile */
h1[id] { scroll-margin-top: 80px; }
.profile-links {
  display: flex; flex-wrap: wrap; align-items: center; gap: 5px 8px;
  margin: 16px 0 24px; line-height: 2; font-size: 14px;
}
.profile-links a { display: inline-flex; align-items: center; gap: 5px; white-space: nowrap; }
.profile-links img { width: auto; max-width: 145px; max-height: 20px; vertical-align: middle; }
.profile-link-separator { color: #8a929b; }

/* Industry experience */
.experience-list { margin: 14px 0 26px; }
.experience-card {
  margin: 0 0 14px; padding: 17px 20px;
  border: 1px solid #e1e6ec; border-left: 4px solid #a9b5c4;
  border-radius: 10px; background: #fff;
}
.experience-card.experience-current { border-left-color: #527bbd; background: #f8fbff; }
.experience-header { display: flex; justify-content: space-between; align-items: flex-start; gap: 12px; }
.experience-company {
  display: flex; flex-wrap: wrap; align-items: center; gap: 8px;
  margin: 0 !important; padding: 0 !important; border: 0 !important;
  font-size: 1.05em; line-height: 1.45;
}
.experience-company a { color: inherit; text-decoration: none; }
.experience-company a:hover { color: #527bbd; text-decoration: underline; }
.experience-role { margin: 4px 0 0 !important; color: #46515e; font-size: 0.92em; font-weight: 600; }
.experience-date { padding-top: 3px; color: #687383; font-size: 0.82em; white-space: nowrap; }
.experience-tag {
  display: inline-block; padding: 2px 8px; border-radius: 12px;
  background: #eaf0f8; color: #426392; font-size: 0.65em; font-weight: 600; line-height: 1.5;
}
.experience-focus { margin: 9px 0 6px !important; color: #687383; font-size: 0.83em; }
.experience-card ul { margin: 6px 0 0 !important; padding-left: 20px; }
.experience-card li { margin-bottom: 5px; font-size: 0.9em; line-height: 1.55; }
.experience-card li:last-child { margin-bottom: 0; }
.experience-links { margin: 9px 0 0 !important; font-size: 0.85em; font-weight: 600; }
.news-list { max-height: 250px; overflow-y: auto; padding-right: 10px; }
.news-authorship { color: #426392; font-size: 0.88em; font-weight: 600; white-space: nowrap; }

/* Publication introduction and filters */
.pub-note { margin-top: -5px; margin-bottom: 18px; font-size: 0.9em; color: #666; }
.pub-filters { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin: 12px 0 26px; }
.pub-filter {
  display: inline-flex; align-items: center; gap: 7px; padding: 6px 12px;
  border: 1px solid #dfe3e8; border-radius: 18px; background: #f6f8fa; color: #444;
  font-family: inherit; font-size: 0.86em; font-weight: 500; cursor: pointer;
  transition: background 0.18s ease, border-color 0.18s ease, color 0.18s ease, transform 0.18s ease, box-shadow 0.18s ease;
}
.pub-filter:hover { background: #fff; border-color: #b8c0c8; transform: translateY(-1px); box-shadow: 0 2px 7px rgba(0, 0, 0, 0.06); }
.pub-filter.active { background: #24292f; border-color: #24292f; color: #fff; box-shadow: 0 2px 7px rgba(0, 0, 0, 0.12); }
.pub-filter:focus-visible, .show-more-pubs:focus-visible { outline: 2px solid #527bbd; outline-offset: 3px; }
.pub-count {
  display: inline-flex; align-items: center; justify-content: center;
  min-width: 19px; height: 19px; padding: 0 5px; border-radius: 10px;
  background: rgba(0, 0, 0, 0.08); font-size: 0.76em; font-weight: 600; line-height: 1;
}
.pub-filter.active .pub-count { background: rgba(255, 255, 255, 0.2); color: #fff; }

/* Publication cards */
.paper-box.pub-item {
  display: flex; align-items: center; margin: 0 0 12px; padding: 10px 12px;
  border: 1px solid #e7e9ec; border-radius: 9px; background: #fff;
}
.paper-box.leading-paper { border-left: 3px solid #777f89; }
.paper-box-image {
  position: relative; flex: 0 0 54%; max-width: 560px; margin-right: 16px;
  display: flex; align-items: flex-start; justify-content: center;
}
.paper-box-image > div { position: relative; width: 100%; }
.paper-box-image img { display: block; width: 100%; height: auto; object-fit: contain; border-radius: 5px; }
.paper-box-image .badge {
  position: absolute; top: 6px; left: 6px; z-index: 10; padding: 4px 9px;
  border-radius: 4px; background: #527bbd; color: #fff;
  font-size: 0.76em; font-weight: 600; line-height: 1.2; white-space: nowrap;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.15);
}
.paper-box-text { flex: 1; min-width: 0; }
.paper-box-text > p:first-child { margin-top: 0; }
.paper-box-text p { margin-top: 4px; margin-bottom: 4px; line-height: 1.4; }
.paper-highlight { color: #d73a49; font-weight: 600; }
.featured-by { display: block; margin-top: 5px; font-size: 0.82em; line-height: 1.3; white-space: normal; }
.featured-label { color: #d73a49; font-weight: 600; margin-right: 3px; }

/* Publication expansion */
.show-more-container { display: flex; justify-content: center; margin: 10px 0 30px; }
.show-more-pubs {
  padding: 7px 17px; border: 1px solid #d0d7de; border-radius: 18px;
  background: #fff; color: #444; font-family: inherit; font-size: 0.86em;
  cursor: pointer; transition: background 0.18s ease, box-shadow 0.18s ease;
}
.show-more-pubs:hover { background: #f6f8fa; box-shadow: 0 2px 7px rgba(0, 0, 0, 0.06); }
@keyframes pubFadeIn {
  from { opacity: 0; transform: translateY(4px); }
  to { opacity: 1; transform: translateY(0); }
}
.pub-visible { animation: pubFadeIn 0.22s ease; }

/* Visitor analytics */
.visitor-dashboard { width: 100%; margin: 22px auto 10px; }
.umami-wrapper { width: 100%; height: 285px; overflow: hidden; border: 1px solid #e7e9ec; border-radius: 10px; background: #fff; }
.umami-chart { display: block; width: 125%; height: 355px; border: 0; transform: scale(0.8); transform-origin: top left; }

/* Mobile */
@media (max-width: 700px) {
  .profile-links { gap: 4px 7px; font-size: 13px; }
  .experience-card { padding: 14px; }
  .experience-header { flex-direction: column; gap: 5px; }
  .experience-date { padding-top: 0; }
  .experience-focus { line-height: 1.5; }
  .pub-filters { gap: 6px; }
  .pub-filter { padding: 5px 9px; font-size: 0.78em; }
  .paper-box.pub-item { flex-direction: column; padding: 13px; }
  .paper-box-image { flex: none; width: 100%; max-width: 100%; margin-right: 0; margin-bottom: 15px; }
  .paper-box-image img { width: 100%; height: auto; max-height: none; }
  .umami-wrapper { height: 260px; }
  .umami-chart { width: 117.65%; height: 305px; transform: scale(0.85); }
}
@media (prefers-reduced-motion: reduce) {
  .pub-visible { animation: none; }
  .pub-filter, .show-more-pubs { transition: none; }
}
</style>

<script>
(function () {
  function initialisePublications() {
    const filters = document.querySelectorAll('.pub-filter');
    const papers = document.querySelectorAll('.pub-item');
    const showMoreButton = document.getElementById('show-more-pubs');
    const counts = { all: papers.length, memory: 0, agent: 0, reasoning: 0, multimodal: 0 };
    let currentFilter = 'all';
    let expanded = false;

    function categoriesOf(paper) {
      return (paper.dataset.category || '').split(/\s+/).filter(Boolean);
    }

    papers.forEach(function (paper) {
      categoriesOf(paper).forEach(function (category) {
        if (Object.prototype.hasOwnProperty.call(counts, category)) {
          counts[category]++;
        }
      });
    });

    Object.entries(counts).forEach(function (entry) {
      const element = document.querySelector('.pub-count[data-count="' + entry[0] + '"]');
      if (element) element.textContent = entry[1];
    });

    function updatePublications() {
      papers.forEach(function (paper) {
        const matches = currentFilter === 'all' || categoriesOf(paper).includes(currentFilter);
        const isExtra = paper.classList.contains('extra-pub');
        const shouldShow = matches && (currentFilter !== 'all' || !isExtra || expanded);
        paper.style.display = shouldShow ? 'flex' : 'none';
        paper.classList.remove('pub-visible');
        if (shouldShow) {
          void paper.offsetWidth;
          paper.classList.add('pub-visible');
        }
      });
      if (showMoreButton) {
        showMoreButton.style.display = currentFilter === 'all' ? 'inline-flex' : 'none';
        showMoreButton.textContent = expanded ? 'Show fewer publications' : 'Show more publications';
        showMoreButton.setAttribute('aria-expanded', String(expanded));
      }
    }

    filters.forEach(function (button) {
      button.addEventListener('click', function () {
        filters.forEach(function (filter) {
          filter.classList.remove('active');
          filter.setAttribute('aria-pressed', 'false');
        });
        button.classList.add('active');
        button.setAttribute('aria-pressed', 'true');
        currentFilter = button.dataset.filter;
        updatePublications();
      });
    });

    if (showMoreButton) {
      showMoreButton.addEventListener('click', function () {
        expanded = !expanded;
        updatePublications();
      });
    }
    updatePublications();
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initialisePublications);
  } else {
    initialisePublications();
  }
})();
</script>
