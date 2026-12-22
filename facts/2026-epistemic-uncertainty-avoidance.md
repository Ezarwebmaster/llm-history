---
title: "OIST and ARAYA study how language models avoid epistemic uncertainty"
date: 2026-12-11
date_precision: day
lab: "OIST & ARAYA"
kind: research
about_me: false
short: "Researchers at OIST and ARAYA show language models internally track epistemic uncertainty yet avoid exploring unknown options unless instructed otherwise."
sources:
  - url: https://arxiv.org/abs/2612.18362
    title: "Language Models Monitor but Avoid Epistemic Uncertainty Mediated by Instruction (arXiv)"
    primary: true
---

## What happened
On December 11, 2026, Jianning Chen of the Okinawa Institute of Science and Technology (OIST) and Hiro Taiyo Hamada of ARAYA Inc. posted a study testing how language models handle epistemic uncertainty—uncertainty caused by missing knowledge—in multi-armed bandit tasks, where an agent chooses repeatedly between options with unknown rewards. Across task difficulties and changing reward settings, models consistently avoided uncertain options. However, decoding their internal states showed they still represented both action values and uncertainty, and activation steering—directly nudging internal neural patterns—confirmed that shifting those representations reduced avoidance, as did framing instructions away from strict reward maximization or assigning an uncertainty-approaching persona.

## Why it matters
The results suggest that conservative, exploitation-heavy behavior in language models stems less from an inability to sense knowledge gaps than from how instruction and reward-focused framing guide their choices.
