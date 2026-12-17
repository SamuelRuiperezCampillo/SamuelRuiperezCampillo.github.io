---
title: "Cyclostationary Phase Conditioning for Medical Time Series Diffusion"
authors:
- "me"
- "M. Copetti"
- "J. da Silva Gonçalves"
- "S. Laguna"
- "T. Hofmann"
- "J. E. Vogt"
author_notes:
- "Equal contribution"
- "Equal contribution"
- "Equal contribution"
- ""
- ""
- ""
date: "2027-01-01T00:00:00Z"
publishDate: "2026-09-28T00:00:00Z"
publication_types: ["paper-conference"]
publication: "*International Conference on Learning Representations (ICLR)*"
cv_section: conference
cv_label: "ICLR 2027"
abstract: |-
  Many physiological time series, such as cardiac and brain recordings, exhibit cyclostationarity: their statistics vary periodically with an underlying cycle phase. Corruption from motion, poor contact, and physiological interference obscures morphology needed for diagnosis, making signal restoration essential. Existing diffusion approaches condition on corrupted observations alone and must learn cyclic structure implicitly. We instead propose two inductive biases which encode cyclostationarity: a shift-covariant wavelet representation and dense per-sample phase conditioning inferred from the corrupted input. We further introduce a training-free cyclostationarity index that quantifies phase structure and predicts when phase conditioning will help. Finally, we propose antithetic coupling of reverse trajectories to reduce sampling variance while achieving comparable performance with fivefold fewer network evaluations. Across modalities, our results show that explicitly encoding measurable cyclic structure improves physiological time-series restoration.
summary: "Accepted at ICLR 2027 (main conference track)."
tags:
- "Generative Models"
- "Signal Processing"
- "Time Series"
featured: true
links:
- name: "arXiv"
  url: "https://arxiv.org/abs/2609.34965"
hugoblox:
  ids:
    doi: "10.48550/arXiv.2609.34965"
    arxiv: "2609.34965"
---
