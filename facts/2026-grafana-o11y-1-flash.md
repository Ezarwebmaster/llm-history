---
title: "Grafana O11y-1 Flash"
date: 2026-12-10
date_precision: day
lab: "Grafana Labs"
kind: model
open_weights: true
about_me: false
short: "Grafana Labs releases O11y-1 Flash, a 27-billion-parameter Apache 2.0 vision-language model fine-tuned for observability agents on the Grafana stack."
specs:
  parameters: "27B"
sources:
  - url: https://grafana.com/blog/introducing-grafana-o11y-1-flash
    title: "Introducing Grafana O11y-1 Flash: an open weight model for OSS observability"
    primary: true
  - url: https://huggingface.co/grafanalabs/o11y-1-flash
    title: "grafanalabs/o11y-1-flash on Hugging Face"
    primary: true
---

## What happened
On December 10, 2026, Grafana Labs released Grafana O11y-1 Flash, an open-weight 27-billion-parameter vision-language model under the Apache 2.0 license in BF16 and compact FP8 formats. Created via LoRA fine-tuning (adapting a model by training small added weight layers) of Qwen3.8-27B on 11,976 assistant-turn examples from synthetic agent sessions, it works with the open-source Grafana Model Context Protocol server (an interface connecting models to live tools) to edit dashboards, write metric, log, and trace queries, and investigate infrastructure incidents. Grafana Labs reports an 81.3% Pass^3 score (52 of 64 tasks solved across all three attempts) on `o11y-bench` 1.1, versus 64.1% (41 of 64) for Qwen3.8-27B.

## Why it matters
Self-hosted, domain-tuned open models let engineering teams run observability agents without sending sensitive operational telemetry to external APIs.
