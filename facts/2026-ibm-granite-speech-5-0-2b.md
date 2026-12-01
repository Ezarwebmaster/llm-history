---
title: "IBM Granite Speech 5.0 2B"
date: 2026-10-20
date_precision: day
lab: IBM
kind: model
open_weights: true
specs:
  parameters: "2B"
short: "IBM releases a downloadable 2-billion-parameter model for transcribing and translating speech."
sources:
  - url: https://huggingface.co/ibm-granite/granite-speech-5.0-2b
    title: "IBM Granite Speech 5.0 2B model card"
    primary: true
  - url: https://huggingface.co/blog/ibm-granite/granite-speech-5
    title: "IBM Granite team’s release announcement"
    primary: true
note: "IBM’s model card gives October 20 as the release date. The team’s announcement was published October 21."
---

## What happened

IBM released the model under Apache 2.0. It transcribes speech in English, French, German, Spanish, Portuguese, and Japanese. It translates between English and the other five languages in either direction, and from English into Italian and Mandarin. IBM says it trained the model on 390,000 hours of publicly available audio, supplemented with synthetic training data.

## Why it matters

The same model can produce a transcript in the spoken language or translate the audio into another language. Users can supply a list of up to 2,000 terms, such as people's names or product names, to make the model more likely to recognise them.
