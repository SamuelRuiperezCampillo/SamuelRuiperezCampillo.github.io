---
title: ''
summary: ''
date: 2026-05-13
type: landing

sections:
  - block: resume-biography-3
    id: hero
    content:
      username: me
      text: ''
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: 'About'
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: false
      name:
        size: sm
      avatar:
        size: small
        shape: circle
      date_format: '2006'

  - block: markdown
    id: news
    content:
      title: ''
      text: |
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl"><h2 class="bbloxh2 hb-section-title text-3xl font-bold tracking-tight">News</h2></div>
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl py-2">
          <ol class="space-y-3 list-none p-0">
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums w-20 shrink-0">Dec 2026</span>
              <div class="flex-1 leading-snug"><a href="https://arxiv.org/abs/2609.34965" target="_blank" rel="noopener" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">Cyclostationary phase conditioning</a> accepted at the main conference track of ICLR 2027, building on our <a href="https://neurips.cc/virtual/2026/loc/paris/176869" target="_blank" rel="noopener" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">spotlight presentation</a> at the 2nd Workshop on Principles of Generative Modeling (PriGM) at NeurIPS 2026 in Paris.</div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums w-20 shrink-0">Dec 2026</span>
              <div class="flex-1 leading-snug">Two workshop papers at NeurIPS 2026 in Paris: <a href="/events/2026-neurips-prigm-latent-cycle-phase/" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">latent cycle phase for conditional diffusion</a> and <a href="/events/2026-neurips-ts-limits-structure-as-context/" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">probabilistic diffusion for time-series restoration</a>.</div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums w-20 shrink-0">Oct 2026</span>
              <div class="flex-1 leading-snug"><a href="/awards/" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">Top Reviewer Distinction</a> at NeurIPS 2026.</div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums w-20 shrink-0">Oct 2026</span>
              <div class="flex-1 leading-snug">Invited talk at the <a href="/events/2026-oxford-imperial-generative-multimodal/" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">University of Oxford and Imperial College London</a> on generative modelling, representation learning, and multimodal fusion in medicine.</div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums w-20 shrink-0">Sep 2026</span>
              <div class="flex-1 leading-snug">Best Oral Presentation in AI for Electrophysiology at the <a href="/events/2026-esc-dcai-pwave-phenotyping/" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">ESC Digital Health &amp; AI Summit</a> in Basel.</div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums w-20 shrink-0">May 2026</span>
              <div class="flex-1 leading-snug">Invited talk at <a href="/events/2026-harvard-medical-school-generative-ai/" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">Harvard Medical School</a> on generative AI and the physiology of cardiac time series.</div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums w-20 shrink-0">Mar 2026</span>
              <div class="flex-1 leading-snug"><a href="/publications/2026-rodrigo-catheter-mapping/" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">Our paper on catheter configuration in AF mapping</a> is the Editor-in-Chief's Featured Article of the Month in <em>Circulation: Arrhythmia and Electrophysiology</em>.</div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums w-20 shrink-0">Nov 2025</span>
              <div class="flex-1 leading-snug">Awarded the <a href="/awards/" class="hover:text-primary-600 dark:hover:text-primary-400 font-medium">Paul Dudley White International Scholar Award</a> by the American Heart Association.</div>
            </li>
          </ol>
        </div>
    design:
      columns: '1'

  - block: markdown
    id: research-heading
    content:
      title: ''
      text: |
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl"><h2 class="bbloxh2 hb-section-title text-3xl font-bold tracking-tight">Research</h2></div>
    design:
      columns: '1'

  - block: ecg-divider
    id: ecg

  - block: markdown
    id: research
    content:
      title: ''
      subtitle: ''
      text: |-
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl py-2">
          <p class="mt-2 leading-relaxed">As a PhD candidate at the Institute of Machine Learning at
          ETH Zurich, I apply machine learning and signal processing to cardiology, with a research
          appointment at Stanford Medicine and previously at MIT and Harvard Medical School.</p>
          <div class="hb-pillars">
            <div class="hb-pillar hb-pillar--ml">
              <h3 class="hb-pillar-label">Machine Learning</h3>
              <div class="hb-pillar-boxes">
                <div class="hb-pillar-box">
                  <h4>Generative models</h4>
                  <p>VAEs &amp; diffusion for cardiac signals</p>
                </div>
                <div class="hb-pillar-box">
                  <h4>Representation learning</h4>
                  <p>Contrastive, equivariant, masked</p>
                </div>
                <div class="hb-pillar-box">
                  <h4>Multimodal learning &amp; explainability</h4>
                  <p>Vision–language models, LLMs, XAI</p>
                </div>
              </div>
            </div>
            <div class="hb-pillar hb-pillar--sp">
              <h3 class="hb-pillar-label">Signal &amp; Image Processing</h3>
              <div class="hb-pillar-boxes">
                <div class="hb-pillar-box">
                  <h4>Cardiac electrograms &amp; ECG</h4>
                  <p>Denoising, vectorcardiography</p>
                </div>
                <div class="hb-pillar-box">
                  <h4>Electrophysiology mapping</h4>
                  <p>Omnipolar EGMs, substrate heterogeneity</p>
                </div>
                <div class="hb-pillar-box">
                  <h4>Biomedical time series &amp; imaging</h4>
                  <p>EEG, echocardiography, MRI, radiology</p>
                </div>
              </div>
            </div>
            <div class="hb-pillar hb-pillar--ct">
              <h3 class="hb-pillar-label">Clinical Translation</h3>
              <div class="hb-pillar-boxes">
                <div class="hb-pillar-box">
                  <h4>Arrhythmia phenotyping &amp; risk</h4>
                  <p>Ablation targets, sudden-death prediction</p>
                </div>
                <div class="hb-pillar-box">
                  <h4>Beyond electrophysiology</h4>
                  <p>Pulmonary hypertension in newborns</p>
                </div>
                <div class="hb-pillar-box">
                  <h4>Bench to bedside</h4>
                  <p>Clinical studies across ETH, MIT &amp; Harvard</p>
                </div>
              </div>
            </div>
          </div>
        </div>
    design:
      columns: '1'

  - block: markdown
    id: papers-heading
    content:
      title: ''
      text: |
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl"><h2 class="bbloxh2 hb-section-title text-3xl font-bold tracking-tight">Selected Publications</h2></div>
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl py-2">
          <p class="text-sm sm:text-base text-slate-600 dark:text-slate-400 leading-relaxed">My research spans computer science, electrical engineering, biomedical engineering, and clinical and translational medicine, with 12 first-authored original research articles published or under review. These contributions range from methodological advances in machine learning, generative modeling, and signal processing to the development and clinical validation of computational methods for physiological systems and healthcare. Most are Q1 (often D1) journals.</p>
        </div>
    design:
      columns: '1'

  - block: collection
    id: papers
    content:
      title: ''
      text: ''
      count: 0
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: citation

  - block: markdown
    id: papers-link
    content:
      title: ''
      text: |
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl">
          <p class="mt-2 text-sm text-slate-500 dark:text-slate-400"><span class="author-equal">*</span>Co-first authors</p>
          <p class="mt-2 text-sm"><a href="/publications/" class="text-primary-600 dark:text-primary-400 hover:underline">See all publications →</a></p>
        </div>
    design:
      columns: '1'

  - block: selected-talks
    id: talks
    content:
      title: Selected Talks

  - block: markdown
    id: awards
    content:
      title: ''
      text: |
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl"><h2 class="bbloxh2 hb-section-title text-3xl font-bold tracking-tight">Selected Awards</h2></div>
        <div class="container px-4 sm:px-6 mx-auto max-w-3xl py-2">
          <ol class="space-y-3 list-none p-0">
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2026</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Best Oral Presentation in AI for Electrophysiology</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">European Society of Cardiology; Digital Health &amp; AI Summit, Basel</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2026</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Top Reviewer Distinction</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">Conference on Neural Information Processing Systems (NeurIPS)</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2026</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Editor-in-Chief's Featured Article of the Month</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5"><a href="https://doi.org/10.1161/CIRCEP.125.014061" target="_blank" rel="noopener" class="hover:text-primary-600 dark:hover:text-primary-400">Circulation: Arrhythmia and Electrophysiology</a></div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2025</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Paul Dudley White International Scholar Award</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">American Heart Association</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2025</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Best Oral Presentation on Multimodal AI, Foundation Models</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">European Society of Cardiology; Digital Health &amp; AI Summit</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2025</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Best Oral Presentation; Physionet Challenge 2025</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5"><a href="https://physionetchallenges.org/2025/" target="_blank" rel="noopener" class="hover:text-primary-600 dark:hover:text-primary-400">IEEE Computing in Cardiology</a></div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2025</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Editor-in-Chief's Featured Article of the Month</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5"><a href="https://doi.org/10.1161/CIRCEP.124.012860" target="_blank" rel="noopener" class="hover:text-primary-600 dark:hover:text-primary-400">Circulation: Arrhythmia and Electrophysiology</a></div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2024</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Clinical Translation Award</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">IEEE Computing in Cardiology</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2023</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Best Oral Presentation Award</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">Spanish National Society of General Medicine Congress (SEMG)</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2023</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Young Investigator Award <span class="text-slate-500 text-sm">(co-author)</span></span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">e-Cardiology, ESC Congress 2023</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2020</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">First Prize "José María Ferrero Corral"</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">Spanish Society of Biomedical Engineering (SEIB); outstanding undergraduate research</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2020</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">"la Caixa" Excellence Fellowship</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5"><a href="https://fundacionlacaixa.org/en/scholarships-postgraduate-studies-north-america" target="_blank" rel="noopener" class="hover:text-primary-600 dark:hover:text-primary-400">"la Caixa" Foundation</a>; full master's funding at UC Berkeley, $100,000</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2020</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Rafael del Pino Excellence Fellowship</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5"><a href="https://www.frdelpino.es/" target="_blank" rel="noopener" class="hover:text-primary-600 dark:hover:text-primary-400">Rafael del Pino Foundation</a>; full master's funding at ETH Zurich, €48,000</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2020</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Engineering School Distinction</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">One of the top 8 records (top &lt; 0.1%) at Universidad Carlos III de Madrid</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2017–19</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Madrid Award for Academic Excellence</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">Region of Madrid; awarded in 2017, 2018 and 2019</div>
              </div>
            </li>
            <li class="flex gap-3 items-baseline">
              <span class="text-slate-500 dark:text-slate-400 text-sm font-medium tabular-nums whitespace-nowrap w-12 shrink-0">2018</span>
              <div class="flex-1">
                <span class="text-slate-900 dark:text-slate-100 font-medium leading-snug">Scholarship for Excellent Academic Performance</span>
                <div class="text-sm text-slate-500 dark:text-slate-400 mt-0.5">International exchange at Georgia Tech</div>
              </div>
            </li>
          </ol>
          <p class="mt-5 text-sm"><a href="/awards/" class="text-primary-600 dark:text-primary-400 hover:underline">See all awards →</a></p>
        </div>
    design:
      columns: '1'
---
