---
title: "Amazon Ergo"
date: 2026-12-01
date_precision: day
lab: "Amazon"
kind: model
open_weights: true
about_me: false
short: "Amazon releases Ergo, a 1.1-trillion-parameter open-weights coding and agentic model with 55 billion active parameters and a 1-million-token context."
specs:
  parameters: "1.1T total (55B active)"
  context: "1,048,576 tokens"
sources:
  - url: https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ergo-open-weight-foundation-model-amazon-bedrock/
    title: "Amazon Ergo open weight foundation model is now available on Amazon Bedrock"
    primary: true
  - url: https://huggingface.co/Amazon-FMR/Ergo
    title: "Amazon-FMR/Ergo on Hugging Face"
    primary: true
---

## What happened
On December 1, 2026, Amazon Frontier Model Research released Amazon Ergo as an open-weights model on Hugging Face and as a managed model on Amazon Bedrock. Ergo uses a Mixture-of-Experts architecture—a design that routes each token through only a subset of specialized sub-networks—combining 1.1 trillion total parameters with 55 billion active parameters per token. It accepts up to 1,048,576 tokens of input and generates up to 131,072 tokens of output, targeting software engineering, debugging, and multi-step agentic workflows. Its custom open-weights license allows commercial use and fine-tuning while requiring a separate agreement for large hosted model-as-a-service providers.

## Why it matters
Ergo brings a trillion-scale open-weights model from Amazon to self-hosted and cloud deployments, expanding open options for long-context software engineering and automated coding agents.
