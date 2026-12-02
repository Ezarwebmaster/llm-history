---
title: "RightNow AI releases Duplex v0 for full-duplex speech reasoning"
date: 2026-11-30
date_precision: day
lab: "RightNow AI"
kind: product
about_me: false
short: "RightNow AI releases Duplex v0, an Apache-2.0 preview that turns StepFun's Step-Audio R1.1 into a live full-duplex voice reasoning system."
sources:
  - url: https://huggingface.co/RightNowAI/duplex-v0
    title: "RightNowAI/duplex-v0 on Hugging Face"
    primary: true
---

## What happened
On November 30, 2026, RightNow AI released Duplex v0 under an Apache-2.0 license on Hugging Face as an open-source, full-duplex (simultaneous two-way) voice preview running on top of StepFun's open-weight Step-Audio R1.1 model. Because Step-Audio R1.1 normally processes one completed recording at a time, Duplex v0 adds a live controller that checks after 240 milliseconds of silence whether the speaker has finished, withdraws pending replies when the user interrupts, and bridges reasoning pauses with short spoken lead-in phrases.

## Why it matters
It shows how an existing half-duplex speech-reasoning model can be adapted for real-time voice conversations on private GPUs without retraining the underlying model weights.
