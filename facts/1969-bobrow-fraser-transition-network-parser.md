---
title: "Bobrow and Fraser's augmented transition network parser"
date: 1969-05-01
date_precision: month
lab: "BBN & Language Research Foundation"
kind: research
about_me: false
short: "At the first IJCAI, Bobrow and Fraser present a parser that walks a network of states to recover a sentence's deep structure directly from the input."
sources:
  - url: https://ijcai.org/proceedings/1969/48
    title: "An Augmented State Transition Network Analysis Procedure (IJCAI 1969)"
    primary: true
  - url: https://www.ijcai.org/proceedings/1969
    title: "Proceedings of the First International Joint Conference on Artificial Intelligence"
  - url: https://en.wikipedia.org/wiki/Augmented_transition_network
    title: "Augmented transition network (Wikipedia)"
---

## What happened
At the First International Joint Conference on Artificial Intelligence, held in Washington, D.C., on May 7 to 9, 1969, Daniel G. Bobrow of Bolt, Beranek and Newman and J. Bruce Fraser of the Language Research Foundation presented "An Augmented State Transition Network Analysis Procedure". Their program analyses a sentence by moving through a network of states and recovers its deep structure, the underlying form that the grammar theory of the time assigned to it, directly from the words. Flags carried along each path keep track of agreement and context, so nearly identical paths can be merged, and a phrase predicted by several paths is analysed only once.

## Why it matters
Describing grammar as a network of states with extra bookkeeping became a widely used way to parse English in the 1970s; Woods' paper on transition network grammars followed the next year.
