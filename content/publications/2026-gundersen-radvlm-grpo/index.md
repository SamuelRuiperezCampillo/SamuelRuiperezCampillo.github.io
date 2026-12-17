---
title: "RadVLM-GRPO: Enhancing Chest X-ray Report Generation and Visual Grounding via Reinforcement Learning"
authors:
- "B. Gundersen"
- "N. Deperrois"
- "me"
- "T. M. Sutter"
- "J. E. Vogt"
- "M. Moor"
- "F. Nooralahzadeh"
- "M. Krauthammer"
date: "2026-04-03T00:00:00Z"
publishDate: "2026-04-03T00:00:00Z"
publication_types: ["paper-conference"]
publication: "*Medical Imaging with Deep Learning (MIDL)*, Proceedings of Machine Learning Research, vol. 315, pp. 1935–1968"
cv_section: conference
cv_label: "MIDL 2026"
abstract: |-
  Recent advances in vision-language models (VLMs) have improved Chest X-ray (CXR) interpretation in multiple aspects. However, many medical VLMs rely solely on supervised fine-tuning (SFT), which optimizes next-token prediction without evaluating answer quality. In contrast, reinforcement learning (RL) can incorporate task-specific feedback, and its combination with explicit intermediate reasoning ("thinking") has demonstrated substantial gains on verifiable math and coding tasks. To investigate the effects of RL and thinking in a CXR VLM, we perform large-scale SFT on CXR data to build an updated RadVLM based on Qwen3-VL, followed by a cold-start SFT stage that equips the model with basic thinking ability. We then apply Group Relative Policy Optimization (GRPO) with clinically grounded, task-specific rewards for report generation and visual grounding, and run matched RL experiments on both domain-specific and general-domain Qwen3-VL variants, with and without thinking. Across these settings, we find that while strong SFT remains crucial for high base performance, RL provides additional gains on both tasks, whereas explicit thinking does not appear to further improve results. Under a unified evaluation pipeline, the RL-optimized RadVLM models outperform their baseline counterparts and reach state-of-the-art performance on both report generation and grounding, highlighting clinically aligned RL as a powerful complement to SFT for medical VLMs.
tags:
- "Vision-Language Models"
- "Radiology"
- "Reinforcement Learning"
featured: false
links:
- name: "PMLR"
  url: "https://proceedings.mlr.press/v315/gundersen26a.html"
---
