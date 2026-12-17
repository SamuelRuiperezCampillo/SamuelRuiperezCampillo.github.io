---
title: "Revisiting Automatic Data Curation for Vision Foundation Models in Digital Pathology"
authors:
- "B. Chen"
- "C. Vincent-Cuaz"
- "L. A. Schoenpflug"
- "M. Madeira"
- "L. Fournier"
- "V. Subramanian"
- "S. Andani"
- "me"
- "J. E. Vogt"
- "R. Luisier"
- "D. Thanou"
- "V. H. Koelzer"
- "P. Frossard"
- "G. Campanella"
- "G. Rätsch"
date: "2025-09-01T00:00:00Z"
publishDate: "2025-09-01T00:00:00Z"
publication_types: ["paper-conference"]
publication: "*International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI)*"
cv_section: conference
cv_label: "MICCAI 2025"
abstract: |-
  Vision foundation models (FMs) are accelerating the development of digital pathology algorithms and transforming biomedical research. These models learn, in a self-supervised manner, to represent histological features in highly heterogeneous tiles extracted from whole-slide images (WSIs) of real-world patient samples. The performance of these FMs is significantly influenced by the size, diversity, and balance of the pre-training data. However, data selection has been primarily guided by expert knowledge at the WSI level, focusing on factors such as disease classification and tissue types, while largely overlooking the granular details available at the tile level. In this paper, we investigate the potential of unsupervised automatic data curation at the tile-level, taking into account 350 million tiles. Specifically, we apply hierarchical clustering trees to pre-extracted tile embeddings, allowing us to sample balanced datasets uniformly across the embedding space of the pretrained FM. We further identify these datasets are subject to a trade-off between size and balance, potentially compromising the quality of representations learned by FMs, and propose tailored batch sampling strategies to mitigate this effect. We demonstrate the effectiveness of our method through improved performance on a diverse range of clinically relevant downstream tasks.
summary: "Among the top 9% of all submitted papers."
tags:
- "Foundation Models"
- "Digital Pathology"
- "Data Curation"
featured: false
hugoblox:
  ids:
    doi: "10.48550/arXiv.2503.18709"
    arxiv: "2503.18709"
---
