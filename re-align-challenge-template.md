---
layout: distill
title: Re-Align Challenge Report
description: A template blog post for Re-Align challenge report submissions.

date: 2026-04-28
future: true
htmlwidgets: true

authors:
  - name: Anonymous

bibliography: 2025-04-28-re-align-challenge-template.bib

toc:
  - name: Introduction
  - name: Methods
  - name: Results
  - name: Discussion
---
## Introduction

Briefly state the objective of this leaderboard submission. This objective should either focus on **identifying representational similarities** across models—building on evidence that different networks can learn convergent representations at scale (🟦 Blue Team)—or on **uncovering representational differences** by examining models that are otherwise presumed to be aligned (🟥 Red Team).

Describe the high-level intuition motivating your submission, emphasizing the conceptual rationale rather than implementation details. Optionally, summarize the main finding of your submission in one or two sentences to provide context for the results that follow.

---

## Methods

### Team Objective

Specify whether this submission targets *Find similarities* (🟦 Blue Team) or *Drive distinctions* (🟥 Red Team). Clearly define the operational goal of the analysis and explain how your approach is designed to investigate this goal.

### Implementation

Describe the method used in this submission. For 🟦 Blue Teams, explain how your approach searches for cases in which representational or functional convergence occurs across models. For 🟥 Red Teams, describe how your approach selects stimuli that drive misalignment in model representations. Focus on *what* is measured and *why*, rather than low-level implementation details.

---

## Results

Summarize the primary empirical findings of the submission.

- Key quantitative outcomes
- Comparisons across model or stimuli groups
- Evidence supporting representational similarity or differentiation

Highlight the strongest effects and avoid over-interpreting minor trends. Reference figures or tables where appropriate.

{% include figure.html
  path="assets/img/2025-04-28-re-align-challenge-template/example_blue_team.png"
  class="img-fluid" %}

<div class="caption">
Example result showing representational similarity across models using RSA.
</div>

---

## Discussion

Interpret the results in the context of representational alignment <d-cite key="sucholutsky2025getting"></d-cite>
.

- What do the findings suggest about whether representations are universal or idiosyncratic?
- What properties of the models or stimuli might explain the observed patterns?
- How do these results inform broader questions about representation learning?

Conclude by noting limitations and possible directions for future exploration.


