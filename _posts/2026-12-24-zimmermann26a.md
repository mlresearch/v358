---
title: 'NATS-Bench-MCU: A Tabular Hardware Benchmark for Neural Architecture Search
  on Microcontrollers'
section: ABCD Track
abstract: Hardware-aware neural architecture search has gained a lot of attention
  in recent years. Existing tabular NAS benchmarks have enabled reproducible algorithm
  development at low computational cost, and hardware-aware extensions have added
  latency and energy measurements for several edge-class platforms. However, microcontroller-class
  devices remain largely absent from these resources, despite being among the most
  constrained and practically relevant deployment regimes for Edge AI.  We present
  NATS-Bench-MCU, a tabular hardware benchmark that augments the NATS-Bench topology
  search space with measurements on a Nordic nRF5340 microcontroller. For each deployable
  architecture, we report flash and SRAM footprint, inference latency, current draw,
  and energy per inference, measured directly on physical hardware. In contrast to
  simulation\-{or} proxy-based hardware costs, all reported on-device metrics are
  obtained from real deployments through a open-source quantization, firmware, and
  measurement pipeline.  Across the full search space of 15,625 architectures, 14,279
  architectures are successfully deployed and profiled, while 8.6% fail a flash-feasibility
  precheck. Our analysis shows that flash memory, rather than SRAM, is the dominant
  deployment constraint on this platform; mean power varies only weakly across architectures,
  making energy largely latency-driven. Fewer than 0.4% of deployed architectures
  lie on the accuracy–cost Pareto front for any dataset–cost combination. These findings
  indicate that the MCU environment is strongly Pareto-dominated, making uninformed
  architecture search highly inefficient.  By releasing our data together with the
  deployment and analysis pipeline, NATS-Bench-MCU provides a transparent benchmark
  for evaluating hardware-aware NAS algorithms under genuine microcontroller constraints.
layout: inproceedings
series: Proceedings of Machine Learning Research
publisher: PMLR
issn: 2640-3498
id: zimmermann26a
month: 0
tex_title: "{NATS}-Bench-{MCU}: A Tabular Hardware Benchmark for Neural Architecture
  Search on Microcontrollers"
firstpage: 25/1
lastpage: 15
page: 25/1-15
order: 25
cycles: false
bibtex_author: Zimmermann, Sebastian and Groh, Ren\'e and Kist, Andreas M
author:
- given: Sebastian
  family: Zimmermann
- given: René
  family: Groh
- given: Andreas M
  family: Kist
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
pdf: https://raw.githubusercontent.com/mlresearch/v358/main/assets/zimmermann26a/zimmermann26a.pdf
extras: []
# Format based on Martin Fenner's citeproc: https://blog.front-matter.io/posts/citeproc-yaml-for-bibliographies/
---
