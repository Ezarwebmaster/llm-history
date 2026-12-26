---
title: "TEA introduces attestation-based verifiable speech benchmarking"
date: 2026-12-22
date_precision: day
lab: "Shanghai Jiao Tong University & AIspeech"
kind: research
about_me: false
short: "Researchers propose TEA, using trusted execution environments to cryptographically verify distributed speech-model benchmarks with low runtime overhead."
sources:
  - url: https://arxiv.org/abs/2612.37299
    title: "TEA: Trusted Evaluation through Attestation for Verifiable Distributed Speech Model Benchmarking (arXiv)"
    primary: true
---

## What happened
On December 22, 2026, Jing Peng and six colleagues at Shanghai Jiao Tong University and AIspeech posted TEA (Trusted Evaluation through Attestation). Distributed speech benchmarks scale better than centralized servers, yet cannot prove participants followed prescribed inference settings or scoring rules. Rather than costly full-pipeline cryptographic proofs, TEA runs authorized jobs inside an Intel SGX trusted execution environment (an isolated hardware enclave attesting what code ran) and binds cryptographic hashes of the model, dataset, outputs, and scores into a signed benchmark receipt. Flexible configuration tweaks are screened by an agent-assisted rubric. On Whisper tiny.en, TEA detected unauthorized modifications with 17.68% runtime overhead and unchanged word error rate, and was further evaluated on Whisper small and Qwen3-ASR-0.6B.

## Why it matters
TEA shows how hardware attestation can make community-run speech and audio leaderboards auditable without centralized compute bottlenecks.
