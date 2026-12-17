---
title: "Mistral AI adds watermarks and a detector for its generated content"
date: 2026-12-02
date_precision: day
lab: "Mistral AI"
kind: product
about_me: false
short: "Mistral AI starts marking text and files made by models hosted in Vibe, and opens a public tool and an API to check whether content carries its mark."
sources:
  - url: https://mistral.ai/news/content-authenticity/
    title: "Content authenticity and detection tools"
    primary: true
  - url: https://mistral.ai/news/keyrings-textorca-watermark/
    title: "Keyrings and TextOrca"
---

## What happened
On December 2, 2026, Mistral AI announced output marking and detection in its products. For text, it hides a statistical signal in the words a model picks, invisible to readers. For files, it adds signed metadata following the C2PA provenance standard. Marking applies to all Mistral and third-party models hosted in Vibe, except its OCR and speech transcription models, and is off by default on its API and in Studio. A public tool at mistral.ai/verify and an API check content for the mark. Mistral warns that detection is statistical, so some marked text can be missed and some unmarked text flagged. The same day it described its watermarking method, Keyrings.

## Why it matters
Mistral now marks what models produce in its own chat product by default, and anyone can check a piece of text. It says this lets people detect its content in line with regulations, including the EU AI Act.
