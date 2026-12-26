---
title: "Nano Banana (Gemini 2.5 Flash Image)"
date: 2025-08-26
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: false
short: "Google launches Gemini 2.5 Flash Image (Nano Banana) for native multi-turn image editing, multi-image fusion, and subject consistency across scenes."
specs:
  context: "65,536 input, 32,768 output tokens"
note: "Google launched Gemini 2.5 Flash Image (nano-banana) in preview as gemini-2.5-flash-image-preview on August 26, 2025, and promoted gemini-2.5-flash-image to general availability with 10 aspect ratios on October 2, 2025."
sources:
  - url: https://developers.googleblog.com/en/introducing-gemini-2-5-flash-image/
    title: "Introducing Gemini 2.5 Flash Image, our state-of-the-art image model"
    primary: true
  - url: https://blog.google/products-and-platforms/products/gemini/updated-image-editing-model/
    title: "Nano Banana: Image editing in Google Gemini gets a major upgrade"
    primary: true
  - url: https://aistudio.google.com/docs/models/gemini-2.5-flash-image
    title: "Gemini 2.5 Flash image (Nano Banana) - Gemini API | Google AI Studio"
    primary: true
  - url: https://developers.googleblog.com/en/gemini-2-5-flash-image-now-ready-for-production-with-new-aspect-ratios/
    title: "Gemini 2.5 Flash Image now ready for production with new aspect ratios"
    primary: false
---

## What happened
On August 26, 2025, Google and Google DeepMind launched Gemini 2.5 Flash Image—known by its codename Nano Banana—in the Gemini app and in preview across Google AI Studio, the Gemini API (`gemini-2.5-flash-image-preview`), and Vertex AI. Built on Gemini 2.5 Flash with 65,536 input and 32,768 output tokens (1,290 output tokens per image up to 1024x1024 pixels), it generates and edits images natively alongside text. It focuses on keeping people, pets, and products visually consistent across outfits or scenes, fusing multiple photos into one image, making conversational local edits, and reading hand-drawn diagrams. Every image carries an invisible SynthID watermark, plus a visible mark in the Gemini app. On October 2, 2025, `gemini-2.5-flash-image` reached general availability with 10 aspect ratios and image-only output.

## Why it matters
Preserving subject likeness across multi-turn natural-language edits made conversational image models practical for iterative photo editing and visual prototyping.
