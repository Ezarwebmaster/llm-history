---
title: "Controlled study maps how continuous latent reasoning collapses"
date: 2026-12-03
date_precision: day
lab: "University of Bonn & Fraunhofer IAIS"
kind: research
about_me: false
short: "Researchers categorize continuous latent reasoning methods, define four representation collapse modes, and test when silent thinking works."
sources:
  - url: https://arxiv.org/abs/2612.06444
    title: "When Continuous Latent Reasoning Fails: A Controlled Study of Representation Collapse (arXiv)"
    primary: true
---

## What happened
On December 3, 2026, Khashayar Alavi, Moritz Lange, and Rafet Sifa of the University of Bonn, Fraunhofer IAIS, and the Lamarr Institute posted a study of continuous latent reasoning—an approach where a language model feeds internal numeric vectors back into itself instead of writing intermediate text tokens. Without words to anchor each step, those internal vectors can collapse, losing differences between inputs or being ignored by the model. The authors grouped methods into compression, superposition, and recurrence strategies, defined four collapse modes, and fine-tuned a 124-million-parameter GPT-2 model on four- and six-step arithmetic tasks. They found latent vectors worked reliably only when each vector received its own training signal, with per-vector compression loss keeping 99% accuracy.

## Why it matters
Silent vector reasoning could make multi-step inference faster, so mapping how it fails helps researchers build reliable alternatives to text chains of thought.
