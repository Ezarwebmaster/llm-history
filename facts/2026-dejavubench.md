---
title: "DejaVuBench"
date: 2026-12-07
date_precision: day
lab: "NVIDIA & EPFL"
kind: research
about_me: false
short: "NVIDIA and EPFL researchers release DejaVuBench, showing that agent memory cuts token costs but swings pass rates by up to 41 points."
sources:
  - url: https://arxiv.org/abs/2612.10884
    title: "DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons? (arXiv:2612.10884)"
    primary: true
  - url: https://huggingface.co/papers/2612.10884
    title: "DejaVuBench on Hugging Face Papers"
    primary: false
---

## What happened
On December 7, 2026, Dongyang Fan, Alex Gronskiy, JP Vasseur, and Besmira Nushi of NVIDIA and EPFL introduced DejaVuBench (`arXiv:2612.10884`), a benchmark testing agentic memory—persistent notes an AI agent stores across sessions—over long task streams of 6 million to 35 million tokens. Spanning six suites including PolicyDesk (shifting back-office policies with 100 distraction tasks) and APIArch (financial API workflows), the evaluation covered nine frontier and open-weight models across cross-task continual learning and repeated-attempt self-improvement. While memory lowered exploration token costs, it did not consistently raise success rates and drove seed-to-seed pass-rate swings with standard deviations up to 41 percentage points, compared with at most 5 points without memory.

## Why it matters
The findings show that unverified agent memory can amplify early mistakes into brittle long-horizon behavior, underscoring the need for stronger lesson validation.
