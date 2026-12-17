---
title: "Geometry-Aware Cardiac MRI Representation Learning with Equivariant Neural Fields"
authors:
- "J. L. Wiers"
- "D. R. Wessels"
- "L. P. A. Arts"
- "me"
- "M. Z. H. Kolk"
- "F. V. Y. Tjong"
- "E. J. Bekkers"
date: "2026-04-02T00:00:00Z"
publishDate: "2026-04-02T00:00:00Z"
publication_types: ["paper-conference"]
publication: "*Medical Imaging with Deep Learning (MIDL)*, Proceedings of Machine Learning Research, vol. 315, pp. 3641–3658"
cv_section: conference
cv_label: "MIDL 2026"
abstract: |-
  Cardiac MRI encodes detailed geometric information, but standard deep learning models rely on grid-based encoders that emphasize texture rather than structure. Neural fields offer a continuous alternative, yet Conditional Neural Fields (CNFs) compress each subject into a single global latent, discarding spatial organization. We evaluate Equivariant Neural Fields (ENFs) for cardiac MRI, which replace the global latent with a geometry-aware latent point cloud. ENFs achieve competitive reconstruction quality with far fewer decoder parameters and produce latents that are local, anatomically meaningful, and robust to geometric transformations. For downstream prediction tasks, ENF latents perform competitively with ResNet50 and global CNF latents across several clinical endpoints. These results position ENFs as a compact, interpretable, and geometry-aware alternative for cardiac MRI representation learning.
summary: "Oral presentation; among the top 8% of all submitted papers."
tags:
- "Neural Fields"
- "Cardiac MRI"
- "Representation Learning"
featured: false
links:
- name: "PMLR"
  url: "https://proceedings.mlr.press/v315/wiers26a.html"
---
