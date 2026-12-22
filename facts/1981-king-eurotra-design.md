---
title: "Margaret King outlines EUROTRA's modular translation design"
date: 1981-08-01
date_precision: month
lab: "ISSCO, University of Geneva"
kind: research
about_me: false
short: "At IJCAI 1981, Margaret King describes a modular transfer-based architecture for EUROTRA, the European Community's multilingual translation project."
sources:
  - url: https://www.ijcai.org/Proceedings/81-1/Papers/011.pdf
    title: "Design Characteristics of a Machine Translation System (IJCAI 1981)"
    primary: true
---

## What happened
In August 1981, Margaret King of ISSCO at the University of Geneva presented "Design Characteristics of a Machine Translation System" at the 7th International Joint Conference on Artificial Intelligence (IJCAI) in Vancouver. The paper sets out the architecture planned for EUROTRA, a multilingual machine translation system sponsored by the Commission of the European Communities. Rather than building separate translators for every language pair, it uses a transfer-based design: each language has its own analysis and generation modules, linked through a shared intermediate structure (an abstract representation of sentence meaning and syntax).

## Why it matters
Separating monolingual rules from bilingual transfer made it possible to add new languages without rewriting existing components. The design shaped EUROTRA before the European Council formally launched the program in November 1982.
