---
title: "Word Expert Parsing gives each word a say in a sentence’s meaning"
date: 1979-08-01
date_precision: month
lab: "University of Maryland"
kind: research
about_me: false
short: "Chuck Rieger and Steven L. Small describe a program in which each word has its own procedure for working out what it means in context."
sources:
  - url: https://ijcai.org/proceedings/1979/0160.pdf
    title: "Word Expert Parsing"
    primary: true
  - url: https://ijcai.org/proceedings/1979/
    title: "Sixth International Joint Conference on Artificial Intelligence, Tokyo, August 20–23, 1979"
---

## What happened
In a paper for an artificial intelligence conference in Tokyo, Chuck Rieger and Steven L. Small described a way to analyze sentences. They gave each word a small program called an expert. An expert could ask other experts questions, pause while waiting for an answer and then use the answer to narrow down the possible meanings of its word. The authors illustrated parts of the design with a working prototype written in Lisp.

## Why it matters
Where should a computer keep its knowledge of language? Many systems used rules for whole phrases. Rieger and Small showed how a dictionary could take an active role in interpreting a sentence by letting its entries consult one another.
