---
title: "AWE-bench"
date: 2026-12-04
date_precision: day
lab: "PayPal.AI"
kind: research
about_me: false
short: "PayPal.AI researchers introduce AWE-bench, finding that AI agents rarely succeed reliably when directly editing another language model's weights."
sources:
  - url: https://arxiv.org/abs/2612.06726
    title: "AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights (arXiv:2612.06726)"
    primary: true
  - url: https://github.com/chi2liu/awe-bench
    title: "chi2liu/awe-bench on GitHub"
    primary: false
---

## What happened
On December 4, 2026, Chi Liu, Xin Chen, Yuchuan Weng, Fangbo Tu, and Srinivasan Manoharan of PayPal.AI submitted `arXiv:2612.06726`, introducing AWE-bench. The benchmark tests whether an AI agent can repair `Qwen3.5-0.8B` by modifying its weights—the stored numerical parameters inside the network—using a sandboxed Python environment and forward-pass test runs instead of gradient training (standard error-driven weight updates). A run counts as successful only if it closes at least three quarters of the gap to a reference fix, keeps unrelated capabilities intact, and passes a rule audit judged by a language-model panel. Across 12 editor models and 69 runs on three tasks, only 10 runs closed three quarters of the gap, four passed every numeric check, and one passed the strict audit.

## Why it matters
While isolated demos showed models rewriting weights, AWE-bench demonstrates that repeatable, rule-compliant self-repair remains rare across multi-session runs.
