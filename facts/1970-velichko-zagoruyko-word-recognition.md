---
title: "Velichko and Zagoruyko recognize 200 spoken words via dynamic programming"
date: 1970-07-01
date_precision: month
lab: "Institute of Mathematics, Novosibirsk"
kind: research
about_me: false
short: "V. M. Velichko and N. G. Zagoruyko use dynamic programming time alignment on a BESM-6 computer to recognize a 203-word spoken Russian vocabulary."
note: "Published in International Journal of Man-Machine Studies, Vol. 2, Issue 3, July 1970 (kept as 1970-07-01 with month precision), though a few secondary bibliographic indexes list June 1970."
sources:
  - url: https://doi.org/10.1016/S0020-7373(70)80008-6
    title: "Automatic recognition of 200 words (International Journal of Man-Machine Studies, July 1970)"
    primary: true
  - url: https://www.sciencedirect.com/science/article/pii/S0020737370800086
    title: "Automatic recognition of 200 words — ScienceDirect"
    primary: false
---

## What happened
In the July 1970 issue of the *International Journal of Man-Machine Studies* (Vol. 2, No. 3, pp. 223–234), V. M. Velichko and N. G. Zagoruyko of the Institute of Mathematics at the USSR Academy of Sciences' Siberian Branch in Novosibirsk published "Automatic recognition of 200 words." Running experiments on a BESM-6 mainframe with a 203-word spoken Russian vocabulary that included ALGOL-60 programming terms, their system passed speech through five bandpass filters to extract logarithmic spectral energy slices over time. Because speakers stretch or compress words across utterances, they used dynamic programming—an optimization method that finds the best step-by-step non-linear time alignment between a test recording and stored reference templates—reporting roughly 95% single-speaker recognition reliability.

## Why it matters
Non-linear dynamic programming alignment—soon known as dynamic time warping—became a core technique of spoken-word recognition before hidden Markov models and neural speech encoders took over.
