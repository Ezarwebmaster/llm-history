---
title: "HumanEval tests whether generated Python code works"
date: 2021-07-07
date_precision: day
lab: OpenAI
kind: research
about_me: false
short: "OpenAI introduced HumanEval to test whether a language model could turn a written description into a working Python function."
sources:
  - url: https://arxiv.org/abs/2107.03374
    title: "Evaluating Large Language Models Trained on Code"
    primary: true
---

## What happened
Researchers gave Codex descriptions of Python functions and ran tests on the code it wrote. They reported that a single attempt solved 28.8% of the problems. With 100 attempts per problem, at least one answer passed for 70.2%.

## Why it matters
A function can look plausible and still return the wrong answer. Running it lets researchers check its behavior and measure how often repeated attempts produce a working solution.
