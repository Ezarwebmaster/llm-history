---
title: "WeatherNext 3"
date: 2026-09-03
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: false
about_me: false
short: "Google DeepMind and Google Research introduce WeatherNext 3, a global AI weather model trained on raw observations that updates 15-day forecasts every hour."
sources:
  - url: https://deepmind.google/blog/introducing-weathernext-3-our-most-advanced-and-accurate-global-weather-ai-model/
    title: "Introducing WeatherNext 3, our most advanced and accurate global weather AI model"
    primary: true
  - url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/introducing-weathernext-3/
    title: "Introducing WeatherNext 3, our most advanced and accurate global weather AI model (Google Blog)"
    primary: true
  - url: https://arxiv.org/abs/2609.03582
    title: "WeatherNext 3: Increasing resolution and performance of global weather models with raw observations (arXiv)"
    primary: true
---

## What happened
On September 3, 2026, Google DeepMind and Google Research released WeatherNext 3 alongside an arXiv preprint. Earlier global AI weather models relied on post-processed analysis grids updated every six hours, inheriting biases from that processing step. WeatherNext 3 instead ingests live geostationary satellite mosaics directly to issue fresh 15-day probabilistic forecasts—running a 64-member ensemble of possible weather scenarios—every hour. It outputs hourly steps at 0.1-degree (about 10 km) spacing for surface variables including solar radiation and cloud cover, and trains directly on raw weather-station measurements and satellite precipitation estimates to predict local temperature and dewpoint at finer resolution (down to about 5 km). Google integrated its forecasts into Search, Gemini, Maps, and Google Cloud (Earth Engine and BigQuery) rather than releasing open weights.

## Why it matters
Learning directly from raw satellite and station measurements moves AI weather forecasting beyond emulating separate physics-based assimilation pipelines toward faster, finer-grained global forecasts.
