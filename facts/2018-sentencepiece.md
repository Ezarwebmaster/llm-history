---
title: "SentencePiece"
date: 2018-08-19
date_precision: day
lab: Google
kind: research
about_me: false
short: "Google researchers introduce SentencePiece, a language-independent subword tokenizer that processes raw Unicode text without word-splitting rules."
sources:
  - url: https://arxiv.org/abs/1808.06226
    title: "SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing"
    primary: true
  - url: https://aclanthology.org/D18-2012/
    title: "SentencePiece (EMNLP 2018 System Demonstrations)"
    primary: true
  - url: https://github.com/google/sentencepiece
    title: "google/sentencepiece on GitHub"
    primary: false
---

## What happened
On August 19, 2018, Google researchers Taku Kudo and John Richardson posted the paper introducing SentencePiece, later published in the November 2018 EMNLP System Demonstrations proceedings. Unlike earlier pipelines that relied on language-specific word splitters before subword segmentation, SentencePiece treats input text as a raw sequence of Unicode characters and encodes whitespace explicitly as a special meta-symbol. Implemented in C++ with Python wrappers, it supports both Byte-Pair Encoding (iteratively merging frequent character pairs) and a unigram language model (pruning a candidate vocabulary by token likelihood), bundling normalization transducers and vocabulary into a single self-contained model file for reversible detokenization.

## Why it matters
Eliminating language-specific preprocessing made tokenization uniform across writing systems without spaces, becoming standard infrastructure for multilingual neural machine translation and large language models.
