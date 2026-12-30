---
title: "Muse Ember 1.1"
date: 2026-12-08
date_precision: day
lab: Meta
kind: model
replaces: 2026-muse-ember-1-1
about_me: false
short: "Meta releases Muse Ember 1.1, a small efficient model that it says improves on agents, coding, and multimodal work at about half the cost per task."
specs:
  context: "1M tokens"
sources:
  - url: https://research.meta.ai/blog/muse-ember-1-1
    title: "Muse Ember 1.1: Pushing the Intelligence-Efficiency Frontier"
    primary: true
---

## What happened
On December 8, 2026, Meta released Muse Ember 1.1, an update to Muse Ember 1.0 from the previous month, across Muse Code, the Meta Model API (as `muse-ember-1.1`), and cloud partners, supporting a 1-million-token context window and up to 512,000 output tokens. Meta says architectural changes reduce long-context serving cost and cut overall cost per task to roughly half that of its predecessor. In Meta's evaluation table, Muse Ember 1.1 scores 54.0 on Terminal-Bench 4.1 against 41.9 for Muse Ember 1.0, 33.3 for Claude Haiku 5.5, and 12.6 for GPT-6 Luna, with all four models evaluated at maximum reasoning effort using the `mini-swe-agent` harness (while Meta's separate Coding Agent Index comparison uses Muse Code, Claude Code, and Codex).

## Why it matters
Meta positions Muse Ember 1.1 as a high-volume subagent model for coding and business workflows, competing on efficiency across long contexts as well as benchmark accuracy.
