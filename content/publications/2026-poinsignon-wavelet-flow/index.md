---
title: "Wavelet Flow Matching for Time Series"
authors:
- "L. Poinsignon"
- "J. da Silva Gonçalves"
- "me"
- "J. E. Vogt"
author_notes:
- "Equal contribution"
- "Equal contribution"
- "Equal contribution"
- ""
date: "2026-09-30T00:00:00Z"
publishDate: "2026-09-30T00:00:00Z"
publication_types: ["preprint"]
publication: ""
abstract: |-
  Synthetic time series are increasingly used for data augmentation, privacy-preserving data sharing, and downstream model development, yet faithfully reproducing both multi-scale temporal structure and cross-channel dependencies remains challenging. We study multivariate time-series generation through flow matching in the wavelet domain. By operating on multilevel discrete wavelet coefficients rather than directly in the time domain, the model represents coarse structure and progressively finer details at separate scales. Their naturally different variances further induce an implicit coarse-to-fine generative process without requiring an explicit multi-scale schedule. Since the transform acts independently on each channel, we pair it with a channel-token transformer whose attention directly models cross-channel dependencies. Across seven benchmark datasets and four sequence lengths, our method is best or tied on a majority of dataset-metric combinations, with the largest and most consistent improvements in Context-FID and discriminative score.
summary: "Under review."
tags:
- "Generative Models"
- "Time Series"
- "Machine Learning"
featured: true
links:
- name: "arXiv"
  url: "https://arxiv.org/abs/2609.39374"
hugoblox:
  ids:
    doi: "10.48550/arXiv.2609.39374"
    arxiv: "2609.39374"
---
