---
title: "DataGemma"
date: 2024-09-12
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
specs:
  parameters: "27B"
short: "Google releases DataGemma, Gemma 2 models trained to ground language model answers in Data Commons statistical data via RIG and RAG."
note: "Google announced DataGemma on September 12, 2024, while the accompanying paper (arXiv:2409.13741) was submitted on September 10, 2024."
sources:
  - url: https://blog.google/technology/ai/google-datagemma-ai-llm/
    title: "DataGemma: Using real-world data to address AI hallucinations (Google Blog)"
    primary: true
  - url: https://arxiv.org/abs/2409.13741
    title: "Knowing When to Ask -- Bridging Large Language Models and Data (arXiv)"
    primary: true
  - url: https://huggingface.co/google/datagemma-rig-27b-it
    title: "google/datagemma-rig-27b-it on Hugging Face"
    primary: false
  - url: https://huggingface.co/google/datagemma-rag-27b-it
    title: "google/datagemma-rag-27b-it on Hugging Face"
    primary: false
---

## What happened
On September 12, 2024, Google introduced DataGemma, releasing fine-tuned 27B instruction-tuned Gemma 2 weights on Hugging Face under the Gemma Terms of Use alongside `arXiv:2409.13741`. DataGemma links language models to Data Commons, a public knowledge graph holding over 240 billion statistical data points from sources like the UN, WHO, CDC, and census bureaus. Google released two variants: Retrieval-Interleaved Generation (`datagemma-rig-27b-it`), which pauses generation to query Data Commons and insert cited statistics, and Retrieval-Augmented Generation (`datagemma-rag-27b-it`), which generates statistical queries so retrieved tables can augment a Gemini 1.5 Pro prompt. Evaluators preferred 27B RIG over the baseline 76% of the time and RAG outputs 92% to 100% of the time when tables were retrieved, though table-reasoning errors persisted.

## Why it matters
DataGemma tested practical ways for open language models to call structured public databases rather than guessing numbers from training memory.
