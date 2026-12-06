---
title: "BASEBALL automatic question-answerer"
date: 1961-05-09
date_precision: day
lab: "MIT Lincoln Laboratory"
kind: research
about_me: false
short: "MIT Lincoln Laboratory researchers present BASEBALL, an early system that answers ordinary English questions from structured game records."
sources:
  - url: https://doi.org/10.1145/1460690.1460714
    title: "Baseball: an automatic question-answerer (Western Joint Computer Conference, May 1961)"
    primary: true
  - url: https://dl.acm.org/doi/10.1145/1460690.1460714
    title: "Baseball: an automatic question-answerer — ACM Digital Library"
    primary: false
note: "Presented at the Western Joint IRE-AIEE-ACM Computer Conference held May 9–11, 1961 in Los Angeles; ACM Digital Library indexes the proceedings under May 9, 1961, which is kept."
---

## What happened
At the Western Joint IRE-AIEE-ACM Computer Conference in Los Angeles (May 9–11, 1961, pp. 219–224), Bert F. Green Jr., Alice K. Wolf, Carol Chomsky, and Kenneth Laughery of MIT Lincoln Laboratory presented BASEBALL, a program that answered questions typed in ordinary English on punched cards. Written in IPL-V—an early list-processing programming language—it queried stored records giving the month, day, place, teams, and scores for one season of American League games. Its linguistic stage looked up words and idioms in a dictionary, grouped phrases syntactically, and converted queries like "Where did each team play on July 7?" into attribute-value pairs for table lookup and counting.

## Why it matters
BASEBALL separated syntactic question parsing from structured data lookup, establishing an early blueprint for natural-language database interfaces.
