---
title: "Pereira and Warren formalize Definite Clause Grammars"
date: 1980-05-01
date_precision: month
lab: "University of Edinburgh"
kind: research
about_me: false
short: "Fernando Pereira and David Warren formalize Definite Clause Grammars, turning logic-based grammar rules into executable Prolog parsers."
sources:
  - url: https://doi.org/10.1016/0004-3702(80)90003-X
    title: "Definite Clause Grammars for Language Analysis (Artificial Intelligence, May 1980)"
    primary: true
  - url: https://www.sciencedirect.com/science/article/pii/000437028090003X
    title: "Definite clause grammars for language analysis — ScienceDirect"
---

## What happened
In May 1980, Fernando C. N. Pereira and David H. D. Warren of the University of Edinburgh published "Definite Clause Grammars for Language Analysis—A Survey of the Formalism and a Comparison with Augmented Transition Networks" in *Artificial Intelligence* (Vol. 13, pp. 231–278). Extending Alain Colmerauer's metamorphosis grammars, they showed how context-free grammar rules enriched with parameters for grammatical agreement and meaning can be written as definite clauses—if-then rules in first-order logic—and executed directly by a Prolog logic program.

## Why it matters
Pereira and Warren argued that Definite Clause Grammars were clearer, more concise, and at least as fast as the Augmented Transition Networks then dominant in natural language processing. DCGs became a standard built-in notation in Prolog for building parsers and syntactic analyzers.
