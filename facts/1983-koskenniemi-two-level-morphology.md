---
title: "Koskenniemi introduces two-level morphology"
date: 1983-08-01
date_precision: month
lab: "University of Helsinki"
kind: research
about_me: false
short: "Kimmo Koskenniemi presents two-level morphology, using parallel finite-state rules to both analyze and generate inflected word forms."
sources:
  - url: https://ijcai.org/proceedings/1983/164
    title: "Two-Level Model for Morphological Analysis (IJCAI-83)"
    primary: true
  - url: https://ijcai.org/proceedings/1983
    title: "Proceedings of the Eighth International Joint Conference on Artificial Intelligence (August 1983)"
    primary: false
  - url: https://helda.helsinki.fi/handle/10138/305218
    title: "Two-Level Morphology: A General Computational Model for Word-Form Recognition and Production (University of Helsinki, 1983)"
    primary: false
note: "Presented at IJCAI-83 in Karlsruhe (August 8–12, 1983; indexed under August 1983). IJCAI's online index lists pp. 683–684 while the printed Volume 2 proceedings run pp. 683–685; Koskenniemi expanded the model later in 1983 in his University of Helsinki doctoral dissertation."
---

## What happened
In August 1983, at the Eighth International Joint Conference on Artificial Intelligence (IJCAI-83) in Karlsruhe, West Germany, Kimmo Koskenniemi of the University of Helsinki presented "Two-Level Model for Morphological Analysis," expanding it later that year in his doctoral dissertation. Earlier approaches relied on ad hoc stem-stripping or sequential rewrite rules—ordered transformations that were hard to run backward for word recognition. Koskenniemi instead mapped lexical forms (stems and grammatical endings) directly to surface spellings without intermediate stages, expressing spelling and sound alternations as parallel constraints compiled into finite-state automata—simple state machines checking character transitions simultaneously—and demonstrated a full implementation for Finnish.

## Why it matters
Because one language-independent program and grammar worked in both directions—analyzing surface words and generating inflected forms—two-level morphology became a lasting foundation for finite-state text processing across richly inflected languages.
