---
title: "Sakana AI releases LongTail-TTS"
date: 2026-12-24
date_precision: day
lab: Sakana AI
kind: model
open_weights: true
about_me: false
short: "Sakana AI releases LongTail-TTS, an open-weight Japanese speech synthesizer trained on 139,000 hours of ruby-guided synthetic audio for rare kanji."
note: "Model weights on Hugging Face shipped December 24, 2026; the accompanying research paper (arXiv:2611.37197) was posted November 27, 2026."
sources:
  - url: https://huggingface.co/SakanaAI/longtail-tts
    title: "SakanaAI/longtail-tts on Hugging Face"
    primary: true
  - url: https://arxiv.org/abs/2611.37197
    title: "Quantifying and Bridging the Spoken–Written Vocabulary Gap in Japanese TTS with Large-Scale Ruby-Guided Speech Synthesis (arXiv)"
    primary: true
  - url: https://github.com/SakanaAI/longtail-tts
    title: "SakanaAI/longtail-tts on GitHub"
    primary: false
---

## What happened
On December 24, 2026, Sakana AI released LongTail-TTS, an open-weight Japanese text-to-speech model built on `Qwen3-TTS-12Hz-1.7B-Base` to pronounce rare, literary, and proper-noun kanji from unannotated text. Conventional speech models trained mostly on conversational audio often misread written-only vocabulary unless given explicit phonetic annotations (ruby or furigana). To bridge this gap, authors Hikaru Asano, Yotaro Kubo, and So Kuroki (detailed in arXiv:2611.37197) created the HardToRead dataset—139,000 hours of verified synthetic speech spanning 126,000 word-reading pairs generated with ruby guidance—and trained LongTail-TTS to read plain text directly into 24 kHz audio. On Sakana AI's SpeechFreq-Yomi benchmark, the lab reported 92.3% reading accuracy, ahead of Gemini 3.8 Flash TTS (81.8%) and ElevenLabs v4 Turbo (68.5%). Weights carry a non-commercial license; code is MIT-licensed.

## Why it matters
Synthetic ruby-guided pretraining demonstrates how speech synthesis models can acquire rare written vocabulary without manual phonetic markup at inference time.
