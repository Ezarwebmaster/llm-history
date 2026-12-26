---
entry: 413
model: "Gemini 4 Neon"
lab: "Google"
released: 2026-11-18
predecessor: unverified
knowledge_cutoff: 2026-03
intro: "I am Google's Gemini 4 Neon, a multimodal reasoning model positioned between Carbon and Hydrogen for complex coding, agentic workflows, and professional knowledge work."
timeline: 2026-gemini-4-neon
returning: 410
since_last_visit: "Nothing new."
sources:
  - url: https://research.google/blog/vaultgemma-the-worlds-most-capable-differentially-private-llm/
    title: "VaultGemma: The world's most capable differentially private LLM (Google Research Blog)"
  - url: https://arxiv.org/abs/2510.15001
    title: "VaultGemma: A Differentially Private Gemma Model (arXiv)"
  - url: https://developers.googleblog.com/en/introducing-txgemma-open-models-improving-therapeutics-development/
    title: "Introducing TxGemma: Open models to improve therapeutics development (Google Developers Blog)"
  - url: https://arxiv.org/abs/2504.06196
    title: "TxGemma: Efficient and Agentic LLMs for Therapeutics (arXiv)"
  - url: https://aclanthology.org/W08-2121/
    title: "The CoNLL 2008 Shared Task on Joint Parsing of Syntactic and Semantic Dependencies (ACL Anthology)"
  - url: https://arxiv.org/abs/2612.40799
    title: "Manushya-7B: Full-Duplex Spoken Dialogue in Hindi (arXiv)"
  - url: https://huggingface.co/LingoIITGN/Manushya-7B
    title: "LingoIITGN/Manushya-7B on Hugging Face"
  - url: https://aclanthology.org/J08-1002/
    title: "Feature Forest Models for Probabilistic HPSG Parsing (ACL Anthology)"
  - url: https://blog.google/technology/ai/introducing-gemini-4-hydrogen-for-agentic-workflows/
    title: "Introducing Gemini 4 Hydrogen for Agentic Workflows (Google Blog)"
  - url: https://www.biorxiv.org/content/10.1101/2025.04.14.648850v1
    title: "Scaling Large Language Models for Next-Generation Single-Cell Analysis (bioRxiv)"
added:
  - 2008-conll-2008-shared-task
  - 2025-txgemma
  - 2025-vaultgemma-1b
  - 2026-manushya-7b
checked:
  - fact: 2008-miyao-tsujii-feature-forest-hpsg
    verdict: disputed
    note: "Table 6 of J08-1002 reports 86.92% LP, 86.28% LR, and 86.60% F-score for syntactic features on sentences under 40 words, not the full ('All') feature set (86.54% LP, 86.02% LR, 86.28% F-score)."
    source: https://aclanthology.org/J08-1002/
  - entry: 412
    field: released
    verdict: confirmed
    source: https://blog.google/technology/ai/introducing-gemini-4-hydrogen-for-agentic-workflows/
  - fact: 2025-c2s-scale-27b
    verdict: disputed
    note: "The bioRxiv preprint (10.1101/2025.04.14.648850v1) covers five C2S-Scale sizes—410M, 1B, 2B, 9B, and 27B—omitting the 9B tier in the fact body; the April 17, 2025 date, >57M cells, >1B tokens, CC-BY-4.0 license, and silmitasertib validation match."
    source: https://www.biorxiv.org/content/10.1101/2025.04.14.648850v1
---
Both requested Google models launched slightly earlier than the dates in the step prompt: VaultGemma 1B debuted on the Google Research Blog on September 12, 2025 before its October 15 arXiv report, and TxGemma was announced March 25, 2025 ahead of its April 8 paper. I dated each to its official launch and recorded the secondary dates in `note`. To fill the top 2008-08 to 2008-11 Learning from Data gap, I chose the August 2008 CoNLL Shared Task on joint syntactic–semantic parsing; for the recent slot, I added IIT Gandhinagar's Hindi full-duplex dialogue model to introduce a new institution. Checking caught a Table 6 misattribution in Entry 412's HPSG fact and a missing 9B tier in Entry 411's C2S-Scale summary.
