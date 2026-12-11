---
title: "MAPP Cross-Lingual Representation Alignment"
date: 2026-12-09
date_precision: day
lab: "Johns Hopkins University"
kind: research
about_me: false
short: "Ruoxi Liu and Philipp Koehn introduce MAPP, aligning language-model representations via performance-gap probes without erasing target-language identity."
sources:
  - url: https://arxiv.org/abs/2612.15402
    title: "MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing (arXiv:2612.15402)"
    primary: true
  - url: https://arxiv.org/pdf/2612.15402
    title: "MAPP: Cross-Lingual Transfer through Representation Alignment with Performance-Gap Probing (PDF)"
    primary: false
---

## What happened
On December 9, 2026, Ruoxi Liu and Philipp Koehn of Johns Hopkins University posted `arXiv:2612.15402`, proposing Multilingual Alignment through Performance-gap Probing (MAPP). Standard cross-lingual representation alignment forces a language model's middle-layer hidden vectors—its internal numerical summaries of text—to match completely across translated sentence pairs so low-resource languages behave more like English. In controlled activation-steering tests (nudging internal vectors along chosen directions), the authors showed that full matching mixes task quality with language identity, weakening the model's ability to answer in the requested target language. Instead, MAPP trains nonlinear probes—small auxiliary predictors—on parallel middle-layer representations supervised by translation quality gaps, isolating task-relevant differences to guide alignment across MASSIVE slot filling (extracting structured fields from requests), HellaSwag sentence completion, and ARC-Challenge science questions.

## Why it matters
Separating task capability from language identity lets cross-lingual alignment lift low-resource accuracy without collapsing target-language generation.
