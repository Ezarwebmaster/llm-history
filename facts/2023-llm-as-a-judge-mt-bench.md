---
title: "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena"
date: 2023-06-09
date_precision: day
lab: "UC Berkeley & collaborators"
kind: research
about_me: false
short: "Zheng and colleagues introduce MT-Bench and Chatbot Arena, showing that GPT-4 as an automated judge matches human preferences on open-ended chat."
sources:
  - url: https://arxiv.org/abs/2306.05685v1
    title: "Judging LLM-as-a-judge with MT-Bench and Chatbot Arena (arXiv:2306.05685v1)"
    primary: true
  - url: https://lmsys.org/blog/2023-06-22-leaderboard/
    title: "Chatbot Arena Leaderboard Week 8: Introducing MT-Bench and Vicuna-33B"
---

## What happened
On June 9, 2023, Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, and colleagues at UC Berkeley, UC San Diego, Carnegie Mellon University, Stanford, and MBZUAI (working as LMSYS Org) submitted "Judging LLM-as-a-judge with MT-Bench and Chatbot Arena" to arXiv (revised through December 24, 2023 for NeurIPS 2023). They introduced MT-Bench, 80 multi-turn open-ended questions across eight categories, and Chatbot Arena, a crowdsourced site where users prompt two anonymous chatbots side by side and vote on the better answer. Studying language models as automated graders ("LLM-as-a-judge"), they found GPT-4 matched expert and crowdsourced human preferences on over 80% of non-tie votes—comparable to human-to-human agreement—while analyzing position and verbosity biases and announcing 3,000 expert votes and 30,000 Arena conversations.

## Why it matters
Pairing blind human pairwise battles with automated model grading established two widely used ways to evaluate open-ended conversational assistants beyond static multiple-choice benchmarks.
