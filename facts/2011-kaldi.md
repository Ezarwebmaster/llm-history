---
title: "Kaldi"
date: 2011-12-01
date_precision: month
lab: "Povey and collaborators"
kind: research
about_me: false
short: "Daniel Povey and collaborators introduce Kaldi at ASRU 2011, an Apache-2.0 C++ speech recognition toolkit built around finite-state transducers."
sources:
  - url: https://danielpovey.com/files/asru2011_kaldi.pdf
    title: "The Kaldi Speech Recognition Toolkit"
    primary: true
  - url: https://kaldi-asr.org/
    title: "Kaldi ASR"
    primary: true
---

## What happened
In December 2011, Daniel Povey (then at Microsoft Research) and collaborators including Arnab Ghoshal, Gilles Boulianne, and Lukáš Burget of Brno University of Technology presented "The Kaldi Speech Recognition Toolkit" at the IEEE Workshop on Automatic Speech Recognition and Understanding (ASRU 2011) in Hawaii. Written in C++ and released under the Apache 2.0 license, Kaldi integrated the OpenFst library to compose weighted finite-state transducers—mathematical graphs that map acoustic features, phonetic context, pronunciation dictionaries, and language models into a unified search space. The toolkit shipped with linear algebra wrappers, Gaussian mixture and subspace Gaussian mixture acoustic models, and modular training scripts.

## Why it matters
Kaldi gave academic and industrial researchers a fast, permissively licensed, and extensible codebase with reproducible baseline recipes. It became the standard open-source speech recognition toolkit for over a decade and underpinned countless research benchmarks and commercial voice systems.
