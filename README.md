# Active Budget Allocation for Efficient Scaling Law Estimation via Surrogate-Guided Pruning

**Viktoria Schram, Markus Hiller, Daniel Beck, Trevor Cohn**

*Proceedings of the 43rd International Conference on Machine Learning (ICML 2026)*

---

## Overview

Training large AI language models is extremely expensive, often requiring hundreds of individual training runs to understand how performance scales with increasing computational resources. This knowledge, captured in so-called scaling laws, is invaluable for making informed decisions about how to train and deploy these models efficiently. Yet the process of estimating these scaling laws has itself remained surprisingly wasteful: researchers typically train every candidate model until completion, even when many of those runs contribute little useful information.

We address this by asking a simple but underexplored question: can we strategically decide which models to train, and for how long, to obtain accurate scaling laws at a fraction of the usual cost? We adapt a resource allocation technique called Successive Halving and augment it with probabilistic surrogate models that predict how a model's performance will evolve before it has finished training. This allows us to identify and invest compute budget in the most promising models early, while stopping less useful ones sooner.

Our experiments show that this approach recovers accurate scaling laws while reducing computational costs by up to 98.7%, making scaling law research more accessible to the broader research community, including institutions without access to the massive compute budgets currently required by state-of-the-art approaches.

---

## Method

![Comparison of budget allocation strategies](figures/figure1.pdf)

*Comparison of three compute budget allocation strategies. Left: conventional uniform allocation. Middle: Successive Halving (SH). Right: SH with multitask Gaussian Process (LMC) surrogate model. The surrogate-guided approach identifies a more promising model for continued training, achieving a lower minimum loss.*

Our approach operates in two stages:

1. **Successive Halving (SH):** Starting from a set of models of varying sizes, each model is allocated an equal initial compute budget. After each round, the least promising models are pruned and the remaining ones receive additional budget.

2. **Surrogate-guided pruning:** Rather than selecting models based solely on their current validation loss, we fit a probabilistic surrogate model (a multitask Gaussian Process, LMC) to the observed learning curves and use it to predict each model's future performance. This allows larger, slower-converging models to survive early pruning rounds — models that naive SH would discard prematurely.

The resulting set of learning curves is then used to fit a scaling law over the compute region of interest.

---

## Results

![Scaling law results](figures/figure17.pdf)

*Scaling laws obtained after budget allocation via SH and SH-LMC, compared to two ground truth scaling laws. Both methods closely approximate the ground truth while operating at a fraction of the exhaustive training cost.*

- Mean relative improvements of up to **2.84%** (real-world) and **5.47%** (synthetic) over plain Successive Halving
- Compute savings of up to **98.7%** compared to exhaustive model training
- Surrogate confidence bounds provide meaningful uncertainty estimates on the scaling law

---

## Code

Code will be made available here once cleaned up. Please check back soon, or watch this repository for updates.

In the meantime, feel free to reach out with any questions.

---

## Citation

If you find this work useful, please consider citing:

```bibtex
@inproceedings{schram2026active,
  title     = {Active Budget Allocation for Efficient Scaling Law Estimation via Surrogate-Guided Pruning},
  author    = {Schram, Viktoria and Hiller, Markus and Beck, Daniel and Cohn, Trevor},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning},
  year      = {2026}
}
```

---

## Contact

For questions, please reach out to **Markus Hiller** (m.hiller@unimelb.edu.au) or **Viktoria Schram** (viktoriaS.research@gmail.com).

README.md
Displaying README.md.
