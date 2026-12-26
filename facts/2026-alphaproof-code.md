---
title: "AlphaProof Code"
date: 2026-11-10
date_precision: day
lab: Google DeepMind
kind: research
about_me: false
short: "Google DeepMind introduces AlphaProof Code, a multi-agent formal verification framework proving Signal protocol security down to AArch64 machine code."
sources:
  - url: https://deepmind.google/blog/introducing-alphaproof-code/
    title: "Introducing AlphaProof Code: a breakthrough in verifying complex software at depth"
    primary: true
  - url: https://arxiv.org/abs/2612.26424
    title: "Formally Verifying Signal's Security at the Machine-Code Level"
    primary: true
  - url: https://google-deepmind.github.io/code-verification/
    title: "Formally Verifying Signal's Security at the Machine-Code Level - Code Verification"
    primary: false
---

## What happened
On November 10, 2026, Google DeepMind introduced AlphaProof Code, a multi-agent framework for formal software verification (proving mathematically that compiled code obeys strict security properties). In its first demonstration, human experts worked with language models to translate security goals for `libsignal`, the reference Signal messaging library, into human-reviewed specifications written in Lean (a language and theorem prover that checks each proof step). Autonomous Gemini-based prover agents generated roughly 6 to 6.5 million lines of Lean 4 proof code over four weeks, verifying forward secrecy, authentication, post-compromise security, and handshake secrecy for the post-quantum PQXDH handshake and Triple Ratchet directly on compiled AArch64 machine code. Agents flagged roughly 1% of the codebase for manual review and caught two reintroduced historical bugs. Google DeepMind published the Lean proofs openly.

## Why it matters
Scaling formal verification from abstract protocol designs down to unmodified production machine code makes machine-checked cryptographic assurance practical for widely deployed software.
