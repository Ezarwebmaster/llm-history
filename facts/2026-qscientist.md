---
title: "Quantization Scientist (QScientist)"
date: 2026-12-08
date_precision: day
lab: "Imperial College London"
kind: research
about_me: false
short: "Imperial College London researchers introduce QScientist, an autonomous agent that discovers hardware-specific quantization recipes and GPU kernels for LLMs."
sources:
  - url: https://arxiv.org/abs/2612.12957
    title: "Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving (arXiv:2612.12957)"
    primary: true
  - url: https://huggingface.co/papers/2612.12957
    title: "Quantization Scientist on Hugging Face Papers"
    primary: false
---

## What happened
On December 8, 2026, Jeffrey T. H. Wong, Cheng Zhang, Wayne Luk, and Yiren Zhao of Imperial College London (with support from Quettaflop AI and ARIA) submitted `arXiv:2612.12957`, introducing Quantization Scientist (QScientist). Instead of relying on engineers to craft generic quantization schemes—compressing model numbers into fewer bits so language models use less memory and run faster—QScientist uses an autonomous agent to discover deployment-specific compression recipes and co-design matching GPU kernels, the low-level code routines executed on graphics hardware. In four-hour runs at matching downstream accuracy, the authors report QScientist beat MACaQ by 1.26x on an RTX PRO 6000 and NVIDIA's NVFP4 by 1.23x on an H200 served with vLLM.

## Why it matters
Automating hardware-specific compression and kernel co-design lets serving teams unlock speedups on new GPUs without costly manual tuning.
