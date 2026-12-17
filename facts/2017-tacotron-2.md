---
title: "Google researchers post Tacotron 2, speech that rates close to human recordings"
date: 2017-12-16
date_precision: day
lab: Google
kind: research
about_me: false
short: "Google researchers combine a text-to-spectrogram network with a WaveNet voice generator and report a listener score of 4.53 against 4.58 for human speech."
sources:
  - url: https://arxiv.org/abs/1712.05884
    title: "Natural TTS Synthesis by Conditioning WaveNet on Mel Spectrogram Predictions"
    primary: true
  - url: https://arxiv.org/html/1712.05884v1
    title: "Tacotron 2 paper, version 1 (HTML)"
---

## What happened
On December 16, 2017, a Google team posted the Tacotron 2 paper on arXiv. One neural network reads text characters and predicts a mel spectrogram, a picture of how sound energy changes over time. A modified WaveNet, a network that generates audio one sample at a time, turns it into speech. Trained on 24.6 hours of one professional female speaker, it scored 4.526 on a 1-to-5 listener rating (the abstract rounds it to 4.53). Recorded human speech scored 4.582.

## Why it matters
The paper replaced hand-built pronunciation and timing features with one network that learns them from text and audio. The abstract calls the score comparable to professional recordings, a claim tested on one speaker and 100 test sentences.
