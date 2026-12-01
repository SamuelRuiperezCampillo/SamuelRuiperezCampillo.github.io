---
title: "Differentiable Inverse Rendering Recovers Intrinsic Properties from Intravascular Optical Coherence Tomography"
authors:
- "A. Manicka"
- "K. Kadry"
- "S. Ruiz-Lopera"
- "M. Alsharqi"
- "S. Arji"
- "me"
- "N. Uribe-Patarroyo"
- "B. E. Bouma"
- "F. Nezami"
- "E. R. Edelman"
date: "2026-11-09T00:00:00Z"
publishDate: "2026-11-09T00:00:00Z"
publication_types: ["article-journal"]
publication: "*Communications Engineering* (in press)"
abstract: |-
  Medical images encode intrinsic tissue properties that indicate disease progression, yet these properties remain entangled with the system-dependent physics of image formation. Differentiable inverse rendering asks whether they are recoverable by inverting the imaging system's forward physics rather than through post-hoc correction. We address this in optical coherence tomography (OCT), focusing on the optical attenuation coefficient, a per-pixel marker of pathology and cellular composition. Conventional recovery relies on closed-form inversions limited to simplified light-tissue models, or learned methods coupled to specific imaging configurations. We instead recover per-pixel attenuation from a single OCT image by gradient descent through a differentiable physics-based forward model. We verified the method against analytical solutions, validated it on five in vitro phantoms, and applied it without modification to 29,269 clinical intravascular OCT images from 128 patients. The inversion needs no training data or segmentations and is portable across platforms and retrospective archives. Replacing the forward model or recovering another optical parameter leaves the optimization procedure unchanged. We demonstrate per-pixel recovery is tractable because gradient information scales to this high-dimensional problem, where gradient-free methods become intractable. Our work supports quantitative tissue characterization from OCT images and provides a framework for extension across imaging modalities and organ systems.
tags:
- "Medical Imaging"
- "Cardiac Imaging"
- "Optical Coherence Tomography"
featured: false
links:
- name: "arXiv"
  url: "https://arxiv.org/abs/2611.12686"
hugoblox:
  ids:
    doi: "10.48550/arXiv.2611.12686"
    arxiv: "2611.12686"
---
