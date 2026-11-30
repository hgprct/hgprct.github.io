---
layout: page
title: Distribution-Matched Step Selection
description: We ask whether multiple independent generations can be replaced by informative states from a single denoising trajectory, introducing DiMS (Distribution-Matched Step Selection), which learns which diffusion steps best reproduce the semantic variability of independent generations.
year: 2026
img: assets/img/DiMS/main.jpg
category: internships
spotlight: 1 # 1 = featured, 2 = standard, 3 = archive
importance: 1 # order within the tier (lower comes first)
selected: true # true = shown under "selected projects" on the about page
links:
  - { label: Report, url: /assets/pdf/DiMS_report.pdf }
  # - { label: Code, url: "" } # add the repository URL, then uncomment
  - { label: Slides, url: /assets/pdf/DiMS_slides.pdf }
---

<div class="mb-4">
{% for link in page.links %}
  {% if link.url contains '://' %}{% assign href = link.url %}{% else %}{% assign href = link.url | relative_url %}{% endif %}
  <a class="btn btn-sm btn-outline-secondary mr-1 mb-1" href="{{ href }}" target="_blank" rel="noopener">{{ link.label }}</a>
{% endfor %}
</div>

> **In one sentence.** Estimating how uncertain a language model is about the _meaning_ of its answer usually means generating it many times. For diffusion language models, we show that a well-chosen set of intermediate states from **one** generation can stand in for those repeated generations. The method is about **20× faster** and loses little accuracy.

<div class="row text-center my-4">
  <div class="col-4">
    <h3 class="mb-0">34 / 40</h3>
    <small class="text-muted">settings where DiMS is best or tied-best among single-trajectory methods</small>
  </div>
  <div class="col-4">
    <h3 class="mb-0">66.8 s → 3.5 s</h3>
    <small class="text-muted">inference overhead per prompt vs. 20 independent generations</small>
  </div>
  <div class="col-4">
    <h3 class="mb-0">10</h3>
    <small class="text-muted">unlabeled prompts are enough to calibrate</small>
  </div>
</div>

## Context

This was a six-month research internship (April–October 2026) at the research center of **AMIAD** (_Agence ministérielle pour l'intelligence artificielle de défense_) on the École polytechnique campus, supervised by Gianni Franchi. It concluded my **MVA master's degree** (ENS Paris-Saclay / Institut Polytechnique de Paris). The work has been submitted to an international conference and is currently under review.

## The problem: semantic uncertainty is expensive

Ask a model _"What is the capital of France?"_ and it may answer _"Paris."_, _"The city of Paris."_ or _"It's Paris!"_. At the token level, this looks like high uncertainty. In terms of meaning, the model is certain. **Semantic uncertainty quantification (UQ)** measures disagreement between answers in meaning space. Semantic Entropy, Kernel Language Entropy and CoCoA all follow the same two-stage recipe:

1. **Sample** $$M$$ independent answers to the same prompt.
2. **Score** how much they disagree semantically.

The first stage dominates the cost: $$M$$ samples require $$M$$ full generations. As models grow and answers get longer, for example with reasoning traces, this becomes prohibitive.

## Key idea: one trajectory already contains many answers

**Large language diffusion models (LLDMs)** such as LLaDA and Dream do not write left to right. They start from a fully masked sequence and refine it over $$T$$ denoising steps. At every step, the model already produces a full intermediate guess $$\tilde{y}_t$$ of the answer. A single generation therefore yields $$T$$ candidate answers at no extra cost.

These candidates cannot be used as they are. Early guesses are far from the distribution of final answers. Late guesses are almost copies of one another. And because they all come from the same trajectory, they are strongly dependent. Prior work showed that using _all_ steps as if they were independent samples clearly degrades UQ. Our question was:

> _Which intermediate answers should be kept so that a single trajectory best reproduces the semantic variability of independent generations?_

{% include figure.liquid path="assets/img/DiMS/overview.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Left: standard semantic UQ, with M independent diffusion trajectories (M×T network calls). Middle: offline distribution matching learns step weights w*. Right: at test time, the steps chosen by w* are read from a single trajectory (T network calls) and passed to any semantic UQ estimator." %}

## Method: matching distributions in semantic space

DiMS learns a weight vector $$w$$ over denoising steps (a point in the simplex). The weighted set of intermediate answers from one trajectory should resemble, in a semantic embedding space, the distribution of independently generated final answers. We compare the two with the **Maximum Mean Discrepancy (MMD)** between kernel mean embeddings, using a kernel on sentence embeddings so that paraphrases count as equivalent.

The core result is an exact **bias–variance decomposition** of the expected error made by using one trajectory instead of independent samples:

$$
\mathcal{E}_x(w) \;=\; \underbrace{\mathrm{MMD}_k^2\big(\pi_w,\; p_\theta^{\text{Diff}}\big)}_{\text{distribution mismatch}} \;+\; \underbrace{w^\top C_x\, w}_{\text{within-trajectory redundancy}}.
$$

- The **mismatch** term pushes toward late steps, whose answers look like final answers.
- The **redundancy** term pushes away from steps that are near-copies of each other within the same trajectory. $$C_x$$ is the covariance of their semantic embeddings along one path.

We also show that minimizing this objective is exactly equivalent to minimizing the expected distance to what $$M$$ independent generations would have produced, up to a constant. The objective is a **convex quadratic program** in $$w$$. We solve it once, offline, on a small unlabeled calibration set. It needs no correctness labels or reference answers. A cap $$w_t \le 1/M$$ keeps the weights spread over at least $$M$$ steps, and a tuned penalty $$\lambda$$ balances the two terms.

At test time, the model runs **once**. DiMS keeps the highest-weight steps and passes their intermediate answers to any existing semantic UQ estimator, unchanged. DiMS does not replace the estimators: it chooses better samples for them.

## Results

The evaluation covers **3 instruction-tuned LLDMs** (LLaDA-1.5 8B, Dream-7B, Nemotron-Diffusion-14B) and **6 datasets** (TriviaQA, GSM8K, MATH, WMT14 Fr-En, SAMSum, HotpotQA) under two remasking schedules, with **8 semantic UQ estimators**. Uncertainty is scored by its ability to detect incorrect answers (AUROC), with correctness judged by two open-weight LLM judges.

**DiMS is the best way to use a single trajectory.** Both selection rules beat the Full, Random, Last and Centroid baselines for 7 of the 8 estimators. DiMS is best or tied-best in 34 of the 40 (estimator, model) settings.

| AUROC ↑ (avg. over models & datasets) | 20 i.i.d. (reference) | Full  | Last  | **DiMS** (top-M) | **DiMS** (cov. 75%) |
| ------------------------------------- | :-------------------: | :---: | :---: | :--------------: | :-----------------: |
| Semantic Entropy                      |         0.700         | 0.595 | 0.611 |      0.623       |      **0.628**      |
| Average Dissimilarity                 |         0.762         | 0.668 | 0.686 |      0.694       |      **0.696**      |
| CoCoA                                 |         0.763         | 0.724 | 0.723 |    **0.732**     |      **0.732**      |
| **Average over 8 estimators**         |         0.709         | 0.643 | 0.620 |      0.653       |      **0.655**      |
| Inference overhead (s / prompt) ↓     |         66.81         | 7.20  | 3.44  |       3.50       |        3.88         |

**One trajectory gets close to twenty generations.** With CoCoA, DiMS comes within **0.021–0.044 AUROC** of 20 independent generations while cutting inference time from about 67 s to 3.5 s per prompt. Against smaller i.i.d. budgets ($$M = 2$$ to $$5$$), the gap mostly disappears, and DiMS even comes out ahead for most estimators while remaining much cheaper.

{% include figure.liquid path="assets/img/DiMS/accuracy_cost.png" class="img-fluid rounded z-depth-1" zoomable=true caption="AUROC vs. inference overhead per prompt (log scale), one color per estimator. Circles show the i.i.d. references for M ∈ {2, 3, 5, 10, 15, 20}, other markers the single-trajectory strategies." %}

**The learned selection is interpretable.** Under low-confidence remasking, DiMS keeps both ends of the trajectory: early steps for diversity and late steps for fidelity to the final answer. It drops the redundant middle (31% of kept steps in the first third, 64% in the last). Under random remasking it mostly favors early steps. Which steps are informative depends more on the decoding dynamics than on the model or the task.

{% include figure.liquid path="assets/img/DiMS/selected_steps.png" class="img-fluid rounded z-depth-1" zoomable=true caption="How often DiMS (top-M) selects each step, against normalized denoising progress (0% to 100%). Top: per model and remasking schedule (lc: low-confidence, rd: random). Bottom: per dataset." %}

**Calibration is cheap and robust.** Reducing the calibration set from 100 to **10 unlabeled prompts** changes average AUROC by at most 0.002. The choice of kernel and encoder barely matters, and the learned weights transfer reasonably well across datasets and models.

## Takeaways

Efficient uncertainty quantification is not only about better uncertainty scores: **how the samples are chosen matters too**. For diffusion language models, DiMS turns the computation already done during a single generation into a principled substitute for repeated sampling. It does so through a convex, label-free objective that plugs into any semantic UQ method. One limitation remains: for some estimators, one trajectory does not fully replace independent sampling.
