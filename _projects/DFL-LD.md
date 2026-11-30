---
layout: page
title: Scaling Decision-Focused Learning with Lagrangian Decomposition
description: Decision-focused learning's practical deployment is often hindered by high computational costs. To address these challenges, we incorporate Lagrangian decomposition into the decision-focused learning paradigm.
year: 2025
img: assets/img/DFL-LD/main.png
category: Internships, Jury’s congratulations, IJCAI26
spotlight: 1 # 1 = featured, 2 = standard, 3 = archive
importance: 2 # order within the tier (lower comes first)
selected: true # true = shown under "selected projects" on the about page
links:
  - { label: Report, url: /assets/pdf/DFL-LD_report.pdf }
  - { label: Code, url: "https://github.com/corail-research/DFL-LD" }
  - { label: Slides, url: /assets/pdf/DFL-LD_slides.pdf }
---

<div class="mb-4">
{% for link in page.links %}
  {% if link.url contains '://' %}{% assign href = link.url %}{% else %}{% assign href = link.url | relative_url %}{% endif %}
  <a class="btn btn-sm btn-outline-secondary mr-1 mb-1" href="{{ href }}" target="_blank" rel="noopener">{{ link.label }}</a>
{% endfor %}
</div>

> **In one sentence.** Decision-focused learning trains a model by asking how good the decisions it leads to are, but that means solving a hard optimization problem at every training step. We break that problem into small, easy pieces with Lagrangian decomposition. On the multi-dimensional knapsack, this runs **more than 100× more training epochs** in the same time budget and gives **lower regret than classical DFL** at every training time we measured.

## Context

This work later led to a paper at **IJCAI 2026**, which you can find on the [publications page]({{ '/publications/#eilles-chanwayScalingDecisionFocusedLearning2026' | relative_url }}).

This was a four-month research internship (April–July 2025) at **Polytechnique Montréal**, in the [CORAIL](https://corail-research.github.io/) lab, supervised by Prof. Louis-Martin Rousseau and Prof. Quentin Cappart. It was my third-year research internship at École polytechnique. I worked on it with Stéphane Eilles-Chan Way: we designed the method together, then I ran the experiments on the knapsack problem and Stéphane ran them on portfolio optimization.

## The problem: predict, _then_ optimize

A **constrained optimization problem (COP)** asks us to pick the best decision $$x$$ among those that satisfy some rules. In mathematical notation, given parameters $$c$$ (for instance profits or costs), we solve

$$
x^\star(c) \;=\; \arg\max_{x \in \mathcal{C}} \; f(x, c),
$$

where $$\mathcal{C}$$ is the set of feasible decisions (those satisfying the constraints) and $$f(x, c)$$ is the objective we want to maximize. In a knapsack, for example, $$x$$ says which items to take, $$\mathcal{C}$$ contains the selections that respect the capacity, and $$f(x, c) = c^\top x$$ is the total profit. When the decisions are discrete, as here, the problem is usually NP-hard.

Many real decisions are COPs whose parameters are unknown when you have to decide. Think of choosing which items to load into a truck when their profits depend on demand, raw-material costs or tariffs. The usual pipeline has two steps. A machine-learning model first predicts the parameters $$\hat{c}$$ from observable features $$z$$, and a solver then returns the decision $$x^\star(\hat{c})$$ that is optimal for those predictions.

<!-- <div class="text-center p-4 my-3" style="border: 2px dashed var(--global-divider-color); border-radius: 8px; color: var(--global-text-color-light);">
  <strong>Figure placeholder: Predict-Then-Optimize pipeline</strong> (report, Figure 1)<br>
  <small>Features → predictive model → predicted parameters → CO solver → decision. Forward pass in black, backward pass in red, and the two places where a loss can be attached (MSE for PFL, regret for DFL) in blue.</small>
</div> -->
{% include figure.liquid path="assets/img/DFL-LD/pipeline2.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Training pipeline for Predict-Then-Optimize problems. Black arrows depict the forward-pass, while the red ones are for the backward-pass. Blue arrows show the two places associated with the two loss function choices. $\mathcal{L}_\textrm{MSE}$ is used by PFL and $\mathcal{L}_\textrm{Regret}$ by DFL" %}

The question is what the model should be trained on. The classical choice, **prediction-focused learning (PFL)**, minimizes the mean squared error between $$\hat{c}$$ and $$c$$. But we only care about the decision, and decisions live in a discrete, combinatorial space. A prediction that is close in MSE can still land in the wrong "decision region" and produce a poor solution, while a less accurate prediction can produce the optimal one.

<div style="max-width: 60%; margin: 0 auto;">
  {% include figure.liquid path="assets/img/DFL-LD/MSE.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Graphical representation of a COP with linear objective function $f : (x, c) \mapsto x \cdot c$, where $x$ and $c$ are in dimension 2 and the feasible space $F$ is depicted in gray. Since the objective is linear in this example, any prescriptive decision falls on a corner of $F$ (one can look at the level lines). The blue vector $\textcolor{blue}{c}$ is the true unknown parameter, and the blue cross is the full-information optimal decision. Every prediction $\hat{c}$ that falls into the blue sub-space yields the optimal decision. The red prediction $\textcolor{red}{{c}_1}$ has a low MSE, yet yields a sub-optimal prescriptive decision, designated by the red cross, while the green prediction $\textcolor{green}{{c}_2}$ has a higher MSE but still yields the full-information optimal decision." %}
</div>

**Decision-focused learning (DFL)** instead trains on the quality of the decision itself, measured by the _regret_:

$$
\mathrm{Regret}(\hat{c}, c) \;=\; f(x^\star(c), c) \;-\; f(x^\star(\hat{c}), c).
$$

Techniques such as **SPO+** (a convex surrogate) and **I-MLE** (perturbation-based smoothing) make this loss trainable with gradients. DFL has a price, though: every training sample at every epoch needs a call to the solver. For NP-hard problems, the solver quickly becomes the bottleneck and DFL stops being practical.

## Key idea: decompose the solver call

**Lagrangian decomposition (LD)** comes from the constraint programming toolbox. We duplicate the decision variables once per constraint and give each copy a single constraint. The copies are coupled through Lagrangian multipliers $$\mu$$ instead of hard equalities. The problem then splits into independent sub-problems, and their summed optimal values give an upper bound on the original optimum:

$$
B(\mu, c) \;=\; \underbrace{\max_{X_1 \in C_1} \Big\{ f(X_1, c) + \textstyle\sum_{i\ge2} \mu_i^\top X_1 \Big\}}_{\text{carries the objective}} \;+\; \sum_{i=2}^{m} \underbrace{\max_{X_i \in C_i} \big\{ -\mu_i^\top X_i \big\}}_{\text{one constraint each}}.
$$

For an $$m$$-dimensional knapsack, this turns one NP-hard problem into $$m$$ one-dimensional knapsacks, which dynamic programming solves quickly. Minimizing $$B$$ over $$\mu$$ (by sub-gradient descent) gives the tightest bound, and the optimal multipliers $$\mu^\star$$ carry much of the combinatorial structure of the original problem.

## What we did

We inserted LD into the DFL training loop. Instead of differentiating through the full solver $$x^\star(\hat{c})$$, we differentiate through $$X_1^\star(\mu, \hat{c})$$, the solution of the **single-constraint sub-problem** that carries the objective and the multipliers. It is much cheaper to compute, and existing DFL techniques can be applied to it directly.

Making this work required three main design choices:

- **Two losses.** $$\mathcal{L}_1$$ is a proper regret on the decomposed problem and keeps the penalty terms $$\mu^\top(X_1 - X_i)$$, so SPO+ can be used with it. $$\mathcal{L}_2$$ drops the penalties and measures the regret of $$X_1^\star$$ on the original objective:

  $$
  \mathcal{L}_2(\hat{c}, c) \;=\; f\big(X_1^\star(\mu, \hat{c}), c\big) \;-\; f\big(X_1^\star(\mu, c), c\big).
  $$

- **Fixed multipliers.** Recomputing $$\mu^\star(\hat{c})$$ at each step would cost too much and would require differentiating through a bi-level problem. We therefore fix the multipliers, either once per training instance at $$\mu^\star(c)$$ (_static_), or by refreshing them every few epochs (_dynamic_).
- **A precomputation budget.** Computing $$\mu^\star(c)$$ is an upfront cost. We express it as a multiple of the time classical DFL spends solving the training set, so that a budget of 1 adds no overhead compared with the baseline.

{% include figure.liquid path="assets/img/DFL-LD/sum_method.png" class="img-fluid rounded z-depth-1" zoomable=true caption=" Schematic view of our method. The initial parameterized COP and the parameterized LD define two optimization problems, each with its own objective function and corresponding optimal solution. Each approach selects a particular combination of these components to construct a loss function. The regret $\mathcal{L}_\textrm{Regret}$ denotes the classical DFL loss, while $\textcolor{blue}{\mathcal{L}_1}$ and $\textcolor{red}{\mathcal{L}_2}$ are the new losses we propose." %}

The method makes almost no assumption about the COP, since LD applies to any set of constraints. Because each sub-problem keeps only one constraint, it can even make some DFL techniques usable on problems where they otherwise would not apply.

## Results

The benchmark is a multi-dimensional knapsack with 200 items and 10 constraints. Item values are generated from 12-dimensional features through a noisy degree-8 polynomial, and the predictive model is a deliberately under-specified linear model, which is the regime where DFL beats PFL. Every method trains for 2 hours and is checkpointed at fixed time budgets from 10 s to 2 h. Hyper-parameters are tuned by grid search, and results are averaged over 10 seeds.

**LD-augmented DFL beats classical DFL at every time budget.** Our variant $$\mathcal{L}_1$$ with SPO+ is strong at low training budgets, outperforming every non-LD baseline. At convergence, our other variant $$\mathcal{L}_2$$ with I-MLE reaches the best relative regret of 2.3 against 3.1 for the best non-LD baseline. PFL (MSE) trails far behind, as expected with an under-specified model.

<div style="max-width: 75%; margin: 0 auto;">
{% include figure.liquid path="assets/img/DFL-LD/knapsack_reg.png" class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

**The speed-up comes from cheap epochs that still carry useful information.** Our approaches run around three orders of magnitude more epochs than classical DFL (SPO+ and I-MLE), and one order of magnitude more than fast DFL baselines (CaVE and LAVA). Epoch count alone does not explain the result, though: MSE runs even more epochs and still does badly, which suggests that the multipliers keep most of the combinatorial information of the full problem.

<div style="max-width: 75%; margin: 0 auto;">
{% include figure.liquid path="assets/img/DFL-LD/knapsack_epoch.png" class="img-fluid rounded z-depth-1" zoomable=true %}
</div>

Other findings:

- **Penalty terms are useful once the multipliers are good enough.** With a small budget, the penalty-free $$\mathcal{L}_2$$ learns fastest. With a larger budget, $$\mathcal{L}_1$$ wins, mostly because it allows SPO+.
- **A larger budget helps only up to a point.** More precomputation gives tighter dual bounds, but regret stops improving beyond a budget of about 5, and every extra unit delays the start of training. Budgets between 3 and 5 give the best trade-off.
- **One variant starts with no precomputation at all.** The dynamic, penalty-free I-MLE variant needs neither $$\mu^\star(c)$$ nor $$x^\star(c)$$, so it produces reasonable models before the baselines have even started. This could matter for real-time applications.

## Takeaways

Lagrangian decomposition gives a tunable trade-off between **training speed** and **how much of the problem's structure the loss retains**. Within a fixed compute budget, this makes decision-focused learning practical for larger combinatorial problems. Natural next steps include exploiting the symmetry of the decomposition and solving the sub-problems in parallel.

My work on this project earned the **jury's congratulations** at École polytechnique.
