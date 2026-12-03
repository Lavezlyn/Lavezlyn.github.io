---
layout: about
title: about
permalink: /

profile:
  align: left
  image: prof_pic.png
  image_circular: true

selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I am a partner at [Physis](https://physis.inc/), a world model startup building general-purpose foundation models for physical intelligence. I work on training foundation models that learn physical dynamics and predict the consequences of actions. My research spans **world models** and **trustworthy multimodal AI**.

I am a senior undergraduate in Artificial Intelligence at [Yuanpei College](https://yuanpei.pku.edu.cn/), [Peking University](https://www.pku.edu.cn/), advised by [Prof. Yaodong Yang](https://www.yangyaodong.com/) in the [PKU Alignment Group](https://github.com/PKU-Alignment). I am a recipient of the **SenseTime Scholarship** (30 recipients nationwide) and a **Yuanpei Young Scholar** (10 selected annually). My research has been supported by the **Beijing Natural Science Foundation’s QiYan program**.

## News

- _2026.11_ &nbsp; Physis published its [pretraining report for Physis-1.0](https://physis.inc/blog/article-c0c5ae6c).
- _2026.10_ &nbsp; Physis released [PhysisServe](https://physis.inc/#blog/physisserve), an open-source inference framework for autoregressive denoising models.
- _2026.08_ &nbsp; Received the **SenseTime Scholarship** (30 recipients nationwide).
- _2026.07_ &nbsp; Peking University and Physis opened a [joint world model research lab](https://news.pku.edu.cn/info/2921/2624391.htm).
- _2026.06_ &nbsp; Physis raised [over US$100M in its Seed++ round](https://www.36kr.com/p/3826129009234824).
- _2026.06_ &nbsp; Physis introduced [Physis-v0.1](https://physis.inc/#news/baai-conference) at the BAAI Conference.
- _2026.05_ &nbsp; Our [Debate with Images](https://mm-deception.github.io/) paper was accepted to **ICML 2026**.
- _2026.04_ &nbsp; Our [TruthfulVQA](https://truthfulvqa.github.io/) paper was accepted to **ACL 2026**.
- _2025.11_ &nbsp; Our survey, [AI Deception: Risks, Dynamics, and Controls](https://arxiv.org/abs/2511.22619), is now available.
- _2025.09_ &nbsp; Released [Debate with Images](https://mm-deception.github.io/) and MM-DeceptionBench for studying deception in multimodal models.
- _2025.06_ &nbsp; PKU Alignment released [Eval-Anything](https://github.com/PKU-Alignment/eval-anything), a framework for multimodal evaluation.
- _2025.05_ &nbsp; Received research funding through the Beijing Natural Science Foundation’s **QiYan program**.

## Physis

<article class="company-release">
<div class="release-heading"><h3><a href="https://physis.inc/blog/article-c0c5ae6c">Learning Real-World Dynamics for General Physical Intelligence</a></h3><time datetime="2026-11-26">2026.11</time></div>
<p>The report describes how Physis organizes 1.2 million hours of video, robot demonstrations, and simulation data for pretraining. The model learns to predict how a scene changes in response to an action.</p>
<div class="release-links"><a href="https://physis.inc/blog/article-c0c5ae6c">technical report</a></div>
</article>

<article class="company-release">
<div class="release-heading"><h3><a href="https://physis.inc/#blog/physisserve">PhysisServe</a></h3><time datetime="2026-10">2026.10</time></div>
<p>An open-source inference framework developed by the Physis Infra team, with pipelining across denoising steps and Transformer blocks.</p>
<div class="release-links"><a href="https://physis.inc/#blog/physisserve">technical report</a><span aria-hidden="true">/</span><a href="https://github.com/Physis-AI/PhysisServe">code</a></div>
</article>

<article class="company-release">
<div class="release-heading"><h3><a href="https://physis.inc/#news/baai-conference">Physis-v0.1</a></h3><time datetime="2026-06">2026.06</time></div>
<p>Physis’s world foundation model for learning physical dynamics and predicting state transitions conditioned on actions.</p>
<div class="release-links"><a href="https://physis.inc/#news/baai-conference">announcement</a></div>
</article>

## Selected Publications

<div class="publications">
{% bibliography --query @*[selected=true] %}
</div>

<details class="more-papers">
<summary>More publications</summary>
<div class="publications">
{% bibliography --query @*[selected=false] %}
</div>
</details>

## Selected Honors

- _2026_ &nbsp; <strong class="distinction">SenseTime Scholarship</strong> · 30 recipients nationwide
- _2025_ &nbsp; **Yuanpei Young Scholar**, Peking University · 10 selected annually
- _2025_ &nbsp; **QiYan Undergraduate Research Grant**, Beijing Natural Science Foundation · Sole recipient among PKU’s _Artificial Intelligence_ majors, 2023 cohort
- _2023_ &nbsp; <strong class="distinction">1st in Fujian Province</strong>, National College Entrance Examination (Physics Track)

## Experience

<div class="experience-item">
<div class="experience-heading"><h3><a href="https://physis.inc/">Physis</a><span> · Partner</span></h3><time>2026.02 – Present</time></div>
</div>

<div class="experience-item">
<div class="experience-heading"><h3>PKU Alignment Group<span> · Researcher</span></h3><time>2024.12 – 2026.01</time></div>
<p>Core contributor and maintainer of <a href="https://github.com/PKU-Alignment/align-anything">Align-Anything</a>, a multimodal post-training framework, and <a href="https://github.com/PKU-Alignment/eval-anything">Eval-Anything</a>, a multimodal evaluation harness.</p>
</div>

<div class="experience-item">
<div class="experience-heading"><h3>HKGAI / HKUST<span> · Researcher</span></h3><time>2024.12 – 2025.03</time></div>
<p>Contributed to training <a href="https://arxiv.org/abs/2507.11502">HKGAI-V1</a>, a multilingual large language model tailored to Hong Kong, and received a letter of acknowledgement from the Hong Kong Generative AI R&D Center.</p>
</div>

<div class="experience-item education-entry">
<div class="experience-heading"><h3>Peking University<span> · Undergraduate</span></h3><time>2023 – Present</time></div>
<p>Artificial Intelligence, Yuanpei College.</p>
</div>
