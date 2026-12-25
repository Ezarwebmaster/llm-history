---
title: "Gemini Embedding"
date: 2025-03-07
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: false
short: "Google launches Gemini Embedding (gemini-embedding-001), its first Gemini-based text embedding model, starting experimentally in the Gemini API."
specs:
  context: "2,048 input tokens"
note: "The March 7, 2025 experimental launch (gemini-embedding-exp-03-07) supported up to 8K input tokens; the July 14, 2025 generally available release (gemini-embedding-001) standardized on 2,048 input tokens."
sources:
  - url: https://developers.googleblog.com/en/gemini-embedding-text-model-now-available-gemini-api/
    title: "Gemini Embedding text model now available in the Gemini API"
    primary: true
  - url: https://developers.googleblog.com/en/gemini-embedding-available-gemini-api/
    title: "Gemini Embedding now generally available in the Gemini API"
    primary: true
  - url: https://arxiv.org/abs/2503.07891
    title: "Gemini Embedding: Generalizable Embeddings from Gemini"
    primary: false
  - url: https://ai.google.dev/gemini-api/docs/embeddings
    title: "Embeddings | Gemini API Docs"
    primary: false
---

## What happened
On March 7, 2025, Google launched its first Gemini-based text embedding model—a model that converts text into numeric vectors so software can measure similarity and search by meaning—as an experimental preview (`gemini-embedding-exp-03-07`) in the Gemini API. The preview supported 8K input tokens across more than 100 languages and, Google reported, reached a 68.32 mean task score at the top of the Massive Text Embedding Benchmark (MTEB) Multilingual leaderboard. On July 14, 2025, the model reached general availability as `gemini-embedding-001` in the Gemini API and Vertex AI with a 2,048-token input limit and Matryoshka Representation Learning (a method that lets developers shorten 3,072-dimension vectors to sizes such as 1,536 or 768 while preserving accuracy).

## Why it matters
Training embeddings directly on Gemini replaced separate English and multilingual embedding models with one unified model for retrieval-augmented generation and semantic search.
