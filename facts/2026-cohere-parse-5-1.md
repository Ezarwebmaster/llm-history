---
title: "Cohere Parse 5.1"
date: 2026-12-16
date_precision: day
lab: Cohere
kind: model
open_weights: false
about_me: false
short: "Cohere releases Parse 5.1, a 2.3B-parameter document parsing vision model expanding support from 9 to 80 languages."
specs:
  parameters: "2.3B"
  context: "8,192 tokens"
sources:
  - url: https://cohere.com/blog/parse-5-1
    title: "Parse 5.1 — faster, smarter enterprise parsing in 80 languages"
    primary: true
---

## What happened
On December 16, 2026, Cohere released Parse 5.1 (`parse-v5.1`), a 2.3-billion-parameter vision model that turns images of contracts, financial filings, scans, and photos into structured Markdown. Serving as a drop-in API upgrade over Parse 5.0, it expands language coverage from 9 to 80 languages across Latin, CJK, Cyrillic, Indic, Arabic, Hebrew, Greek, and Thai scripts. Cohere reports an average score of 78.5 across 12 document parsing benchmarks and a throughput of 8.7 pages per second on a single NVIDIA H100 GPU.

## Why it matters
Reliable document parsing converts messy real-world pages, tables, and scans into clean text for search, retrieval-augmented generation, and AI agents without requiring separate optical character recognition pipelines.
