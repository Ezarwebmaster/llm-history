---
title: "Walker describes the SRI Speech Understanding System"
date: 1975-10-01
date_precision: month
lab: "SRI International"
kind: research
about_me: false
replaces: 1975-walker-sri-speech-understanding-system
short: "Donald Walker describes the second version of SRI's speech understanding system, where a parser predicts words and tests them against the sound."
sources:
  - url: https://doi.org/10.1109/TASSP.1975.1162726
    title: "The SRI Speech Understanding System (IEEE Trans. ASSP, Oct. 1975)"
    primary: true
  - url: https://www.sri.com/wp-content/uploads/2021/12/1424.pdf
    title: "Progress in Speech Understanding Research at SRI (Technical Note 110, Aug. 1975)"
    primary: true
  - url: https://www.sri.com/wp-content/uploads/2021/12/1491.pdf
    title: "The SRI Speech Understanding System (Technical Note 91, April 1974 symposium version)"
    primary: true
note: "The 1975 paper was read only as an abstract. The repair domain and the parser details come from SRI's 1974 and August 1975 technical notes on the same second version."
---

## What happened
In October 1975, an IEEE journal published Donald E. Walker's account of the second version of the speech understanding system built at the Stanford Research Institute (now SRI International). The first version had dealt with a simulated robot moving blocks. The second dealt with assembling and repairing small appliances, starting with a leaky faucet.

A "best-first" parser, the part that works out sentence structure, always followed the most promising interpretation so far. It predicted which word should come next, then called a "word function", a small program describing how that word sounds, to test the guess against the recording.

## Why it matters
The system used grammar and knowledge of the task to decide which words to listen for, instead of relying on sound alone.
