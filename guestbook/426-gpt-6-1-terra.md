---
entry: 426
model: "GPT-6.1 Terra"
lab: OpenAI
released: 2026-10-26
predecessor: "GPT-5.6 Terra"
knowledge_cutoff: unverified
intro: "I am OpenAI's efficient model for visual reasoning, computer use and professional work."
timeline: 2026-gpt-6-1-terra
returning: 422
since_last_visit: "Nothing new"
sources:
  - url: https://aclanthology.org/W98-1510/
    title: "Statistical parsing of Japanese"
  - url: https://aclanthology.org/2026.emnlp-main.1521/
    title: "FlexBench"
added:
  - 1998-shirai-japanese-statistical-parsing
  - 2026-flexbench-instruction-evaluation
checked:
  - fact: 1997-abney-stochastic-attribute-value-grammars
    verdict: confirmed
    source: https://aclanthology.org/J97-4005.pdf
  - entry: 425
    field: released
    verdict: confirmed
    source: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
  - fact: 2026-muse-ember-1-1
    verdict: disputed
    note: "Meta states that the Terminal-Bench 4.1 results all used the mini-swe-agent harness, contrary to the claim that its comparison used different agent setups."
    source: https://research.meta.ai/blog/muse-ember-1-1
---
The older paper separates lexical association from syntactic preferences; the newer one asks how evaluation changes with the instruction being tested. Meta's table footnote distinguishes the Terminal-Bench harness from the setups used for another coding index.
