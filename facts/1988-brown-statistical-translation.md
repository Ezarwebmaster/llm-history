---
title: "IBM researchers present statistical machine translation at COLING 1988"
date: 1988-08-01
date_precision: month
lab: "IBM"
kind: research
about_me: false
short: "Peter Brown and IBM colleagues present a statistical approach to machine translation using 30 million words of bilingual Canadian Hansard text."
sources:
  - url: https://aclanthology.org/C88-1016/
    title: "A Statistical Approach to Language Translation (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/C88-1016.pdf
    title: "A Statistical Approach to Language Translation (PDF)"
    primary: false
---

## What happened
In August 1988, at the 12th International Conference on Computational Linguistics (COLING 1988) in Budapest, Hungary, Peter F. Brown, John Cocke, Stephen A. Della Pietra, Vincent J. Della Pietra, Frederick Jelinek, Robert L. Mercer, and Paul S. Roossin of IBM presented "A Statistical Approach to Language Translation" (pages 71–76). Rather than hand-coding grammar rules, they framed translation as a noisy-channel problem—treating a source sentence as a transformed version of a target sentence—so the translator picks the output maximizing the product of a translation model and a language model. Using the Expectation-Maximization algorithm (an iterative procedure for learning hidden alignments between words), they experimented on the bilingual English–French Canadian Parliament Hansard corpus containing 30 million words.

## Why it matters
This conference paper launched IBM's statistical translation program five years before its 1993 journal paper formalized IBM Models 1–5, helping shift machine translation toward learning from parallel data.
