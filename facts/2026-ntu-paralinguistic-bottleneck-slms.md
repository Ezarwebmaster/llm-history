---
title: "NTU locates and mitigates the paralinguistic bottleneck in spoken LMs"
date: 2026-12-03
date_precision: day
lab: "National Taiwan University"
kind: research
about_me: false
short: "National Taiwan University researchers trace tone failures in spoken language models and introduce Warning-Elicited DPO to improve speech delivery."
sources:
  - url: https://arxiv.org/abs/2612.05670
    title: "Heard but Not Spoken: Locating and Mitigating the Paralinguistic Bottleneck in Spoken Language Models with Warning-Elicited Preference Training (arXiv)"
    primary: true
---

## What happened
On December 3, 2026, Hsiao-Ying Huang, Abdelrahman Mohamed, and Hung-yi Lee posted "Heard but Not Spoken" on arXiv (`2612.05670`), reporting work conducted at National Taiwan University. Examining why spoken language models (SLMs) struggle to reply with appropriate vocal tone and style (paralinguistic cues) in speech-to-speech dialogue, the authors split generation into perception, decision, and realization. They found that paralinguistic attributes are linearly decodable from hidden states yet weaken near the final speech-generation layers and do not reliably guide response decisions. To address this without extra prompting at inference time, they introduced Warning-Elicited Direct Preference Optimization (DPO), training on preference pairs built from the model's own guideline-elicited outputs. They reported win-rate gains from 37.0% to 58.1% on SpeechParaling-Bench and 33.2% to 53.6% on EchoMind while preserving VoiceBench ability.

## Why it matters
Pinpointing where vocal-tone awareness fades inside spoken language models shows how single-pass preference training can improve voice delivery without hurting general capability.
