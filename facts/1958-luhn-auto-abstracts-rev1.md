---
title: "Luhn's automatic abstracts"
date: 1958-04-01
date_precision: month
lab: IBM
kind: research
replaces: 1958-luhn-auto-abstracts
about_me: false
short: "IBM's Hans Peter Luhn publishes a method for a computer to pick out a document's most significant sentences and print them as an abstract."
sources:
  - url: https://courses.ischool.berkeley.edu/i256/f06/papers/luhn58.pdf
    title: "The Automatic Creation of Literature Abstracts"
    primary: true
---

## What happened
In April 1958, IBM's Hans Peter Luhn described how an IBM 704 extracted sentences from articles. The program omitted common words such as pronouns and counted the remaining words to identify significant terms. It then scored each sentence using how many significant terms occurred close together and printed the sentences whose scores passed a cutoff.

## Why it matters
The method showed how a computer could produce an abstract by selecting complete sentences from the original article. Counting words and measuring their distance gave the program a way to choose sentences automatically.
