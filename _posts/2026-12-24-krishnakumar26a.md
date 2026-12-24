---
title: 'whittle: A Library for Sub-Network Extraction from Large Language Models'
section: ABCD Track
software: https://github.com/whittle-org/whittle-paper
abstract: 'We introduce whittle, an open-source library for extracting structured
  sub-networks from pretrained model checkpoints, providing a principled approach
  to initializing small language models and to model compression. Among its components,
  whittle exposes a sub-network extraction API alongside pretraining and knowledge-distillation
  pipelines, and is designed so that the extraction primitive can be driven by external
  search procedures over arbitrary user-defined sub-network search spaces. Using  whittle,
  we identify sub-networks of Pythia-6.9B and Pythia-12B that match the validation
  perplexity of comparable Pythia baselines while requiring up to 5.16 and 1.26 fewer
  floating point operations at 10B and 100B tokens, respectively. We further demonstrate
  the generality of the extraction API on Qwen3-8B, where the same primitive supports
  three external search methods: random search, evolutionary search, and Bayesian
  optimization with the Tree-structured Parzen Estimator. We release the code of whittle
  at https://github.com/whittle-org/whittle, and the code for the experiments at https://github.com/whittle-org/whittle-paper.'
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: krishnakumar26a
month: 0
tex_title: 'whittle: A Library for Sub-Network Extraction from Large Language Models'
firstpage: 23/1
lastpage: 45
page: 23/1-45
order: 23
cycles: false
bibtex_author: Krishnakumar, Arjun and Sukthanker, Rhea Sanjay and Mahadik, Hannan
  Javed and Kadlecov\'a, Gabriela and Moroshan, Vladyslav and Carstensen, Timur and
  Hutter, Frank and Klein, Aaron
author:
- given: Arjun
  family: Krishnakumar
- given: Rhea Sanjay
  family: Sukthanker
- given: Hannan Javed
  family: Mahadik
- given: Gabriela
  family: Kadlecová
- given: Vladyslav
  family: Moroshan
- given: Timur
  family: Carstensen
- given: Frank
  family: Hutter
- given: Aaron
  family: Klein
date: 2026-12-24
address:
container-title: Proceedings of the Fifth International Conference on Automated Machine
  Learning
volume: '358'
genre: inproceedings
issued:
  date-parts:
  - 2026
  - 12
  - 24
pdf: https://raw.githubusercontent.com/mlresearch/v358/main/assets/krishnakumar26a/krishnakumar26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
