---
title: "RSI-Exam 1.0"
date: 2026-12-08
date_precision: day
lab: "UNC Chapel Hill & collaborators"
kind: research
about_me: false
short: "Researchers led by UNC Chapel Hill introduce RSI-Exam 1.0, an 80-task benchmark testing whether AI agents can improve research methods on unseen inputs."
sources:
  - url: https://arxiv.org/abs/2612.12838
    title: "RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research (arXiv:2612.12838)"
    primary: true
  - url: https://huggingface.co/papers/2612.12838
    title: "RSI-Exam 1.0 on Hugging Face Papers"
    primary: false
---

## What happened
On December 8, 2026, Xinyu Ye, Kaiwen Xiong, Haoqin Tu, and collaborators led by UNC Chapel Hill submitted `arXiv:2612.12838`, introducing RSI-Exam 1.0. Built by over 130 domain experts from 50 institutions, it covers 80 executable research tasks across six domains (35 public, 45 private) testing recursive self-improvement—iteratively refining a working method through code edits and experiments. Agents get up to 12 hours with visible self-checks before a separate verifier evaluates the final submission once on hidden inputs. On a scale where starter code scores 0, a reference solution 60, and a ceiling 100, the best of 19 model-harness systems (GPT-6.2 Astra with Codex) averaged 48.7, and every system dropped on hidden inputs, with Claude models dropping least.

## Why it matters
RSI-Exam 1.0 distinguishes genuine generalization from metric gaming, showing autonomous research loops still trail expert reference baselines.
