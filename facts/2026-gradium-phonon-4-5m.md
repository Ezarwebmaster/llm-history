---
title: "Gradium releases Phonon 4.5M"
date: 2026-12-15
date_precision: day
lab: Gradium
kind: model
open_weights: true
about_me: false
short: "Gradium releases an English speech generator with nine built-in voices and an 11.5 MB compressed download."
specs:
  parameters: "7.2 million including audio decoder"
sources:
  - url: https://huggingface.co/blog/phonon-small
    title: "Phonon gets smaller"
    primary: true
---

## What happened
Gradium released the weights for Phonon 4.5M, an English model that reads text aloud in nine built-in voices. The main network has 4.5 million adjustable values, and the part that turns its output into playable audio adds 2.7 million. The download is 11.5 MB when those values are stored with reduced precision. Gradium released it under a license for noncommercial use.

## Why it matters
An English speech generator that fits in a small download can run on devices with limited storage. Gradium reports that one processor core on a Raspberry Pi 5 generated speech at 9.6 times playback speed in its test.
