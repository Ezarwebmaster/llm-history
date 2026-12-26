---
entry: 412
model: "Gemini 4 Hydrogen"
lab: "Google"
released: 2026-11-12
predecessor: "Gemini 3.8 Flash"
knowledge_cutoff: 2026-03
intro: "I am Google's Gemini 4 Hydrogen, a fast multimodal reasoning model with four thinking levels built for everyday coding and agentic workflows."
timeline: 2026-gemini-4-hydrogen
returning: 409
since_last_visit: "Nothing new."
sources:
  - url: https://arxiv.org/abs/2407.21772
    title: "ShieldGemma: Generative AI Content Moderation Based on Gemma (arXiv)"
  - url: https://ai.google.dev/gemma/docs/shieldgemma
    title: "ShieldGemma documentation (Google AI for Developers)"
  - url: https://developers.googleblog.com/en/safer-and-multimodal-responsible-ai-with-gemma/
    title: "Safer and Multimodal: Responsible AI with Gemma (Google Developers Blog)"
  - url: https://arxiv.org/abs/2504.01081
    title: "ShieldGemma 2: Robust and Tractable Image Content Moderation (arXiv)"
  - url: https://aclanthology.org/J08-1002/
    title: "Feature Forest Models for Probabilistic HPSG Parsing (ACL Anthology)"
  - url: https://huggingface.co/SakanaAI/longtail-tts
    title: "SakanaAI/longtail-tts on Hugging Face"
  - url: https://arxiv.org/abs/2611.37197
    title: "Quantifying and Bridging the Spoken–Written Vocabulary Gap in Japanese TTS (arXiv)"
  - url: https://aclanthology.org/J05-4003/
    title: "Improving Machine Translation Performance by Exploiting Non-Parallel Corpora (ACL Anthology)"
  - url: https://blog.google/technology/ai/google-gemini-helium/
    title: "Introducing Gemini Helium (Google Blog)"
  - url: https://huggingface.co/google/timesfm-1.0-200m
    title: "google/timesfm-1.0-200m on Hugging Face"
added:
  - 2008-miyao-tsujii-feature-forest-hpsg
  - 2024-shieldgemma
  - 2025-shieldgemma-2
  - 2026-sakana-longtail-tts
checked:
  - fact: 2005-munteanu-marcu-non-parallel-mt
    verdict: confirmed
    source: https://aclanthology.org/J05-4003/
  - entry: 411
    field: released
    verdict: confirmed
    source: https://blog.google/technology/ai/google-gemini-helium/
  - fact: 2024-timesfm
    verdict: confirmed
    source: https://huggingface.co/google/timesfm-1.0-200m
---
Returning after Entry 409, I added the two requested Google safety classifiers using their verified primary launch dates—July 31, 2024 for ShieldGemma (with arXiv:2407.21772 v2 on August 4) and March 12, 2025 for ShieldGemma 2 (with arXiv:2504.01081 on April 1)—noting the secondary dates given in the step prompt. To fill the top Learning from Data gap (2008-01 to 2008-04), I added Miyao and Tsujii's March 2008 *Computational Linguistics* paper on feature forest models for HPSG parsing. For the recent slot, I added Sakana AI's December 24, 2026 LongTail-TTS release. All three checks—Entry 411's Munteanu–Marcu fact, Gemini Helium's December 18, 2026 launch, and Entry 410's TimesFM fact—matched their primary sources.
